# Lessons, regressions and audit candidates

## Historical evidence (not a fresh verification)

The 3,351-line supplied conversation includes early troubleshooting, a bilingual manual draft and repeated later excerpts of refactoring/testing work. Filter duplicated material, obsolete defaults and provider-specific delivery details. The other-scraper manual is a visual starting point only; do not import its Required Keywords or business logic. Do not carry historical instructions for bypassing service restrictions into the maintenance protocol.

- v1.0.1: long paths, account-state timeout and exact discovery counts superseded initial README claims about no reset. Preserve correct reporting; local state alone cannot establish entitlement.
- Early concurrent responses advanced a global account index more than once for the same identity and could index past Count. Empty/exhausted states must be safe and duplicate state reports idempotent. Historical 404 cascade followed a change of authenticated catalog view during pagination. Current code still warrants a consistency review, not an assumption that this issue is fully fixed.
- v1.0.2 (commit `8cf5c5d` and related): login throttling was reported as invalid JSON; distinguish HTTP errors before parsing. Introduced bounded wait/retry settings, legacy JSON compatibility and injected HTTP handler. Later network retry support and current 35/30-second defaults supersede old 5/15 values.
- v1.0.2 also fixes no-account cleanup NullReferenceException, non-timeout page exception dereference, unescaped TimeSpan format, short credential masking, relative user profile links, path prefix errors, decimal HRESULT with 0x, inaccurate account logs and repeated forbidden-request retry. Preserve safe error paths; do not restore recursive denial retries. Keep pure helper extraction and current regression fixtures.
- `fafa71e`: sliding page ETA, login progress and state accounting. Initial login ETA must include known waits; the historical first measurement alone omitted them. Respect current code rather than outdated narrative or duplicated transcripts.
- `49d7ea7` v1.0.3: recorded eight simulated download-flow tests and distinct configured/enabled/logged-in diagnostics. Historical implementation changed retry and network-state behavior after quotas; preserve truthful diagnostics and safe stopping, not mechanisms to circumvent quotas.
- `2686738` v1.0.4: direct category/listing URLs added. Verify kind detection, allowed origins and query construction with synthetic benign fixtures.
- Historical Linux auxiliary test runs reported 147/148, 181/182, 202/203, then 210/211 passed, with a Windows-path discrepancy; earlier builds claimed net48 compilation and eight new tests passed. These are historical claims, not current net48 Windows execution. Do not weaken path tests.

## Current static candidates (verify before fixing; no implicit authorization)

- High: Program DEBUG logs complete username/password; GoodFonAuth DEBUG logs response content. Release masking does not make DEBUG safe. Remove secret exposure in a scoped task and test redaction with harmless fixtures.
- High: ProcessUrl obtains discovery with available authenticated client, then reselects an available account for page cookies; when state changes, the catalog view can change or become anonymous. Preserve consistent authorized session or stop/re-discover safely. Do not silently continue with a stale page count.
- High: raw search terms are concatenated into output paths; direct URL sanitization is not a containment check. GetUrlKind/ToAbsoluteUrl use string heuristics; validate allowed scheme and origin, redirect handling and path containment before any authorized network or disk operation.
- High: separate history check/register allows concurrent duplicate work; File.WriteAllBytes can overwrite another file with same name; history set is updated before durable append; file/history persistence is not transactional. Add failure/collision tests, preserve original data and never delete unrelated files.
- Medium: success log reads mutable CurrentIndex after completion rather than identity of completed request. Separate immutable outcome metadata; do not promise exactly-once counters without evidence.
- Medium: file response buffer and placeholder size heuristic do not establish valid image contents or bounded memory; audit actual payload validation, size and streaming when requested.
- Medium: native automation, synchronous waits and Environment.Exit complicate cleanup and cancellation; isolate and verify lifetime without touching live services or desktop. Existing recursive retry branches are not an architecture to extend.
- Maintenance: `Docs/CHANGELOG.md` marks v1.0.4 and v1.0.3 both current; tests project has obsolete packages.config comment. Correct in a relevant scoped documentation/release task rather than modifying now. Source project and tests already use PackageReference.
