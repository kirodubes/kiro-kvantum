# CLAUDE.md — kiro-kvantum

## Project overview

See [README.md](./README.md). Ships the default **Kvantum** theme configuration
for Kiro — the Qt/Kvantum engine config that selects the active theme.

## Current state

Created 2026-06-20. Standard Kiro bash scaffold (`up.sh`, `setup.sh`) plus the
three required markdown files. Payload present:
`etc/skel/.config/Kvantum/kvantum.kvconfig` with `theme=ArcDark`, shipped via
`/etc/skel`.

## Patterns & decisions

- Bash scripts follow the canonical Kiro template — see
  [up.sh](/home/erik/Insync/Kiro/Kiro-HQ/up.sh) / [setup.sh](/home/erik/Insync/Kiro/Kiro-HQ/setup.sh).
- `setup.sh` is path-aware: under `~/KIRO/` it sets the Kiro Dubes identity and the
  kirodubes remote automatically.
- Kvantum config is **per-user** data (`~/.config/Kvantum/`), so it ships via
  `/etc/skel/` (new accounts) rather than an all-users default.

## Next steps

- Add the build recipe under `~/KIRO-PKG-BUILD-APPS/` so it ships a `kiro-kvantum`
  package (copies `etc/` into the package).

Open work for the ecosystem lives in
[HQ/MASTER_TODO.md](/home/erik/Insync/Kiro/Kiro-HQ/MASTER_TODO.md) — no per-repo TODO.md.
