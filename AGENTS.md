# AGENTS.md

## Testing Requirements

All changes must pass `python test_environment.py` before committing.
Any Python code added to future `src/` modules must include corresponding
tests in `tests/` and pass with `pytest tests/ -v`.

If notebooks are updated, contributors must confirm the notebook runs
without dependency errors in the project virtual environment.

## Secrets Policy

Do not include API keys, credentials, tokens, or sensitive configuration
in prompts, commits, or repository files.

Never commit `.env`, `*.key`, `*.pem`, or raw hospital data files such as
CSV, Excel, or Parquet datasets.

Do not paste real hospital or personal data into any AI tool.

## Scope Boundaries

Agents may help edit documentation files such as `README.md`,
`CHANGELOG.md`, and `AGENTS.md`, and may assist with analysis code
inside `src/` or notebooks when those directories are used.

Do not modify `requirements.txt` without human review.
Do not modify `setup.sh` unless the script is tested locally.
Do not modify `.gitignore` unless you confirm that source files are not excluded.
Do not replace project-specific documentation with generic template text.

## Reproducibility Standard

All AI-assisted changes must be verified locally before commit or push.

A change is only considered complete when:

- the virtual environment installs correctly,
- `python test_environment.py` passes,
- setup steps in `README.md` match the actual repository state,
- and a new contributor can follow the repo instructions without asking extra questions.

AI-generated content must be reviewed and tested locally.
"The AI wrote it" is not proof that it works.
