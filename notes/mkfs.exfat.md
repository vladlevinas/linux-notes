# mkfs.exfat

> Source: TLDR (MIT) — from 'vendor/tldr/'

# mkfs.exfat

> Create an exfat filesystem inside a partition.
> More information: <https://manned.org/mkfs.exfat>.

- Create an exfat filesystem inside partition Y on device X:

`sudo mkfs.exfat {{/dev/sdXY}}`

- Create filesystem with a volume-name:

`sudo mkfs.exfat {{[-L|--volume-label]}} {{volume_name}} {{/dev/sdXY}}`

- Create filesystem with a volume-id:

`sudo mkfs.exfat {{[-U|--volume-guid]}} {{volume_id}} {{/dev/sdXY}}`

---
_Imported: 2027-01-01 15:40:15 UTC_
