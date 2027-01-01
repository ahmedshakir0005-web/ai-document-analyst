
# AI Document Analyst — Software Version Record

**Last updated:** 1 January 2027

| Component | Version / Configuration |
|---|---|
| Host OS | Windows 11 |
| WSL | 3.0.5.0 |
| WSL Kernel | 6.18.58.1-1 |
| Linux Distribution | Ubuntu 26.04.1 LTS |
| Linux Kernel | 6.18.58.1-microsoft-standard-WSL2 |
| Code Editor | Visual Studio Code |
| VS Code Extension | WSL (Microsoft) |
| Git | 2.53.0 |
| curl | 8.18.0 |
| Python | 3.13.18 |
| uv | 0.14.0 |
| pytest | 9.2.0 |
| pytest-cov | 7.1.0 |
| Ruff | 0.17.8 |

## Python Configuration

- Python version pinned using `.python-version`.
- Project dependencies managed using `pyproject.toml`.
- Exact dependency resolution recorded in `uv.lock`.
- Virtual environment stored in `.venv/`.

## Notes

- Development takes place inside Ubuntu on WSL2.
- Project repositories are stored in the Linux home directory.
- Python 3.13 is the project's baseline version.
- Dependency versions may change as the project evolves.
