# groupadd

> Source: TLDR (MIT) — from 'vendor/tldr/'

# groupadd

> Add user groups to the system.
> See also: `groups`, `groupdel`, `groupmod`.
> More information: <https://manned.org/groupadd>.

- Create a new group:

`sudo groupadd {{group_name}}`

- Create a new system group:

`sudo groupadd {{[-r|--system]}} {{group_name}}`

- Create a new group with the specific groupid:

`sudo groupadd {{[-g|--gid]}} {{id}} {{group_name}}`

---
_Imported: 2026-12-30 14:56:01 UTC_
