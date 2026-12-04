# FAQ

**Do I need the tools installed first?**
Yes: `sudo ./install.sh` on Debian, Ubuntu or Kali, or the RedZone box anywhere. Kraken never installs a tool while running.

**Why did the fallbacks to `host`, `nslookup` and `/dev/tcp` go away?**
They gave different results depending on the machine. `box.conf` now lists one tool per job, pinned, for the native install and the box alike.

**Does it run on macOS?**
Not supported since 2.0.0: `install.sh` is apt-only. Use a Linux machine or VM.

**Can I script it?**
Yes: `kraken <module> --option value --session <name>`. Exit codes are in [Usage](Usage).

**Does Kraken ask for my password?**
No, it never calls `sudo`. Without raw sockets nmap runs a connect scan.

**Where are my results?**
See [Sessions & Output](Sessions-and-Output).
