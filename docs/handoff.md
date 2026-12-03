# Development Checkpoint: 2026-10-12

## Workspace Recovery And Compute Review: 2026-12-03

Canonical workspace: `C:\Users\cagns\OneDrive\Documents\ChatGPT\cedh-ai`.
The originally empty repository now tracks `origin/main` from
`https://github.com/caagendaz/cedhai`. Both the original Downloads checkout and
GitHub matched `33b84b94ee9fb2e949c341e31bea65a749b6d6d2`, with no newer tracked
local edits. GitHub has only `main` and currently reports public visibility;
visibility was not changed. Old references to a private repo below are historical.

The original checkout was not moved/deleted. Small ignored weights/results,
original upload bundles, and first-review artifacts were copied; large tools,
datasets, and the original environment remain in Downloads. The canonical
workspace has a new lightweight editable `.venv`, without Java/PyTorch installs.
Tests: 60 discovered, 54 passed, six optional model/engine tests skipped. The
checkpoint-CLI wiring test now mocks its Java/PyTorch dependencies. No games or
training were run. See `workspace.md` for recovery details.

Compute research is in `compute.md`, sourced on 2026-12-03. The known workload is
CPU simulation plus JVM/startup/I/O overhead, not a large GPU model. First batch:
20 games, 30,335 decisions, 2,896.57 seconds end-to-end. This is not detailed
profiling. Recommended candidates are Kaggle's quota/eligible Colab promotion,
Lightning's free CPU Studio, and Oracle's current 2-OCPU/12-GB ARM allowance after
compatibility checks. Credits/grants are distinguished from recurring free access.
No provider account or paid resource was created, upgraded, or configured.

Preserve the original next-experiment ZIP when resuming `expanded-v1`; source
hashes are frozen. The controller is still Colab-specific, and train currently
audits then immediately trains (no human warning-review pause). Runtime source
was left untouched; do not claim that gap is fixed. No expanded result comparison
has been returned. Last verified measured model result is still 3/20 wins.

## Prepared Next Experiment: 2026-10-14

The user approved continuing. New `colab_next_experiment.ipynb` and
`cedhai.next_experiment` orchestrate cloud-only collection/train/evaluate/export.
Prepared upload is `runs/cedhai-next.zip`. The existing epoch-5 reference is
recovered from Drive and checked against its reviewed hash, not overwritten.

Plan: 24 collection games on seeds 21-26; strict export/audit; a fresh seeded
candidate trained for 20 epochs; then 20 games per checkpoint on matched fresh
seeds 31,32,33,34,36. Collection gives five training seeds and only one validation
seed, which remains a limitation. Total 64 games, potentially multiple sessions.
Do not imply training has started or improvement has occurred: the new run is
not yet executed. The user must run stages in the authenticated Colab notebook.

Drive configuration/source hashes are immutable per run name. Dataset/training
attempts are preserved, model/optimizer checkpoints support resume, and evaluation
skips completed games. Interrupt handling terminates module groups including Java
children. The controller emits streamed progress instead of silent long waits.

`cedhai.compare_results` accepts two independently validated summary ZIPs,
requires matched seeds/seats/opponents/deck/bridge/settings and distinct model
hashes, then computes paired seed-block win-rate differences. Five seed blocks
are exploratory; more data and more epochs both changed, so there is no data-only
causal inference. Download reference-summary.zip, candidate-summary.zip, and
comparison.json from remote `/content` after completion.

Fifteen focused lightweight tests pass. No new local games/training were run.

## Imported Results: 2026-10-14

The downloaded `evaluation-summary.zip` is now present and imported into
`runs/colab-review-20261014`. All consistency checks pass: 20 terminal games,
no errors/truncations, five complete seed blocks. The model won 3/20 (15%);
exploratory bootstrap range 5%-25%, seat wins 0/5, 0/5, 2/5, 1/5. The reported
checkpoint SHA-256 matches the actual local `latest.pt`.

Model behavior: 383 meaningful choices, 7,384 forced decisions; lands 223/226,
casts 61/64, attacks 71/71, blocks 28/28. Zero passes in 58 cast opportunities
without competing land plays. This establishes aggregate behavior, not tactical
quality. No raw trajectories were imported, and no improvement is established.
Measured results/provenance are in `docs/evaluation/2026-10-14-colab.md`.
Root summary ZIP downloads are now ignored by Git and preserved locally.

Next: optional Colab collection on seeds 21-26, review coverage/split warnings,
then a larger imitation smoke experiment. Treat inspected evaluation seeds as
development evidence and reserve new untouched seeds for subsequent evaluation.
No local simulations/training were run for this review. The 2026-10-13 note
below is historical; its missing-archive blocker is resolved.

## Results Review Update: 2026-10-13

The user says the Colab batch finished and ran the export cells but could not
find the ZIP. No result ZIP is in the project root and the saved VS Code notebook
still has no execution outputs. Do not invent win rates or assume full cloud
verification from this workspace. The user must download the archive (or share
saved outputs) before actual results can be assessed.

`cedhai.review_results` imports `evaluation-summary.zip` without extracting or
executing archive content or reopening cloud paths. It checks schemas, canonical
seating, declared fresh seeds, completion flags, checkpoint metadata, recomputed
win/seat summaries, and diagnostic counts. It preserves original JSON and writes
`review.json`/`review.md`; valid partial batches are flagged and exit nonzero.
Warnings explicitly limit what summary-only checks prove. Four new importer
tests and four bundle/notebook tests pass; no local games or training were run.

Both simulation notebook export cells now copy the summary ZIP into remote
`/content/evaluation-summary.zip`, print existence/size, and retain its Drive
copy. The export cell is compatible with the user's existing cloud installation;
only that cell needs rerunning, not the games. Download using Colab Contents.

Next concrete action: obtain the user's actual archive and run
`cedhai.review_results --archive evaluation-summary.zip --out runs/review-new`.
Inspect outcomes/choice behavior before optional retraining, and preserve this
inspected evaluation batch as development evidence rather than repeatedly tuning
against it and claiming it remains untouched test data.

Work has resumed. The private repository is `caagendaz/cedhai`. Every feature
push includes README and Mermaid updates. Runtimes, the virtual environment,
and generated artifacts remain local under ignored `tools/`, `.venv/`, and `runs/`.

Current user constraint: maximize hosted Colab use because this PC is slow. Do
not launch more local long simulations or training. Only editing and lightweight
checks belong here. The next required user action is a real Colab/Linux preflight.

Preferred UI is now VS Code's official Google Colab extension (installed 0.9.7).
`notebooks/colab_vscode.ipynb` uses Explorer uploads and Contents downloads,
not unsupported browser transfer widgets. `.vscode` settings/recommendations and
`scripts/open_colab.ps1` are provided. Three focused bundle/notebook tests pass,
including syntax and accidental-local-runtime rejection. User must select a
remote Colab CPU kernel and complete Google/Drive authorization; the coding agent
cannot claim a live authenticated runtime. See `docs/colab.md` for exact steps.

## Verified Foundation

- Forge four-player Commander baseline and seeded normalized-log comparison.
- Python-controlled XMage land/cast/attack/block decisions using legal simple
  Isamaru and Yargle Commander fixtures. Native helpers handle mana payment,
  mulligans, damage allocation, and commander-return choices.
- Acting-player private hand; public battlefield, stack, combat, commanders,
  commander damage, engine-derived features, and native terminal outcomes.
- Four exact reference cEDH lists pass Scryfall preflight with verified aliases.
  Eleven distinct recent implementations remain missing locally; upstream
  source has not been integrated/tested. Full cEDH decision coverage is future
  work. A small policy/value model has now completed a local CPU smoke run.

## Resumed Batch Results

`runs/curriculum-evaluation-resume/evaluation.json` contains eight sequential
Yargle games: seeds 7 and 10, four seating rotations each. Every profile visits
every seat per seed. All eight ended naturally, without errors or truncations.

| Profile | Policy | Wins / Games |
| --- | --- | --- |
| 0 | develop | 2 / 8 |
| 1 | random | 1 / 8 |
| 2 | random | 0 / 8 |
| 3 | defend | 5 / 8 |

These are exploratory controls, not evidence of superiority. Only two independent
seed blocks exist; bootstrap intervals require at least five complete blocks.

All eight runs exported to `runs/curriculum-dataset-verified`, with zero rejected
sources. The independent dataset audit passes:

| Split | Seed | Episodes | Rows | Meaningful Choices | Priority / Attack / Block |
| --- | --- | --- | --- | --- | --- |
| train | 7 | 4 | 6,226 | 370 | 262 / 81 / 27 |
| validation | 10 | 4 | 5,278 | 298 | 217 / 60 / 21 |

There are 11,504 rows and 668 meaningful choices. Forced decisions have zero
policy weight. Both splits cover every current scope, but have one independent
seed each: suitable for a training smoke test, not generalization estimates.
Random behavior is not an expert target.

`cedhai.dataset_report` checks feature dimensions/finite values, padding,
boolean masks, selected actions, labels, actor transition chains, seed-based
splits, terminal transitions, and manifest counts. Corruption tests cover split,
masked selection, transition, padding, terminal, and count failures.

Verification: 30 fast tests pass; four real-engine tests are opt-in and skipped
by default. The resumed batch verifies the latest numeric-feature extension in
eight actual games. The earlier combat suite separately passed all four engine
integration tests. No simulation remains running.

## Colab And Model Setup

`notebooks/colab_training.ipynb` uploads a checksummed Python/data bundle, audits
it, installs the optional training dependency, mounts Drive with authorization,
and runs the trainer with per-epoch checkpoints. The user has returned a Colab
CPU checkpoint; CUDA and Drive persistence are not independently verified.
The bundle excludes Git credentials and
Java runtimes. User-facing setup is in `docs/colab.md`.

The local five-epoch CPU run is `runs/model-colab-smoke`. It uses 162 meaningful
scripted training choices and 144 validation choices. Final validation imitation
accuracy is about 43%; that is not win rate. Checkpoint reload, legal-action masks,
external selection, and deterministic resume-versus-uninterrupted CPU weights
pass tests. Default suite: 33 passed, four opt-in integration tests skipped.

A local seed-11 checkpoint pod reached its deliberate 16-turn cap successfully:
538 decisions, 16 lands, two casts/resolutions, no illegal-action errors. It had
not reached combat and is not a win/loss evaluation. Results and model provenance
are under `runs/model-colab-game-smoke`; truncated runs are not training labels.

The longer seed-11 pod in `runs/model-colab-game-complete` finished naturally on
individual player turn 44: 1,593 decisions, 44 lands, 13 casts/resolutions,
21 attacks, and six blocks. Model seat 0 played ten lands, cast three creatures,
and declared six attacks; scripted seat 3 won. This verifies the checkpoint
through actual gameplay, not improvement. The short/long runs share a seed and
are not independent evaluation samples. Local testing used PyTorch 2.14.1+cpu;
NumPy is absent and PyTorch emitted a nonfatal interoperability warning.

The user's Colab `latest.pt` loads locally: epoch 5, PyTorch 2.11.0+cpu,
12,354 model parameters, matching dataset and source hashes. Its checkpoint
SHA-256 is `9ca52114aa913a470647456cea97a9dbabd7d1a4a3e582f75c3eaf52a21c9aef`.
The fresh-seed pod `runs/colab-import-seed12` completed naturally with 1,596
decisions, 49 lands, 16 casts/resolutions, 16 attacks, and eight blocks. Model
seat 0 lost to scripted seat 3. No engine/bridge errors occurred. This verifies
Colab checkpoint portability, not improvement. Root checkpoint downloads are
now ignored by Git; the user's file is preserved locally.

## Next Milestone

The latest feature adds frozen-checkpoint seating-balanced evaluation, per-seat
accounting, fresh-seed declarations, guarded resume, preserved partial attempts,
and action-choice diagnostics. External baseline adapters match bridge controls.
The first local attempt failed before gameplay due to the `model` label being
passed into a baseline-only field; fixed and covered by a mocked CLI regression.
The corrected local batch completed seed 13 rotation 0 (model won), then was
stopped at the user's request to move compute to Colab. Its remaining games are
not completed outcomes; one win is not an evaluation result. Partial artifacts
are retained in `runs/colab-model-evaluation-v2`, and seed 13 is now development.

`notebooks/colab_simulation.ipynb` runs engine installation, short preflight,
20-game checkpoint evaluation, diagnostics, and optional data generation/training
on hosted Colab CPUs. `runs/cedhai-cloud.zip` is the prepared upload bundle.
The portable Java paths/classpath, archive checks, notebook syntax/extraction,
and mocked evaluation resume tests pass. No Linux simulation has run here, and
no local simulation remains running. Full suite before cloud changes: 40 passed,
four opt-in engine tests skipped. Subsequent focused cloud/data tests: 13 passed;
mocked checkpoint evaluation/resume tests also pass.

1. Run the new cloud notebook preflight in the user's Colab account. Keep its
   logs if Linux/engine startup fails. Verify persistent Drive results.
2. Expand held-out seeds and seating-balanced learned-agent evaluation. Scripts
   supply behavior-cloning controls, not optimal actions or RL objectives.
3. Run engine games sequentially because XMage uses a shared H2 database.
   Imitation accuracy does not establish improvement; collect real outcomes.
4. Expand independent seeds and mechanics curricula before cEDH/self-play.
   Update engine/card support and decision coverage before using cEDH lists.

```powershell
.\.venv\Scripts\python.exe -m cedhai.dataset_report --dataset runs/curriculum-dataset-verified
.\.venv\Scripts\python.exe -m unittest discover -v
```
