# Workspace Recovery

Recovered on 2026-12-03.

- Canonical checkout: `C:\Users\cagns\OneDrive\Documents\ChatGPT\cedh-ai`.
- Repository: [caagendaz/cedhai](https://github.com/caagendaz/cedhai), branch `main`.
- Verified initial commit: `33b84b94ee9fb2e949c341e31bea65a749b6d6d2`.
- GitHub and the original checkout matched. No newer tracked local edits were
  missing remotely. Only branch `main` was found on GitHub.
- GitHub reports public visibility; this was not changed. Keep credentials,
  weights, trajectories, and generated result ZIPs out of commits.

The new folder originally had an empty Git repository and no remote. It was
connected to the existing origin, fetched, and switched to tracking `origin/main`.
No source was recreated from conversation memory and nothing was overwritten.

The original `C:\Users\cagns\Downloads\cedhai` was not moved or deleted. It still
contains large engines, datasets, and its old environment, but future edits belong
in the canonical checkout. Its unrelated untracked `debug.log` was left alone.

The checkpoint, first evaluation archive, original three Colab upload bundles,
and imported review JSON/Markdown were copied as ignored local artifacts. The
checkpoint/archive hashes match the documented October result. Large engines and
the original environment were deliberately not copied.

A fresh lightweight `.venv` was created and the package installed without training
dependencies. Verification: 60 tests, 54 passed and six skipped (two optional
PyTorch and four opt-in XMage tests). No real games, training, or cloud allocation
ran. The mocked checkpoint-CLI test now mocks Java/PyTorch instead of requiring
their installation; real model/engine tests remain separate.

## Resume Precautions

Keep the exact original `runs/cedhai-next.zip` for an existing `expanded-v1` run.
It is a frozen input, not a live copy of GitHub. Rebuilding from updated source
or different line endings can change source hashes. Code/config changes require
a new run name or deliberate migration. Google Drive was not modified here.

No returned comparison confirms completion of the expanded experiment. The last
measured result remains 3/20 wins. Workspace repair is not a new training result.

```powershell
.\.venv\Scripts\python.exe -m unittest discover -v
git status --short
git remote -v
```

See [compute options](compute.md) for researched free/limited providers and the
distinction between CPU simulation and GPU training.
