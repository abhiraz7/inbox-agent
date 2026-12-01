# Development Workflow and Local Quality Pipeline

## Decision

Use Python for the application and Git as the only version-control, workflow and release mechanism in v1.

There is no hosted CI service in the initial setup. The quality pipeline runs locally on the operator's PC and is connected to Git through versioned hooks. This keeps the workflow free of hosted runners, secrets management and additional services.

Important distinction: Git is not a CI server. Local Git hooks provide developer-side checks, but they can be bypassed and do not prove that every remote contribution passed tests. If the project later needs enforced remote checks, add a small GitHub Actions workflow as a separate, justified decision.

## Language and project tooling

| Concern | Choice | Reason |
|---|---|---|
| Application language | Python 3.11+ | Standard-library support for IMAP, SMTP, MIME, SQLite and CLI |
| Project configuration | `pyproject.toml` | Standard location for project metadata and tool configuration |
| Environment | Built-in `venv` + `pip` initially | No additional environment manager required |
| Tests | `pytest` | Simple discovery, fixtures and readable failure output |
| Lint + format | `ruff` | One fast tool for both jobs |
| Type checking | Defer | Add only if the codebase demonstrates a clear need |
| Runtime model | Ollama local service | Local inference, separate from application orchestration |

Prefer Python's standard library for production functionality. Third-party packages must solve a concrete problem and be listed with a reason. Avoid overlapping tools.

The project should have one dependency source of truth. Use `pyproject.toml` for project metadata and development-tool configuration; choose and document a lockfile approach when implementation begins. Do not maintain multiple manually duplicated dependency lists.

## Branching model

Use a lightweight solo-maintainer workflow:

- `main` is the stable, releasable branch.
- Work on a short-lived branch for a feature, fix or documentation change when it is more than a trivial edit.
- Merge completed work back into `main` only after local checks pass.
- Avoid long-lived `develop`, release and environment branches.
- Keep commits small and explainable.

Suggested branch names:
- `docs/architecture-decisions`
- `feat/imap-ingestion`
- `fix/uidvalidity-reset`
- `test/model-evaluation-cases`

## Commit convention

Use a small Conventional Commits subset to make history readable:

- `feat:` user-visible capability
- `fix:` defect correction
- `test:` tests or evaluation cases
- `docs:` documentation
- `refactor:` internal restructuring without behavior change
- `chore:` maintenance and tooling
- `security:` security control or vulnerability fix

Examples:
- `docs: define local release workflow`
- `feat: persist IMAP message metadata`
- `fix: handle UIDVALIDITY changes`
- `test: cover duplicate Message-ID cases`

Do not require a commit-message linter in v1.

## Local quality pipeline

The pipeline is deliberately small and runs without network access after development dependencies are installed.

### Before commit — fast checks

1. Ruff lint.
2. Ruff formatting check.
3. Fast unit tests.

The versioned `.githooks/pre-commit` hook will run these checks and block a normal commit on failure.

### Before push — full deterministic checks

1. All unit tests.
2. Integration tests using fake IMAP/SMTP adapters and temporary SQLite databases.
3. State-transition and safety-invariant tests.
4. Static checks and formatting check.

The versioned `.githooks/pre-push` hook will run this suite. Tests must not require real mailbox credentials, send real email, access the internet or start Ollama unless explicitly marked as an optional local-model test.

### Separate optional model evaluation

Run local-model tests manually when Ollama and the selected model are installed. These tests should:
- use a fixed, redacted or synthetic evaluation set;
- measure classification metrics and invalid-output rate;
- measure latency and memory;
- never send mail or modify a real mailbox;
- record model name and quantization with the results.

A model test failure blocks model promotion, but does not prevent deterministic-only application tests from running.

### Manual release acceptance

Before tagging a release:
- run the complete local test suite;
- run the optional model evaluation for the candidate model;
- verify dry-run behavior against a test mailbox;
- verify approval is required for every SMTP send;
- verify uncertain SMTP delivery is not automatically retried;
- inspect `git status` and the exact commit being tagged.

## Git hook installation

Store hooks in the repository under `.githooks/` and configure the local clone with:

```sh
git config core.hooksPath .githooks
```

The hook files are versioned with the project. Each developer/clone must enable them once. Preserve executable file permissions.

Git hooks are a convenience quality gate, not a security boundary: a user can bypass a local pre-commit or pre-push hook. Release discipline and review remain necessary.

## No hosted CI/CD in v1

Explicitly excluded initially:
- GitHub Actions or other hosted CI runners;
- deployment pipelines;
- Docker build pipelines;
- automatic publishing to package registries;
- automated release bots.

The product is a local CLI installed on one PC. There is no application server to deploy. A Git tag is sufficient to identify a source release.

## References

- Python packaging and `pyproject.toml`: https://packaging.python.org/en/latest/guides/writing-pyproject-toml/
- Python virtual environments and pytest setup: https://pytest.org/en/stable/getting-started.html
- Git hooks and `core.hooksPath`: https://git-scm.com/docs/githooks
- Ruff: https://docs.astral.sh/ruff/
