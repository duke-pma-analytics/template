# Contributing

## Getting Started

1. Clone the repository
2. Create your environment (see README for setup instructions)
3. Create a new branch for your work: `git checkout -b your-name/short-description`

## Workflow

1. **Branch** — work on a feature branch, not `main`
2. **Commit** — write clear commit messages describing *what* and *why*
3. **Push** — push your branch to GitHub
4. **Pull Request** — open a PR against `main` with a brief description of your changes

## Code Organization

- **`src/`** — put reusable code here (functions, classes, pipelines)
- **`scripts/`** — shell scripts, SLURM submission scripts
- **`notebooks/`** — exploratory analysis; number them (`01_`, `02_`, ...) so the order is clear
- **`configs/`** — configuration files (YAML, TOML, JSON)
- **`docs/`** — notes, figures, write-ups
- **`tests/`** — tests for your code

## Tips

- Keep notebooks for exploration. Move finalized code into `src/`.
- Don't commit data files — they belong on the cluster, not in git.
- If you're unsure about something, open an issue or ask on Slack.
