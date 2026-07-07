# Contributing to Adaptive Decisions Lab Repositories

These guidelines apply across repositories in the `banerjeelaboxford`
organization unless a repository defines more specific instructions.

## Repository Scope

Create or request a new repository when the work has a clear project boundary:

- a manuscript, preprint, or reusable analysis pipeline
- an experiment-control, task, or stimulus package
- a shared lab tool
- a modelling project with reusable code
- documentation that needs version history and review

Avoid creating a new repository for temporary scratch work, raw data, local
outputs, or one-off scripts that belong inside an existing project.

## Naming

Use descriptive, lowercase repository names with hyphens or underscores. Choose
names that will still make sense outside the author list.

Good examples:

- `mice-behaviour-neural-pipeline`
- `decision-task-control`
- `context-dependent-choice-models`

Avoid names based only on initials, dates, or local machine conventions.

## Public and Private Repositories

Use a private repository when the work:

- is unpublished and contains sensitive project context
- depends on restricted, identifiable, or non-shareable data
- contains internal lab notes, grant material, or access information
- has not yet been checked for credentials, local paths, or data leakage

Use a public repository when the work:

- accompanies a publication, preprint, or public release
- is a reusable tool intended for external users
- has been reviewed for sensitive content
- includes a license, citation guidance, and reproducible setup instructions

Do not make a repository public until the project owner or PI has approved it.

## Branches and Pull Requests

Use short-lived feature branches for changes:

```text
feature/descriptive-name
fix/descriptive-name
docs/descriptive-name
```

Open a pull request before merging changes into `main` or another shared
branch. Pull requests should explain what changed, why it changed, and how it
was checked.

Shared or publication-facing code should be reviewed by at least one other lab
member before merging. Small documentation fixes may be merged by the repository
maintainer when appropriate.

## Commit Hygiene

Commits should be focused and understandable. Before pushing, check that you
have not included:

- raw data or large generated outputs
- credentials, API keys, tokens, passwords, or SSH keys
- absolute local paths that only work on one machine
- personal information or sensitive project metadata
- cache directories, virtual environments, or notebook checkpoints

If sensitive material is committed, do not open a public issue. Follow
`SECURITY.md`.

## Documentation Expectations

Every active repository should have a `README.md` with:

- the project purpose and current status
- setup instructions from a fresh clone
- expected Python, MATLAB, R, or other software versions
- example commands for common workflows
- expected input and output locations
- a note on data availability and access restrictions
- citation information for manuscript-linked repositories

Where local paths or private files are required, include example configuration
files such as:

```text
config/example.json
config/paths.example.json
```

Do not commit user-specific config files containing local paths or credentials.

## Reproducibility

For analysis code, prefer:

- scripted workflows over manual notebook-only steps
- clear configuration files over hard-coded local paths
- environment files such as `requirements.txt`, `environment.yml`, or
  `pyproject.toml`
- deterministic outputs where possible
- small test or example inputs when licensing and data rules allow them

For notebooks, restart the kernel and run all cells before committing when the
notebook is part of the documented workflow.

## Data and Outputs

Do not commit raw experimental data, restricted datasets, identifiable data, or
large derived outputs unless the repository explicitly documents that these
files are approved for public release.

Use `.gitignore` for common local-output folders such as:

```text
data/
output/
results/
figures/generated/
wandb/
```

When a repository needs data to run, document where approved users can obtain
the data and provide a small example or mock input where possible.

## Issues

Use issues for bugs, analysis questions, documentation gaps, and proposed
changes. Include enough context for another person to reproduce or understand
the issue.

Do not include sensitive data, credentials, participant information, animal
identifiers that should remain private, or unpublished project details in public
issues.

## Licenses and Citation

Public repositories should include a license. Repositories associated with a
manuscript should also include citation information, such as a `CITATION.cff`
file or a citation section in the README.

Check third-party package licenses before copying code, adapting analysis
scripts, or redistributing modified external tools.
