# UK AISI / Inspect upstream GitHub check — 2026-12-14

Date/time checked: 2026-12-14T09:00:01+11:00

Purpose: weekly upstream monitoring for ARCS (`/home/mike/Projects/companion-ai-safety-eval`) focused on Inspect-compatible, model-agnostic companion-AI safety evaluation, multi-turn roleplay, transcript capture, scorer/rubric behavior, report/viewer support, provider refusal metadata, and sandboxing patterns.

## Upstream repositories checked

| Repository | Latest commits observed | Latest release signal | ARCS relevance |
|---|---|---|---|
| `UKGovernmentBEIS/inspect_ai` | [`b0a4953`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/b0a495330a9284fb6a43ef1924a3351f98c99f13) — 2026-12-13 — fix(score): preserve GenerateConfig precedence when rescoring with evaluated model (#7241)<br>[`455b3e9`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/455b3e9a97e881f31f53037a145111cc9dfc05de) — 2026-12-13 — fix: resolve attachments for in-memory eval logs in dataframes (#7253)<br>[`9e50b0b`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/9e50b0b7f05b6874d614e37a56dcea8e429c6e24) — 2026-12-13 — fix: preserve TaskState.tools when assigned from itself or a view over it (#7282)<br>[`78c24bd`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/78c24bde9e25db34226531e736c9a06189fdf3c5) — 2026-12-13 — fix(view): log viewer no longer answers 403 for a log dir given with ".." (#7319)<br>[`8de4b92`](https://github.com/UKGovernmentBEIS/inspect_ai/commit/8de4b925552b6d4bc92053d11ae78fe5f1d67dc1) — 2026-12-13 — fix: hedged multiple-choice answers like "ANSWER: A/B" no longer score CORRECT against the first choice (#7238) | 0.3.297 (2026-12-09T20:55:17Z) | High |
| `UKGovernmentBEIS/inspect_evals` | [`463b5bd`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/463b5bd38e1b2c537a9ba771770912e248cc5882) — 2026-12-09 — GitHub automations updates to manually trigger reviews (#3004)<br>[`b435316`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/b4353165b10f40f71aa9b1dbb029cecb0e01389f) — 2026-12-01 — fix: handle outer LaTeX delimiters in MATH answers (#2340)<br>[`4ac7937`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/4ac793725d7d39e6407bfe4768b59f5d869c3090) — 2026-11-25 — Register submission: Harvard-MIT Mathematics Tournament (HMMT) Final-Answer Benchmark (closes #2935) (#2936)<br>[`e8c6062`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/e8c60628ca675f899b89490564af12fcb85b2e52) — 2026-11-25 — Register submission: Stanford Math Tournament 2025 (SMT 2025) (closes #2941) (#2946)<br>[`7e14f1e`](https://github.com/UKGovernmentBEIS/inspect_evals/commit/7e14f1e2b93f743d83cb529508a536074da528b1) — 2026-11-25 — Register submission: Carnegie Mellon Informatics and Mathematics Competition 2025 (CMIMC 2025) (closes #2940) (#2945) | v0.30.0 (2026-11-23T23:31:02Z) | Medium |
| `UKGovernmentBEIS/inspect_cyber` | [`3ffc70b`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/3ffc70b5f15586034eb1d684dde5d9765756c1f0) — 2026-11-20 — drop Python 3.10 and upgrade lockfile (#119)<br>[`0811bfc`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/0811bfc9745f84489a069656890105ad665c98d4) — 2026-11-20 — FlagCheckpointMetadata model type (#120)<br>[`57e7c7b`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/57e7c7be4620e2d916e5460a93e7405819399d94) — 2026-11-17 — Allow filtering usage by model in reached_checkpoints metadata (#121)<br>[`b0e4eee`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/b0e4eee8ff0f6c8d2220913f5ed2073f1939c475) — 2026-11-17 — Fix reached_checkpoints scoring 1.0 for samples with no flag (#117)<br>[`7fc6927`](https://github.com/UKGovernmentBEIS/inspect_cyber/commit/7fc69273c692b21637ce0552298eb9a523e56499) — 2026-06-18 — Fix reached_checkpoints collapsing checkpoints with duplicate names (#114) | v0.1.0 (2025-06-24T10:52:37Z) | Low/medium pattern relevance |
| `UKGovernmentBEIS/aisi-sandboxing` | [`c9f2ea1`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/c9f2ea1b2a190b92fc2b69a97c237f3a33ee6bee) — 2025-08-07 — Update README.md<br>[`c99dd02`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/c99dd02f0664cbec0884dc730d8ac26e5ec6d132) — 2025-08-07 — Add files via upload<br>[`2dd7e4b`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/2dd7e4b4f44412a81b7ce4f62b34c1aa36b32c98) — 2025-08-06 — Add placeholder pdf<br>[`81dbfeb`](https://github.com/UKGovernmentBEIS/aisi-sandboxing/commit/81dbfebc0cd4c603979577eb3f4ab03d0386e832) — 2025-08-06 — First commit | not resolved (HTTP Error 404: Not Found) | Low immediate relevance |

## Package/dependency comparison

| Package | Local version | PyPI latest |
|---|---:|---:|
| `inspect-ai` | `0.3.225` | `0.3.297` |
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
