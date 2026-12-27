# systemctl-hibernate

> Source: TLDR (MIT) — from 'vendor/tldr/'

# systemctl hibernate

> Hibernate the system by saving the current state to disk and powering off.
> More information: <https://www.freedesktop.org/software/systemd/man/systemctl.html#hibernate>.

- Hibernate the system immediately:

`systemctl hibernate`

- Force hibernation even if inhibitors are present:

`systemctl hibernate --force`

- Hibernate the system without sending a message to logged-in users:

`systemctl hibernate --no-wall`

---
_Imported: 2026-12-27 22:47:55 UTC_
