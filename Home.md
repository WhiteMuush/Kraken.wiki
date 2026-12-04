# Kraken Wiki

**Kraken** chains reconnaissance, port scanning, web enumeration, light vulnerability checks and reporting. Use the menu, or run one command per module. Every value is validated, every run lands in a named session folder, and a failed tool is reported as a failure.

> **Authorized use only.** Run it only against systems you are explicitly permitted to test. See [Disclaimer & Legal](Disclaimer-&-Legal).

| If you want to | Read |
|---|---|
| Install it and run a first recon | [Installation](Installation), then [Usage](Usage) |
| Know what each module does and writes | [Modules](Modules) |
| Find your results | [Sessions & Output](Sessions-and-Output) |
| Tune it with environment variables | [Configuration](Configuration) |
| Understand the code | [Architecture](Architecture) |
| Add a module | [Extending Kraken](Extending-Kraken) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## At a glance

| Command | Menu | What it does |
|---|---|---|
| `recon --target` | 1 | ping, DNS records, subdomains, WHOIS, reverse DNS |
| `scan --target` | 2 | nmap: top 100 ports, then service detection |
| `web --url` | 3 | headers, common paths, technology hints, robots.txt |
| `vuln --target [--port]` | 4 | TLS certificate, HTTP methods, missing security headers |
| `report` | 5 | text and Markdown report of the session |
| `sessions` | | list the sessions |

- Bash 4.4+. The tools come from `box.conf`, installed by `install.sh` or by the RedZone box.
- No install at run time: a missing tool is reported, never installed behind your back.
- Version 2.0.0, MIT. See [Changelog](Changelog).
