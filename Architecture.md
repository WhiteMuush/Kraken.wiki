# Architecture

```
kraken.sh            entry point: no argument opens the menu, else one module
install.sh           native install from box.conf
box.conf             Debian packages and the pinned subfinder
lib/base.sh          colors, log_* (mirrored to kraken.log), die, ask, need, valid_*, safe_nmap
lib/session.sh       KRAKEN_BASE_DIR, session_use, session_default, session_list
lib/cmd/common.sh    KR_MODULES registry, parse_opts, require, open_session, finish
lib/cmd/recon.sh     cmd_recon
lib/cmd/scan.sh      cmd_scan
lib/cmd/web.sh       cmd_web
lib/cmd/vuln.sh      cmd_vuln
lib/cmd/report.sh    cmd_report
lib/menu.sh          menu_loop, menu_session, menu_config
tests/               bats, one file per lib file
```

## Flow

1. `kraken.sh` sources the libraries, then opens the menu or runs `cmd_<module>`.
2. Menu: `menu_session` picks or creates the session once; each pick runs `cmd_<module>` in a subshell, so a failure or `Ctrl+C` returns to the menu.
3. `cmd_<module>`: `parse_opts` validates every option, `require` asks for what is missing, `need` checks the tools, `open_session` creates the folder, then the steps run.
4. A failed step is logged and counted; `finish` returns 1 if any failed.

## Rules

- No install at run time: tools come from `box.conf`.
- stdout carries data, logs go to stderr and to `kraken.log`.
- nmap goes through `safe_nmap`: one raw-socket probe decides between a normal and a connect scan.
- Exit codes: 0, 1 failure or invalid input, 2 bad usage, nmap's code for `scan`.
