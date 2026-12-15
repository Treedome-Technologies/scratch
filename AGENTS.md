# AGENTS.md

Guidance for anyone, human or AI, working in this repository. It's the only AI guidance file: never add vendor-specific ones (`CLAUDE.md`, `.claude/`, `GEMINI.md`, `.cursor/`, `.github/copilot-instructions.md`, and so on); CI rejects them.

## Start here
- [README.md](README.md): what it is and how users run it.
- [docs/requirements.md](docs/requirements.md): what it must do (`REQ-` IDs).
- [docs/architecture.md](docs/architecture.md): how it's built, trust boundaries, threat model.
- [docs/test-plan.md](docs/test-plan.md): how each requirement is tested.

Keep these current in the same change as the code. Write them in the present tense, short, with no history narration.

## Principles
- **Security first, then privacy.** Validate all input at trust boundaries, use least privilege, no secrets in the repo, and keep dependencies to a minimum. If a change would weaken security or privacy, stop and raise it.
- **Simplicity first.** The least code that meets the requirements: no speculative features, layers or configuration.
- **Requirements drive tests.** Each requirement has tests that cite its `REQ-` ID. Tests check behavior, not implementation details.

## Develop
```sh
python3 -m venv .venv && . .venv/bin/activate
curl -fsSLo .venv/shared-requirements-dev.txt https://raw.githubusercontent.com/nathanzm/.github/main/python/requirements-dev.txt
pip install --require-hashes --only-binary :all: -r .venv/shared-requirements-dev.txt
ruff format && ruff check && mypy
pytest --cov --cov-branch --cov-report=term-missing --cov-fail-under=100
```
- Dev tools: the shared, hashed set in `nathanzm/.github` (`python/requirements-dev.txt`), the same file the CI gate installs; it's bumped there. A tool only this repo needs goes in its own hashed `requirements-dev.txt` (extras only); one that other repos use too goes in the shared set.
- Layout: code in `src/<package>/`, tests in `tests/`. Mark tests that use real external dependencies with `@pytest.mark.integration`.
- **Coverage is 100% line and branch.** Exclude a line only with an inline reason (`# pragma: no cover - <why>`). Never lower the floor.
- Code style: idiomatic Python (PEP 8 via ruff); every function and class has a docstring; diagnostics go through `logging`, never `print`. Text files use LF line endings.

## CI (required to merge)
`.github/workflows/ci.yml` calls the shared workflows in `nathanzm/.github`: a gitleaks secret scan, the vendor-file ban, dependency review (on public PRs), and the Python checks above. Every pin (actions by commit SHA, the Python dev tools by hash) lives in `nathanzm/.github`, so this repo pins nothing and has no Dependabot config.

## Contributing
- Branch from `main` and open a PR. PRs are squash-merged, and the branch is deleted on merge.
- Commits are signed. Never force-push `main` or rewrite published history.
- Add a dependency only when the standard library can't reasonably do the job, and pin it. Check its license first: permissive licenses (MIT, BSD, Apache-2.0, ISC) are fine; anything copyleft (GPL, AGPL, LGPL) needs the maintainer's approval.
