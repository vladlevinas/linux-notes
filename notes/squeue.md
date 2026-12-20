# squeue

> Source: TLDR (MIT) — from 'vendor/tldr/'

# squeue

> View the jobs queued in the SLURM scheduler.
> More information: <https://manned.org/squeue>.

- View the queue:

`squeue`

- View jobs queued by a specific user:

`squeue {{[-u|--user]}} {{username}}`

- View the queue and refresh every 5 seconds:

`squeue {{[-i|--iterate]}} {{5}}`

- View the queue with expected start times:

`squeue --start`

---
_Imported: 2026-12-20 13:06:26 UTC_
