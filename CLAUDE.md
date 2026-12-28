# Secure Password Generator

Command-line password generator built as a lab on AI-assisted development.

## Stack
Python 3.11+, standard library only at runtime (`secrets`, `string`, `argparse`).

## Commands
```bash
pip install -r requirements.txt ruff
pytest
ruff check . && ruff format --check .
python main.py --length 20
```

## Where things are
- `main.py`: CLI. `src/password_generator.py`: the generator.
- `docs/prompt_log.md`: record of the AI-assisted process. Do not rewrite past entries.

## Constraints
- Use `secrets`, never `random`.
- Keep at least one character from each enabled set.
- Never log or save a generated password.

## Working rules
- Everything in the repository is in English: code, comments, docs, commits and PRs. Talk to the owner in informal Brazilian Portuguese.
- Do only what was asked. Suggest extras instead of adding them.
- Run the checks above before saying something is done, and report what you did not test.
- Work on a short branch and ask for approval before committing or pushing.
- Never commit secrets or personal data.
- At the end of a session, update `docs/STATUS.md`: what changed, what failed and the next step. Keep it short and remove what is no longer true.

@docs/STATUS.md
