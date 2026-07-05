## Abstract

Companion utilities for reviewing, refining, and maintaining AdGuard-related lists and workflows.

## Branch Conventions

This repository follows a branch-based development workflow. All changes should be made on a dedicated branch and merged into main through a pull request.

Branch names use one of the following prefixes to indicate their purpose:

feature/ – New functionality or enhancements.
bug/ – Bug fixes and defect resolution.
chore/ – Maintenance tasks, refactoring, dependency updates, and other non-functional changes.
admin/ – Repository administration, project configuration, documentation, and governance-related changes.

Using consistent branch naming helps keep the repository organized, simplifies code review, and provides a clear history of the project's evolution.

## Development

This project uses Python, `uv`, Ruff, pytest, pre-commit, and GitHub pull requests.

To set up the local development environment:

```bash
uv python pin 3.14
uv sync
pre-commit install
pre-commit run --all-files
```

All changes should be made on a short-lived branch and merged into main through a pull request.

Before opening a pull request, run:

```bash
pre-commit run --all-files
pytest
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
