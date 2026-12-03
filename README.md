# cEDH MARL Prototype

## Current Workspace

Recovered on 2026-12-03 into
`C:\Users\cagns\OneDrive\Documents\ChatGPT\cedh-ai`, tracking the existing
[caagendaz/cedhai](https://github.com/caagendaz/cedhai) repository on `main`.
GitHub and the original Downloads checkout matched `33b84b9`; no newer tracked
local work was missing remotely. The original folder remains intact. See
[workspace recovery](docs/workspace.md) for copied artifacts and resume precautions.
The repository is currently public; credentials, checkpoints, and run artifacts
stay out of Git.

### Compute

The known scaling cost is CPU-based simulation, not a large GPU model: the first
20-game batch took 48.3 minutes including setup/I/O. GPUs do not accelerate XMage.
See [compute options](docs/compute.md) for Kaggle, Lightning AI, Oracle Always Free,
Colab, and conditional credits/grants, checked on 2026-12-03. No new cloud
resources were created. Lightweight verification: 54 passed, six optional tests skipped.

## Cloud-First Workflow

### Next Experiment

Open [colab_next_experiment.ipynb](notebooks/colab_next_experiment.ipynb) with a
Colab CPU kernel and upload the new `runs/cedhai-next.zip` using Explorer. It
recovers the reviewed checkpoint from Drive, collects 24 games on seeds 21-26,
audits the dataset, and trains a fresh candidate for 20 epochs. Then both the
reference and candidate play 20 matched fresh-seed games each. Outputs/resume
state stay under `MyDrive/cedhai/cloud/expanded-v1`.

Run stages individually, not Run All. The current train stage audits and then
immediately trains; it does not pause for human review. Split audit/export from
training before relying on that approval gate. This is
64 games total and may span sessions. Resume rejects changed code/configuration,
preserves partial attempts, and uses completed model/optimizer checkpoints.
No expanded comparison has been returned; live Colab progress is unverified here.
Orchestration/comparison tests pass. More data
and more epochs both change, so improvements cannot be attributed to data alone.
See [the expansion guide](docs/colab.md#next-experiment).

**VS Code:** Open [colab_vscode.ipynb](notebooks/colab_vscode.ipynb), select a
**Colab** kernel, and sign in. Right-click `runs/cedhai-cloud.zip` and `latest.pt`
in Explorer > **Upload to Colab**, then run the notebook cells. Use the Colab
Contents sidebar to download results. No routine Colab website navigation is
needed; Google sign-in/Drive authorization may still open a browser tab.
The notebook refuses local Windows execution. See [the VS Code guide](docs/colab.md#vs-code-workflow).

Simulation, evaluation, data generation, and training now target Colab; this PC
is for editing and lightweight checks. The local long batch was stopped at the
user's request. The first returned Colab batch passed summary consistency checks;
the expanded experiment has no returned comparison. Raw cloud trajectories
have not been independently inspected here.

Upload [colab_simulation.ipynb](notebooks/colab_simulation.ipynb) in Colab, then
upload the prepared `runs/cedhai-cloud.zip` and your `latest.pt` when prompted.
Use a **CPU runtime** for Java simulations. The notebook checks the bundle,
installs Java 21 and a checksum-pinned XMage distribution, mounts Drive with your
authorization, and runs a short preflight before the 20-game evaluation.

Completed games and logs remain in Drive. Reconnect with the same files and
`RUN_NAME` to resume; interrupted attempts are preserved and retried. Optional
cells collect new training games and train a larger smoke dataset entirely in
Colab. See [the cloud guide](docs/colab.md). No private GitHub token is required.

This repository starts with a deliberately small prototype for a future
multi-agent reinforcement-learning system for competitive Commander.

The prototype reuses real Magic rules engines. Its Python-controlled XMage
curriculum currently supports four-player Commander with simple legal decks:

- load Commander decklists from common plain-text exports;
- expose observations and legal actions through a stable engine protocol;
- let an external agent choose actions;
- record complete trajectories as JSONL;
- choose supported creature casts, attackers, defending players, and blockers;
- evaluate seeded games with balanced seating and export masked training data.

Full cEDH gameplay and self-play RL are not implemented yet. A small curriculum
policy/value trainer and checkpoint agent are available. Native helpers
handle mulligans, mana payment, combat damage, and commander-return choices.

## Quick Start

```powershell
.\.venv\Scripts\python.exe -m unittest discover -v
.\.venv\Scripts\python.exe -m cedhai.forge_cli --seed 7 --out runs/forge-new
```

Forge and Java are installed locally under `tools/`. The Forge command runs a
real four-player Commander game using bundled C17 preconstructed decks. Use a
new output directory for each run. See `docs/forge_setup.md` for custom decks
and installation details.

For a short land/pass bridge run:

```powershell
.\.venv\Scripts\python.exe -m cedhai.run_bridge --policy random --seed 7 --out runs/bridge-new
```

It runs four validated Commander decks with Python choosing land plays or pass,
and records each decision and confirmed application. See
[`docs/decision_bridge.md`](docs/decision_bridge.md) for reproducible installation,
source findings, tests, and the remaining work toward full gameplay control.

The original `cedhai.run_smoke` module is a synthetic interface test, not a
Magic simulation. The tiny decklists in `examples/decks` are parser fixtures,
not complete legal Commander decks.

Open `docs/research.md` for the engine comparison and phased implementation
plan.

See [the architecture diagram](docs/architecture.md) for the decision loop and
the work leading to the first training run.

## Evaluation And Data Readiness

### Review Colab Results

After evaluation, run the notebook's summary/diagnostics and ZIP cells. The ZIP
cell now exposes `evaluation-summary.zip` directly under remote `/content`, with
its path, existence, and size printed; a persistent copy remains in Drive.
Right-click that file in Colab Contents > Download, then place it in this project.
No evaluation rerun is needed just to export results.

```powershell
.\.venv\Scripts\python.exe -m cedhai.review_results --archive evaluation-summary.zip --out runs/review-new
```

The lightweight importer writes `review.md` and `review.json`, preserving the two
original JSON documents. It recomputes outcomes, checks seating and development
seed separation, reconciles diagnostic counts, and flags incomplete batches.
Cloud paths are never reopened locally, ZIP contents are not executed/extracted,
and reported metadata is not proof of raw trajectory integrity.

The [first imported Colab review](docs/evaluation/2026-10-14-colab.md) reports 20
terminal games with no errors/truncations. The model won 3/20 (15%), with an
exploratory seed-block bootstrap range of 5%-25%. The checkpoint hash matches the
local file. This does not establish strategic improvement or cEDH competence.
Next: expand independent training data in Colab and reserve new evaluation seeds.

Checkpoint evaluation supports `--checkpoint`, a `model` policy profile,
`--development-seeds`, and `--resume`. Reports include per-seat outcomes and
meaningful choice counts. A frozen checkpoint snapshot prevents mid-batch weight
changes. Diagnostic reports describe declined available actions without claiming
that passing or skipping was strategically wrong.

The latest eight-game real-engine batch completed without errors or truncations.
All eight trajectories passed export/audit: 11,504 rows and 668 meaningful
choices, with priority, attack, and block coverage in both seed-disjoint splits.
The dataset supports a training smoke test. A five-epoch CPU smoke run completed;
this does not establish playing strength or generalization.

```powershell
.\.venv\Scripts\python.exe -m cedhai.evaluate --seeds 7 10 --out runs/evaluation-new
.\.venv\Scripts\python.exe -m cedhai.learning_data --runs runs/evaluation-new/seed7-rotation0 runs/evaluation-new/seed10-rotation0 --out runs/dataset-new
.\.venv\Scripts\python.exe -m cedhai.dataset_report --dataset runs/dataset-new
```

Export all eight run folders for the complete seating-balanced dataset. Each
seed stays wholly in training or validation. The report checks feature sizes,
legal-action masks, labels, actor transitions, and manifest counts. It reports
meaningful choices by scope/policy and warns about small seed samples or absent
combat coverage. Readiness permits only a training smoke test, not a competitive
performance claim. Random/scripted choices are not optimal-action labels.

See [the curriculum](docs/curriculum.md) and [the handoff note](docs/handoff.md)
for verified results and the next training milestone. Generated trajectories
and datasets stay in ignored `runs/`; source, tests, and documentation go to GitHub.

## Train With Colab

Open [the notebook](notebooks/colab_training.ipynb) using Colab's File > Upload
notebook. Run its cells in order and upload the prepared local
`runs/cedhai-colab.zip` when prompted. Authorize the Drive mount to keep per-epoch
checkpoints in `MyDrive/cedhai/checkpoints`. No private GitHub token is needed.
See [the Colab guide](docs/colab.md) for setup, resume, and local evaluation.

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[training]"
.\.venv\Scripts\python.exe -m cedhai.train --dataset runs/curriculum-dataset-verified --out runs/model-new --epochs 5 --device cpu
.\.venv\Scripts\python.exe -m cedhai.play_model --checkpoint runs/model-new/latest.pt --out runs/model-game-new
```

This is scripted behavior cloning and outcome prediction, not reinforcement
learning. Forced/random choices are excluded by default. The notebook supports
CPU or available CUDA and saves resumable optimizer/model state. Local CPU
training, checkpoint resume, and legal-action selection are tested.
The user-produced Colab CPU checkpoint has also loaded locally with matching
dataset/source hashes. CUDA execution and Drive persistence have not been
independently verified here. Model checkpoints (`*.pt`) remain local, outside Git.
The Colab checkpoint completed a fresh seed-12 pod without bridge errors and
lost to a scripted opponent; the end-to-end pipeline works, not necessarily the strategy.

The local checkpoint also completed a real seed-11 XMage game, casting three
creatures and declaring six attacks. It lost to a scripted opponent; this is a
verified gameplay connection, not evidence of competitive strength.
