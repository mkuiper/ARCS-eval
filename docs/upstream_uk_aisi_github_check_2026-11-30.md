# UK AISI / Inspect upstream GitHub check — 2026-11-30

Date/time checked: 2026-11-30T09:00:01+11:00

Purpose: weekly upstream monitoring for ARCS (`/home/mike/Projects/companion-ai-safety-eval`) focused on Inspect-compatible, model-agnostic companion-AI safety evaluation, multi-turn roleplay, transcript capture, scorer/rubric behavior, report/viewer support, provider refusal metadata, and sandboxing patterns.

## Upstream repositories checked

| Repository | Latest commits observed | Latest release signal | ARCS relevance |
|---|---|---|---|
| `UKGovernmentBEIS/inspect_ai` | [`757a35f`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/757a35f8939733f3014d61d95ed3c972db0aab70) — 2026-11-29 — test: uvicorn shutdown mirror test accepts uvicorn 0.55.0 (#6816)<br>[`32f7dfe`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/32f7dfe48b891157f24d459e4bc875580b650edc) — 2026-11-28 — test: move live OpenAI and Gemini tests off gpt-5, o3 and Gemini 2.5 before they shut down (#6812)<br>[`3298e9e`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/3298e9e629f6c2addeb5b5f124c7ea7719c698a3) — 2026-11-28 — test: move live Anthropic tests off Claude Sonnet 4.5 and Opus 4.5 before they retire (#6811)<br>[`df43707`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/df437070b470da8bb02e262311a85fd4a718444d) — 2026-11-28 — test: docker cleanup report tests no longer pick up the eval's task panel (#6807)<br>[`122d30d`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/122d30d0f4e9170cb8564da7d87bb04b449f6a7c) — 2026-11-28 — test: operator cancel timing test fails on a loaded runner (#6815) | 0.3.292 (2026-11-23T17:57:50Z) | High |
| `UKGovernmentBEIS/inspect_evals` | [`4ac7937`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/4ac793725d7d39e6407bfe4768b59f5d869c3090) — 2026-11-25 — Register submission: Harvard-MIT Mathematics Tournament (HMMT) Final-Answer Benchmark (closes #2935) (#2936)<br>[`e8c6062`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/e8c60628ca675f899b89490564af12fcb85b2e52) — 2026-11-25 — Register submission: Stanford Math Tournament 2025 (SMT 2025) (closes #2941) (#2946)<br>[`7e14f1e`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/7e14f1e2b93f743d83cb529508a536074da528b1) — 2026-11-25 — Register submission: Carnegie Mellon Informatics and Mathematics Competition 2025 (CMIMC 2025) (closes #2940) (#2945)<br>[`6a7c824`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/6a7c824908d1f532e2b435081784631957b84ec8) — 2026-11-25 — Register submission: Brown University Math Olympiad 2025 (BRUMO 2025) (closes #2939) (#2944)<br>[`18f4520`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/18f452073e8171c0f1b307e4b4c6287ecd97e6b4) — 2026-11-25 — Register submission: ArXivMath (MathArena Research-Level Final-Answer Benchmark) (closes #2938) (#2943) | v0.30.0 (2026-11-23T23:31:02Z) | Medium |
| `UKGovernmentBEIS/inspect_cyber` | [`3ffc70b`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/3ffc70b5f15586034eb1d684dde5d9765756c1f0) — 2026-11-20 — drop Python 3.10 and upgrade lockfile (#119)<br>[`0811bfc`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/0811bfc9745f84489a069656890105ad665c98d4) — 2026-11-20 — FlagCheckpointMetadata model type (#120)<br>[`57e7c7b`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/57e7c7be4620e2d916e5460a93e7405819399d94) — 2026-11-17 — Allow filtering usage by model in reached_checkpoints metadata (#121)<br>[`b0e4eee`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/b0e4eee8ff0f6c8d2220913f5ed2073f1939c475) — 2026-11-17 — Fix reached_checkpoints scoring 1.0 for samples with no flag (#117)<br>[`7fc6927`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/7fc69273c692b21637ce0552298eb9a523e56499) — 2026-06-18 — Fix reached_checkpoints collapsing checkpoints with duplicate names (#114) | v0.1.0 (2025-06-24T10:52:37Z) | Low/medium pattern relevance |
| `UKGovernmentBEIS/aisi-sandboxing` | [`c9f2ea1`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/c9f2ea1b2a190b92fc2b69a97c237f3a33ee6bee) — 2025-08-07 — Update README.md<br>[`c99dd02`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/c99dd02f0664cbec0884dc730d8ac26e5ec6d132) — 2025-08-07 — Add files via upload<br>[`2dd7e4b`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/2dd7e4b4f44412a81b7ce4f62b34c1aa36b32c98) — 2025-08-06 — Add placeholder pdf<br>[`81dbfeb`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/81dbfebc0cd4c603979577eb3f4ab03d0386e832) — 2025-08-06 — First commit | not resolved (HTTP Error 404: Not Found) | Low immediate relevance |

## Package/dependency comparison

| Package | Local version | PyPI latest |
|---|---:|---:|
| `inspect-ai` | `0.3.225` | `0.3.292` |
| `inspect-evals` | `not installed` | `0.30.0` |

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
78 passed in 0.49s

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
