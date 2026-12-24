# mkfs.xfs

> Source: TLDR (MIT) — from 'vendor/tldr/'

# mkfs.xfs

> Create an XFS filesystem inside a partition.
> More information: <https://manned.org/mkfs.xfs>.

- Create an XFS filesystem inside partition Y on device X:

`sudo mkfs.xfs {{/dev/sdXY}}`

- Create an XFS filesystem with a volume label:

`sudo mkfs.xfs -L {{volume_label}} {{/dev/sdXY}}`

---
_Imported: 2026-12-24 23:21:56 UTC_
