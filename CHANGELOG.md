# Changelog

## 2026.06.20

### What Changed
- Initial repo created in the Kiro ecosystem: default **Kvantum** theme
  configuration for Kiro.
- Payload present: `etc/skel/.config/Kvantum/kvantum.kvconfig` selecting
  `theme=ArcDark`, shipped via `/etc/skel` so a new user gets the Kiro Kvantum
  default out of the box.
- Standard markdown scaffold added (`README.md`, `CHANGELOG.md`, `CLAUDE.md`) per
  the ecosystem MD-scaffold rule.
- Canonical bash scaffold in place (`up.sh`, `setup.sh`) plus `LICENSE`,
  `kiro.jpg`; `.gitignore` added.

### Technical Details
- Modelled on the sibling `kiro-plasma-konsole` repo. `setup.sh` auto-detects the
  `~/KIRO/` path and sets the Kiro Dubes identity and the kirodubes SSH remote.
- Kvantum config is **per-user** data (`~/.config/Kvantum/`), so it ships via
  `/etc/skel/` to seed new accounts rather than as an all-users default.

### Files Modified
- README.md (filled out from stub)
- CHANGELOG.md, CLAUDE.md, .gitignore (created)
- etc/skel/.config/Kvantum/kvantum.kvconfig (payload)
- up.sh, setup.sh, LICENSE, kiro.jpg (scaffold)
