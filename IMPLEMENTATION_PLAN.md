# ChefMate 2.0 — Implementation Plan (SRS)

Status: Reverse-engineering phase complete for core loop (Login, Run, Submit).
Ready for scaffolding.

---

## 1. Architecture

- **Single Go binary.** No polyglot stack, no IPC layer, no browser automation.
- **TUI:** Bubble Tea + Lipgloss + Bubbles (Charm ecosystem).
- **CLI routing:** Cobra.
- **HTTP client:** Go-Resty.
- **Testing:** Python + pytest as a black-box E2E layer only — spawns the
  compiled binary as a subprocess and asserts on behavior from the outside.
  No pytest inside the Go build path.
- **No Playwright, no headless browser anywhere.** Confirmed via live curl
  testing that CodeChef's IDE run/poll flow and login flow both work fully
  headless over plain HTTP.

### Package layout (proposed)

```
chefmate/
  cmd/
    chefmate/            # main package, Cobra root command
  internal/
    tui/
      model.go            # root Bubble Tea model, tab switching
      panes.go             # pane rendering (list, pager, editor status, verdict)
      home.go               # Home tab: login / exit / open contest
      contest.go            # Contest tab: problem list
      problem.go             # Problem pager view + run/submit actions
    proxy/                   # renamed conceptually to "client" — talks to CodeChef
      client.go               # Resty client setup, cookie jar, csrf token cache
      auth.go                  # login flow
      run.go                    # run + poll
      submit.go                  # submit + poll + status-table fetch/parse
      types.go                    # shared structs: RunResult, SubmitResult, Verdict enum
    runner/                        # abstraction so backend is swappable
      interface.go                  # Runner interface (Run, Submit)
      remote.go                      # CodeChef implementation (wraps proxy/)
      local/                          # FUTURE: Polyvia-backed local runner
    editor/
      launch.go                       # shell out to $EDITOR / user-preferred editor
    session/
      session.go                       # cookie persistence, csrf token lifecycle
  pkg/
    langmap/
      langmap.go                        # numeric language ID <-> name/extension map
  docs/
    schemas/                             # JSON schemas for API responses (as understood)
    API_CONTRACT.md                       # canonical copy of section 2 below
  tests/
    e2e/                                   # pytest black-box suite
  go.mod
```

Note: adjust naming once scaffolding starts if something reads awkward in
practice — this is a starting skeleton, not gospel.

---

## 2. Confirmed API Contract

All endpoints reverse-engineered via DevTools (XHR/Fetch inspection) and
verified with live curl calls against production CodeChef.

### 2.1 Login

```
GET https://www.codechef.com/api/codechef/login
```
Returns JSON with a `form` key containing embedded HTML. Extract from that
HTML:
- `csrfToken` (login-scoped — distinct from the Run-flow csrf token)
- `form_build_id` (regenerates on every failed login attempt — re-extract
  before retrying)

```
POST https://www.codechef.com/api/codechef/login
```
Multipart fields: `name`, `pass`, `csrfToken`, `form_build_id`,
`form_id=ajax_login_form`.

On success, the anonymous `SESS...` cookie upgrades in place to an
authenticated value — no new cookie name appears. Cookie-jar persistence
through login is sufficient for all subsequent authenticated requests.
No Cloudflare / CAPTCHA encountered anywhere in the flow.

### 2.2 Run (IDE "Run" — no verdict comparison, just execution)

```
GET https://www.codechef.com/ide          # or the problem's IDE page
```
Page HTML embeds `window.csrfToken` (JS global) — extract once per session.
This token + cookie pair is reusable across many Run calls; no need to
refetch per request.

```
POST https://www.codechef.com/api/ide/run/{problemCode}
```
- `problemCode` = `"all"` for the standalone `/ide` page, or a real code
  (e.g. `"ALTARR"`) for an actual problem. Lives in the URL path, not a
  body field.
- Multipart fields: `sourceCode`, `language` (numeric ID — see langmap),
  `input`, `contestCode` (`"PRACTICE"` confirmed for practice problems;
  live-contest value still unconfirmed), `isCodeVisualizer=0`.
- Header: `x-csrf-token` = the token extracted above.
- Response is immediate and async: `{code_status: -1, timestamp}`.

```
GET https://www.codechef.com/api/ide/run/{problemCode}?timestamp={job_id}&isCodeVisualizer=0
```
Poll until `code_status != -1`.
- `code_status` is **only** job state: `-1` = running, `0` = done. It is
  **not** the verdict.
- Real verdict lives in the `result` field. Enum (extracted directly from
  CodeChef's JS bundle, not guessed):

  | Code | Meaning |
  |------|---------|
  | 0 | Not running |
  | 11 | Compilation error |
  | 12 | Runtime error |
  | 13 | Time limit exceeded |
  | 15 | Successfully executed |
  | 17 | Memory limit exceeded |
  | 19 | Illegal system call |
  | 20/21/22 | Internal server error |
  | 30 | Submission limit reached |
  | 40 | Submission not found |
  | 100 | Execution timeout |
  | 201 | Connection failure |

- Compiler/runtime error text is in `stderr` (**not** `cmpinfo` — that
  field stayed empty across all testing).
- `signal` is noise for Run — language/runtime-specific, not reliable for
  verdict logic (e.g. Python div-by-zero gave `signal: 1`, not a real Unix
  signal). Do not branch on it here.
- Run has no Wrong Answer concept — it never compares output. Diffing
  actual vs expected output for sample testcases is `runner`'s own job,
  done client-side after fetching `stdout`.

### 2.3 Submit (separate backend path, its own status vocabulary)

```
POST https://www.codechef.com/api/ide/submit
```
Multipart fields: `sourceCode`, `language` (same numeric map as Run),
`problemCode`, `contestCode`. No csrf token needed. No `input` or
`isCodeVisualizer` fields.

Response is instant (not the async timestamp-job pattern Run uses):
```json
{"status": "OK", "upid": <submissionId>}
```

```
GET https://www.codechef.com/api/ide/submit?solution_id={upid}
```
Returns:
- `result_code` (string enum — `"wrong"`, `"runtime"`, `"accepted"`
  confirmed so far; compile/TLE/partial variants not yet observed)
- `signal` (meaningful here, unlike Run — saw `"OTHER"` for a runtime error)
- `score` (null in samples so far; likely populates for partial-scoring
  problems)
- `testcase_verdicts` / `testcase_explanations` (empty arrays in every
  sample seen so far)

**Decision:** Do not parse `result_code` / `testcase_verdicts` for the
final verdict. Instead:

```
GET https://www.codechef.com/error_status_table/{submissionID}/
```
Returns raw HTML status table with per-testcase Correct/Wrong + time,
per-subtask score %, and Total Score %. ChefMate parses **this** HTML and
displays it as the verdict — simpler than the async status-vocabulary
dance Run required, and it's the same table a human sees on the website.

---

## 3. Language Map

Numeric `language` IDs captured from the CodeChef IDE page — pull the full
table into `pkg/langmap/langmap.go` as a `map[int]LanguageInfo{Name, Ext}`.
(Populate from the DevTools capture already on hand when scaffolding
starts — not reproduced here to avoid staleness in this doc.)

---

## 4. TUI Flow (design locked, not yet built)

Bubble Tea tabs:

1. **Home tab** — login / exit / open contest.
2. Opening a contest spawns a **new tab** showing the problem list for that
   contest.
3. Selecting a problem opens a **pager view** of the problem statement.
   - A code file is created with the correct extension and opened in the
     user's preferred editor via shell-out (`internal/editor`).
4. **Run against samples** — shown inline in the same tab (uses the Run
   flow, diffs stdout against each sample's expected output client-side).
5. **Submit** (optional) — shows the real verdict, parsed from the
   `error_status_table` HTML.
6. Contest tab updates the problem's status (solved / attempted) once a
   submission comes back Accepted.

---

## 5. Future Scope (not in v2.0 initial build)

Integrate **Polyvia** (separate project — sandboxed code execution engine)
as an alternate **local** execution backend, alongside the CodeChef remote
judge:

- `internal/runner/local/` implements the same `Runner` interface as the
  CodeChef-backed implementation.
- Selectable via a `--backend` flag (`remote` default, `local` for Polyvia).
- Lets users run against samples without hitting CodeChef at all, useful
  for airplane-mode practice or avoiding rate limits during iteration.

---

## 6. Open Items (non-blocking, tracked for later hunts)

1. `contestCode` value when running from inside a **live contest** (vs
   practice) — only `"PRACTICE"` confirmed so far.
2. The `ide` cookie has a 30s `Max-Age` — untested against slow compiles
   (Java, heavy C++ templates). May need a keep-alive/refresh strategy.
3. `error_status_table` HTML edge cases unconfirmed: compile-error case,
   multi-subtask problems, partial-score rendering. Need real samples of
   each before the parser can be considered complete.
4. Rate-limit / cooldown behavior on rapid resubmit — unconfirmed.
5. Poll interval/cadence for Submit not yet measured — needs empirical
   timing before hardcoding into the Go poll loop (Run's cadence is
   already informally known from testing; Submit's isn't).

## 7. Not Started — Next Hunt Candidates

- Problem statement fetch endpoint (needed for the TUI pager view).
- Problem list for a contest endpoint (needed for the contest tab).
- Contest list / open-contest endpoint (needed for the Home tab).

These three are the remaining gap between "core Run/Submit loop confirmed"
and "full TUI flow has real data behind every screen." Recommended order:
problem list → problem statement → contest list, since the first two are
needed to even test the third meaningfully end-to-end.

---

## 8. Scaffolding Order (suggested)

1. `pkg/langmap` — static data, zero dependencies, do first.
2. `internal/session` — cookie jar + csrf token cache, needed by everything.
3. `internal/proxy/auth.go` — login, since Run/Submit both need an
   authenticated session for anything beyond public practice problems.
4. `internal/proxy/run.go` + `submit.go` — core loop, already fully speced
   above.
5. `internal/runner` interface + `remote.go` wrapping proxy — gives you a
   clean seam for the future Polyvia backend without touching TUI code.
6. `internal/tui/model.go` — root Bubble Tea model + Home tab only, wire to
   login first to prove the whole chain works end-to-end.
7. Contest tab, problem pager, run-in-tab, submit-in-tab — once the spine
   is proven.
8. `tests/e2e` pytest harness — bring in parallel with step 6 onward so
   regressions get caught as TUI is built, not after.
