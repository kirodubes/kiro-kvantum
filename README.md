<p align="center">
  <img src="kiro.jpg" alt="Kiro" width="220" />
</p>

# kiro-kvantum

Default **Kvantum** theme configuration for Kiro — the Qt/Kvantum theme engine
default applied out of the box, so Qt applications pick up a consistent dark look
(`ArcDark`) on a fresh Kiro install. Sibling to the other Kiro `etc/skel`
configuration repos such as
[kiro-plasma-konsole](https://github.com/kirodubes/kiro-plasma-konsole).

## What's in this repo

- `etc/skel/.config/Kvantum/kvantum.kvconfig` — the Kvantum engine config that
  selects the active theme (`theme=ArcDark`), seeded into a new user's home via
  `/etc/skel/`.
- `setup.sh`, `up.sh` — standard Kiro bash scaffold (git identity + sync).

## Installation

### From `nemesis_repo` (recommended)

```ini
[nemesis_repo]
SigLevel = Never
Server = https://erikdubois.github.io/$repo/$arch
```

```bash
sudo pacman -Syu
sudo pacman -S kiro-kvantum
```

### Manual

```bash
git clone https://github.com/kirodubes/kiro-kvantum.git
cd kiro-kvantum
sudo cp -rT etc/skel /etc/skel
```

Existing users can copy the config straight into their own home:

```bash
cp -rT /etc/skel ~/
```

The theme then applies to Qt apps using the Kvantum engine. You can change it
later with the **Kvantum Manager** GUI or by editing
`~/.config/Kvantum/kvantum.kvconfig`.

## Websites

Information : https://kiroproject.be

## Social Media

Youtube : https://www.youtube.com/erikdubois

<!-- KIRO-FUNDING-FOOTER:START — managed by Kiro-HQ/cascade-readme-footer.sh -->
## Help fund Kiro

Everything I build here stays free and open — always. If Kiro or any of these
tools have ever saved you time or taught you something, a small monthly
contribution helps keep the work going. Donations target break-even, nothing
more — the core always stays free for everyone.

- GitHub Sponsors: https://github.com/sponsors/erikdubois
- Patreon: https://www.patreon.com/c/kiroproject
- YouTube memberships: https://www.youtube.com/@ErikDubois/join
- Ko-fi: https://ko-fi.com/erikdubois
- PayPal: https://www.paypal.me/erikdubois
<!-- KIRO-FUNDING-FOOTER:END -->

## License

See [LICENSE](./LICENSE).
