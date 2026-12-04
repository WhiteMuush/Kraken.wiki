# Contributing

The full guide is [CONTRIBUTING.md](https://github.com/WhiteMuush/Kraken/blob/main/CONTRIBUTING.md). In short:

1. One issue, one branch, one pull request with `Closes #N`.
2. Run `bats tests/` and `shellcheck -x --severity=warning -e SC1091 kraken.sh install.sh lib/*.sh lib/cmd/*.sh`.
3. New tools go in `box.conf` and are checked with `need`.
4. Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`).
5. English only in code, comments and messages.

Adding a module: [Extending Kraken](Extending-Kraken). Security issues go private through [SECURITY.md](https://github.com/WhiteMuush/Kraken/blob/main/SECURITY.md).
