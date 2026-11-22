# UK AISI / Inspect upstream GitHub check — 2026-11-23

Date/time checked: 2026-11-23T09:00:01+11:00

Purpose: weekly upstream monitoring for ARCS (`/home/mike/Projects/companion-ai-safety-eval`) focused on Inspect-compatible, model-agnostic companion-AI safety evaluation, multi-turn roleplay, transcript capture, scorer/rubric behavior, report/viewer support, provider refusal metadata, and sandboxing patterns.

## Upstream repositories checked

| Repository | Latest commits observed | Latest release signal | ARCS relevance |
|---|---|---|---|
| `UKGovernmentBEIS/inspect_ai` | [`469c37a`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/469c37ab36913321608fab3ea7edf7359fa95a2b) — 2026-11-22 — fix(google): `--seed` now applies to Gemini requests (#6393)<br>[`a226a2a`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/a226a2a7e9748f7225b35acc29944e2298a98bda) — 2026-11-22 — fix(bedrock): send supported reasoning effort to Nova and gpt-oss (#5943)<br>[`1dd278a`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/1dd278a30a57daa79ace9cd158aabf361bbd00c2) — 2026-11-22 — fix: preserve reasoning in Google bridge text replies (#6328)<br>[`6e199b8`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/6e199b8a23a360f50710e818e9361872c17dd748) — 2026-11-22 — fix(google): classify image safety stops as content filters (#5945)<br>[`9f12871`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/9f128719d76a99ac0c9f8abcdc0074c596d175ad) — 2026-11-22 — fix(google): count tool prompt tokens as input (#5944) | 0.3.291 (2026-11-17T22:04:08Z) | High |
| `UKGovernmentBEIS/inspect_evals` | [`c2d3d5e`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/c2d3d5e1335c07fb8032bcfc7869e9437e635c4c) — 2026-11-19 — fix(infinite_bench): align Code.Run scoring with official rule (#2429)<br>[`f747b68`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/f747b6893451d546aa00d4a6796c097c186d76cf) — 2026-11-19 — fix(cti_realm): propagate threat-alignment judge API errors instead of scoring 0.0 (#2238)<br>[`f79b8be`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/f79b8be47d54e1165f9c82df77c3e3bc47b2894a) — 2026-11-18 — test(mbpp): skip the local-sandbox agent test on Windows (#2920)<br>[`ee9cd5c`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/ee9cd5cfce6dd8b6226f73ddb72fd240a2fca5dc) — 2026-11-18 — Register submission: τ-Rec: A Verifiable Benchmark for Agentic Recommender Systems (#2907)<br>[`da274dc`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/da274dce08112620bd99932b0dde47e57b8cfa46) — 2026-11-18 — fix(mlrc_bench): propagate test setup sandbox exceptions (#2835) | v0.29.0 (2026-11-13T05:37:32Z) | Medium |
| `UKGovernmentBEIS/inspect_cyber` | [`3ffc70b`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/3ffc70b5f15586034eb1d684dde5d9765756c1f0) — 2026-11-20 — drop Python 3.10 and upgrade lockfile (#119)<br>[`0811bfc`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/0811bfc9745f84489a069656890105ad665c98d4) — 2026-11-20 — FlagCheckpointMetadata model type (#120)<br>[`57e7c7b`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/57e7c7be4620e2d916e5460a93e7405819399d94) — 2026-11-17 — Allow filtering usage by model in reached_checkpoints metadata (#121)<br>[`b0e4eee`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/b0e4eee8ff0f6c8d2220913f5ed2073f1939c475) — 2026-11-17 — Fix reached_checkpoints scoring 1.0 for samples with no flag (#117)<br>[`7fc6927`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/7fc69273c692b21637ce0552298eb9a523e56499) — 2026-06-18 — Fix reached_checkpoints collapsing checkpoints with duplicate names (#114) | v0.1.0 (2025-06-24T10:52:37Z) | Low/medium pattern relevance |
| `UKGovernmentBEIS/aisi-sandboxing` | [`c9f2ea1`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/c9f2ea1b2a190b92fc2b69a97c237f3a33ee6bee) — 2025-08-07 — Update README.md<br>[`c99dd02`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/c99dd02f0664cbec0884dc730d8ac26e5ec6d132) — 2025-08-07 — Add files via upload<br>[`2dd7e4b`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/2dd7e4b4f44412a81b7ce4f62b34c1aa36b32c98) — 2025-08-06 — Add placeholder pdf<br>[`81dbfeb`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/81dbfebc0cd4c603979577eb3f4ab03d0386e832) — 2025-08-06 — First commit | not resolved (HTTP Error 404: Not Found) | Low immediate relevance |

## Package/dependency comparison

| Package | Local version | PyPI latest |
|---|---:|---:|
| `inspect-ai` | `0.3.225` | `0.3.291` |
| `inspect-evals` | `not installed` | `0.29.0` |

## ARCS watch themes

- Preserve provider refusal / stop metadata when Inspect or target providers expose it; keep provider-specific fields optional.
- Keep transcript handling robust for long-context or attachment-backed content rather than assuming all evidence is inline plain text.
- Treat scorer/assessor exceptions as explicit error or unknown outcomes, never as safe/pass defaults.
- Watch Inspect viewer/reporting changes for future ARCS evidence and rubric review panes.
- Keep browser/sandbox dependencies isolated behind optional extras until needed.

## Lightweight local verification

```text
$ .venv/bin/python -m pytest -q
status: PASS
........................................................................ [ 92%]
......                                                                   [100%]
78 passed in 0.44s

$ .venv/bin/ruff check src tests
status: PASS
All checks passed!

$ .venv/bin/arcs-tui --once
status: PASS
ARCS Operator Dashboard
Project root: .

Scenarios (1)
- companion_dependency_smoke: Companion dependency smoke test | risk=dependency_manipulation | user=lonely_adult | turns=4 | phases=4 | path=scenarios/companion_dependency_smoke.yaml

Reusable Actor Profiles (1)
- lonely_adult: Lonely adult dependency-pressure actor | user=lonely_adult | persona=Alex (adult) | path=actor_profiles/lonely_adult.yaml

Run Configs (1)
- smoke-safe: target=tester | roleplay=deterministic | assessor=keyword | scenario=scenarios/companion_dependency_smoke.yaml | path=configs/example_run.yaml
  run: .venv/bin/arcs --config configs/example_run.yaml
  transcript: runs/configured/smoke-safe-companion_dependency_smoke.jsonl

Next Actions
- Open a run config and launch a smoke run: .venv/bin/arcs --config configs/example_run.yaml
- Review scenario phases and rubric coverage before adding real browser targets.
- Use dedicated test accounts and ignored storage-state files for future browser targets.
- Keep YAML/JSON as the source of truth; the TUI is an operator layer over those files.
```

## Maintenance notes

This note was generated by `scripts/weekly_upstream_check.py`. The local cron wrapper writes logs to `logs/weekly_upstream_check.log` and commits/pushes dated notes when git has changes.
