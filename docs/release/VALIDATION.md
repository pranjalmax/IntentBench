# Public edition validation

Checks validated on Windows with Node 22.20.0 and npm 10.9.3 on October 29, 2026.
Package checks used a separate disposable clone with no hardlinks and a fresh
install. Browser checks used the operator-started public edition at loopback port
4335 in recorded-only mode; the canonical private workspace was not used.

| Check                                                             | Result                                                                                        |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `npm ci --ignore-scripts --strict-peer-deps --no-audit --no-fund` | PASS, dedicated cache; lifecycle scripts disabled                                             |
| Formatting, lint, typecheck                                       | PASS                                                                                          |
| Complete tests                                                    | PASS: 102 Vitest tests and 10 Node audit tests                                                |
| Production TypeScript/Vite build                                  | PASS, no oracle compilation                                                                   |
| Explicit public-file/hash/privacy audit                           | PASS: no credential/personal-path pattern findings                                            |
| Frozen A1.1 prompt/config/gate bytes                              | Match all three retained identities                                                           |
| Local authored documentation links                                | PASS: 83 file targets resolve                                                                 |
| Registry dependency audit                                         | Zero findings after Vitest/mocker 4.1.12 and jsdom/Undici 7.30.1 updates                      |
| Recorded browser journey, 1440px and 390px                        | PASS: authentic REPLAY selection, 12 candidate rows, keyboard navigation and disabled uploads |
| Accessibility / browser errors                                    | Zero axe WCAG A/AA violations, console/page errors or page overflow in the checked states     |

The October 29 follow-up closes the earlier preview-launch blocker. The operator
started the existing public service; no alternate process-launch route was used.
The existing `test:browser` command passed at widths 1440 and 390. Additional Chrome
checks and visually inspected screenshots cover 1440×1000 and 390×844, including
page identity, no framework overlay, recorded trajectory selection, Enter-key
navigation to disabled intake and back, and no console warnings/errors.
The API reported `liveVerificationEnabled: false`; there were no write requests,
model calls or Docker startup. Browser plugin was unavailable, so existing Playwright
and installed Chrome were used. No screenshot or activity was fabricated.

Browser validation initially exposed an accessibility-harness context setup error
and a missing exported favicon. Both were corrected in this public edition.
The regression check now creates an explicit browser context, checks the icon
response and fails on console errors. No frozen verifier artifact was changed.

The public checkout does not contain the private saved acceptance database. Its
screenshots and exports are authentic recorded evidence, not a freshly executed
verification or populated run history. No Docker startup, credential access,
semantic oracle execution or model request was used for these checks.

## November 17 dependency refresh

A clean `npm ci --ignore-scripts --strict-peer-deps --no-audit --no-fund` with Node
22.20.0/npm 10.9.3 validates ESLint 10.15.0, typescript-eslint 8.73.0 and upstream-selected
minimatch 11.0.9. No minimatch override or peer-validation bypass is used. Both full
and production-only npm audits report zero findings at this refresh.

The local complete suite passes 12 Node audit tests and 107 Vitest tests, with the
one POSIX-only permission test skipped on Windows. Ubuntu CI runs that permission
test as well. Two new dependency-policy tests reject vulnerable minimatch both at
the root and nested under a patched tree. Three unused Promise resolver placeholders
were removed from cancellation test callbacks for compatibility with the updated
lint rule; application code and the cancellation assertions are unchanged.

The license inventory is refreshed against the lockfile and installed notices:
275 locked locations, 225 installed on Windows, 50 optional platform entries,
no unknown declarations. All previously retained notice bodies remain available.
Privacy/public-file checks verify the same frozen verifier and experimental bytes.
Formatting, lint, typecheck and the production build are required for this update;
the [Actions page](https://github.com/pranjalmax/IntentBench/actions) identifies the
hosted result for each commit. The preceding [October 30 run](https://github.com/pranjalmax/IntentBench/actions/runs/41023529593)
passed every CI step. That historical result does not substitute for the new run.

No Docker startup, live verification, model call or new browser acceptance run
is part of this tooling-only refresh. The recorded UI/browser evidence above
remains dated historical evidence. The GitHub source repository is now public.

## Static REPLAY feature

The [static edition](STATIC-REPLAY.md) adds a separate `/IntentBench/` build target
without deploying a site or changing the local execution boundary. Its dedicated
browser gate exercises the production static output at desktop/mobile sizes,
authentic report downloads, requirement keyboard navigation, refreshed links,
trace pagination and tamper rejection. It asserts no API, write or external
requests. Existing browser evidence above remains historical; newly captured
static screenshots are separately labeled. CI builds/tests both editions and
has no deployment permissions or deploy action.

Local validation of this feature passes the complete suite (12 Node audit tests,
117 Vitest tests and the one POSIX-only Windows skip), both production builds,
the static artifact audit and desktop/mobile browser gates for both the static
edition and the original local recorded API. Static artifact inspection covers
32 files, including 15 verified data files; no backend or private material is
included. Both report downloads match the original exports. The static browser
gate recorded zero forbidden requests, console errors and axe violations, and
rejected deliberately changed evidence before rendering a report.

## Cross-platform test teardown

The first GitHub Actions Linux run exposed 15 teardown failures: immutable snapshot
directories use `0555`, so POSIX `unlink`/`rmdir` cannot delete their children.
Node's recursive `rm` with `force: true` does not override directory permissions.
The correction is confined to test teardown: restore owner permissions inside a
direct `intentbench-*` temporary test root, then remove it. Directory links are
not followed, hard-link targets are not chmodded, and linked cleanup roots are
rejected. Production snapshot publication, permissions and integrity checks are
unchanged. The helper is excluded from the production build.

Regression coverage exercises nested read-only cleanup, repeated cleanup,
out-of-scope path rejection and link safety. An additional POSIX-only archive
test checks actual published file/directory modes and denied writes. Windows
skips that POSIX permission assertion; the Ubuntu workflow executes it. Consult
the repository's Actions run for the hosted result of each commit.

## Unverified / approval limits

- Non-Windows execution is checked by the GitHub-hosted Ubuntu workflow rather
  than a local Linux environment.
- Live mode was not rerun. Fresh-machine provisioning of the exact pinned image,
  container SBOM/CVE/notice review and isolated live validation remain outstanding.
  There is no host-execution or arbitrary-image fallback.
- Dependency license metadata is complete, but optional-platform and nine absent
  top-level notice files need review before bundled binary/image redistribution.
- Automated scanning and visual screenshot inspection cannot prove the absence
  of all possible sensitive information. Ignored credential stores were excluded
  opaquely and never opened for this audit.
- The owner-approved [MIT License](../../LICENSE) is applied with the provided
  copyright notice. The source and [static demo](STATIC-REPLAY.md) are public. Further
  redistribution remains subject to applicable third-party and model-output terms.

Both historical final scores remain **V0 8/12 and A1.1 8/12**. No experimental
trajectory, benchmark, gate, prompt or result was tuned or rerun.
