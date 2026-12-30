## Nancy Singh

I work on browser testing tools and LLM reliability (open to work). 2026 CS graduate, Delhi.

### Open source

23 PRs merged: 10 into Google's Puppeteer and Chrome DevTools MCP, 3 into Canonical's Pebble and ops (the Python framework for Juju charms), 1 into CNCF's Jaeger, 3 into Failproof AI, 1 into TraceRoot, 1 into OpenSSF's Darnit, 1 into Caeser, 1 into PipeCD, 1 into Hugging Face, 1 into Confident AI's DeepEval, a co-authored example in Instructor, plus bugs I found in Microsoft Playwright, Twenty and Documenso that their teams fixed.

- **Puppeteer** · [#15587](https://github.com/puppeteer/puppeteer/pull/15587) WebSocket handshake timeout · [#15590](https://github.com/puppeteer/puppeteer/pull/15590) `setGeolocation(null)` clears the override · [#15595](https://github.com/puppeteer/puppeteer/pull/15595) `respond()` skips undefined headers on CDP · [#15697](https://github.com/puppeteer/puppeteer/pull/15697) BiDi `respond()`/`abort()` no longer reject for gone requests · [#15653](https://github.com/puppeteer/puppeteer/pull/15653) BiDi `respond()` lets `contentType` replace a content-type header · [#15728](https://github.com/puppeteer/puppeteer/pull/15728) BiDi `emulateTimezone('GMT')` no longer sends an empty timezone
- **Chrome DevTools MCP** · [#3144](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3144) · [#3148](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3148) · [#3198](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3198) · [#3199](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3199) console, network and Lighthouse fixes
- **Canonical ops** · [#2867](https://github.com/canonical/operator/pull/2867) exec checks keep `user-id`/`group-id` 0 (root) when Pebble layers are merged
- **Canonical Pebble** · [#1158](https://github.com/canonical/pebble/pull/1158), [#1162](https://github.com/canonical/pebble/pull/1162) plans reject negative check thresholds and out-of-range TCP ports
- **Failproof AI** · [#1213](https://github.com/failproofai/failproofai/pull/1213) dashboard reads Claude Code transcripts from `CLAUDE_CONFIG_DIR` when it is set, instead of showing no sessions · [#1215](https://github.com/failproofai/failproofai/pull/1215) install check finds hooks there too
- **TraceRoot** · [#3007](https://github.com/traceroot-ai/traceroot/pull/3007) E2E screenshots go to Playwright's test output folder instead of hardcoded /tmp/ paths that break on Windows
- **CNCF Jaeger** · [#4939](https://github.com/jaegertracing/jaeger-ui/pull/4939) empty-string GenAI tool fields no longer disappear from the trace view
- **Caeser** · [#41](https://github.com/caeser-org/caeser/pull/41) first-investigation walkthrough for the Go CI investigation engine, from CI log to PR comment, no model credentials needed
- **OpenSSF Darnit** · [#959](https://github.com/darnitdevorg/darnit/pull/959) fixed both GitHub Actions audit examples in the docs, which failed as written
- **PipeCD** · [#7675](https://github.com/pipe-cd/pipecd/pull/7675) ECS images with both a tag and a digest keep a correct image name
- **sentence-transformers** · [#4204](https://github.com/huggingface/sentence-transformers/pull/4204) PListMLE custom rank discount received a mask instead of ranks
- **DeepEval** · [#3470](https://github.com/confident-ai/deepeval/pull/3470) JSON dataset loader crashed on null `tools_called`/`expected_tools` (reported as [#3469](https://github.com/confident-ai/deepeval/issues/3469))
- **Instructor** · proposed a claim-decomposition example for fact-checking pipelines ([#2531](https://github.com/567-labs/instructor/pull/2531)); the maintainer incorporated it into `main` with co-author credit ([d1cfa23](https://github.com/567-labs/instructor/commit/d1cfa23b59049a106c6cc1963d1dc129795e8e57))
- **Playwright** · reported [#43459](https://github.com/microsoft/playwright/issues/43459), a codegen escaping bug, fixed in [#43472](https://github.com/microsoft/playwright/pull/43472)
- **Documenso** · reported [#3445](https://github.com/documenso/documenso/issues/3445), ~26 redundant `waitForTimeout` calls (~27.5 s of fixed sleep) found by parsing the E2E suite with the TypeScript Compiler API, fixed in [#3536](https://github.com/documenso/documenso/pull/3536)
- **XERJ Corpus Hub** · my #3199 fix is indexed as a [contributor corpus](https://hub.xerj.org/contributors/nancy6547), a reference library AI coding agents search before writing code
- **Twenty (YC)** · reported [#28342](https://github.com/twentyhq/twenty/issues/28342) with the root cause; Twenty’s co-founder Charles Bochet wrote and merged the fix [#28421](https://github.com/twentyhq/twenty/pull/28421)
- **Failproof AI** — [#1213](https://github.com/failproofai/failproofai/pull/1213),
                    - [#1215](https://github.com/failproofai/failproofai/pull/1215),
                    - [#1219](https://github.com/FailproofAI/failproofai/pull/1219)

### Projects

| | |
|---|---|
| [antei](https://github.com/nancy6547/antei) · [npm](https://www.npmjs.com/package/@nancys6549/antei) | Finds, fixes and proves flaky Playwright tests: millisecond static scan, safe auto-fix, retries-off burn-in, race hunting (finds the API response order that breaks a test), replay with secrets scrubbed, signed PR proof, ESLint plugin and GitHub Action. On 349 real flaky-fix commits from 11 OSS projects it flagged the changed line in 52 of 56 test-code fixes ([benchmark](https://github.com/nancy6547/antei/blob/main/docs/benchmark.md)). Combines Zeitaku, Junban, Saisei and ejento. |
| [Junban](https://github.com/nancy6547/junban) | Finds the API response order that breaks a flaky Playwright test. Caught 6/6 rare races by run 5; 3,000 plain reruns caught only 2/6. |
| [ejento](https://github.com/nancy6547/ejento) | Sandbox for browser AI agents over the Chrome DevTools Protocol: blocks checkout/delete/form submits and token leaks before they leave the browser (0 of 20 checkout POSTs reached the server in real-Chromium tests), rolls storage back, and injects prompt-injection and network faults. |
| [Saisei](https://github.com/nancy6547/saisei) | Records API responses once and replays them, so flaky Playwright tests become deterministic: a race-dependent test went from 47/100 to 100/100. Also replays in a chosen order to reproduce races, and flags API drift. |
| [Zeitaku](https://github.com/nancy6547/zeitaku) | Replaces hard-coded sleeps in Playwright tests with network-aware waits over CDP. Built after the Documenso #3445 analysis. |
| [HalluGuard](https://github.com/nancy6547/halluguard) | Flags RAG answer sentences their sources don't support, using an NLI cross-encoder. |
| [Kensa](https://github.com/nancy6547/kensa) | Metamorphic testing for RAG apps. |
| [Shinrai](https://github.com/nancy6547/shinrai) | Tells you if an eval gain is real or luck (paired McNemar + bootstrap CI). [Live demo](https://nancy6547.github.io/shinrai/) |
| [DocMind](https://github.com/nancy6547/docmind) | Question answering over PDFs, scanned ones included, with hybrid search. |
| [Attention-Guard](https://github.com/nancy6547/attention-guard) | Learns your personal "drifting" pattern from activity and 20-minute check-ins, and nudges you when focus slips. Runs fully on-device. |

TypeScript · Python · Playwright · Chrome DevTools Protocol · PyTorch

**Writing:** [I keep building tools that catch software lying about whether it works](https://medium.com/@singhnancy2004/i-keep-building-tools-that-catch-software-lying-about-whether-it-works-43ef67480b8e)

[nancy6547.github.io](https://nancy6547.github.io) · [LinkedIn](https://linkedin.com/in/nancy-singh-84367722a) · [X](https://x.com/Nancysingh251) · [Medium](https://medium.com/@singhnancy2004) · singhnancy2004@gmail.com
