<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/images/banner-paper.png">
    <img src="docs/images/banner.png" alt="Packages" width="800">
  </picture>
</p>

<p align="center">The apt, rpm and pacman archive that keeps the Spillebulle desktop apps <b>up to date</b> through your system's own updates.</p>

| App | What it is |
|---|---|
| [Brokey](https://github.com/Spillebulle/Brokey) | One store for every way a machine gets software |
| [Heft](https://github.com/Spillebulle/Heft) | Disk space analyser that shows what is taking up your drives |
| [Muster](https://github.com/Spillebulle/Muster) | Network scanner for the network this machine is on |
| [Umber](https://github.com/Spillebulle/Umber) | A painting app built for latency |
| [Windup](https://github.com/Spillebulle/Windup) | Small tools behind a hotkey: clipboard history, plain-text paste, screenshots |

## Download

**Published at** [spillebulle.github.io/packages](https://spillebulle.github.io/packages/), always the newest release of each app.

| App | apt (`.deb`) | dnf (`.rpm`) | pacman |
|---|---|---|---|
| Brokey | `brokey` | `brokey` | `brokey-bin` |
| Heft | `heft` | `heft` | `heft-bin` |
| Muster | `muster` | `muster` | `muster-bin` |
| Umber | `umber` | `umber` | `umber-bin` |
| Windup | `windup` | `windup` | `windup-bin` |

The apt and rpm halves carry x86-64 and ARM64 (Windup x86-64 only); the pacman half is x86-64.

## Install

Debian, Ubuntu, Mint, Pop!\_OS:

```sh
sudo install -d /etc/apt/keyrings
curl -fsSL https://spillebulle.github.io/packages/spillebulle-archive.asc \
  | sudo gpg --dearmor -o /etc/apt/keyrings/spillebulle-archive.gpg
sudo tee /etc/apt/sources.list.d/spillebulle.sources >/dev/null <<'EOF'
Types: deb
URIs: https://spillebulle.github.io/packages/deb/
Suites: ./
Signed-By: /etc/apt/keyrings/spillebulle-archive.gpg
EOF
sudo apt update
```

Arch, CachyOS, EndeavourOS, Manjaro:

```sh
curl -fsSL https://spillebulle.github.io/packages/spillebulle-archive.asc -o /tmp/spillebulle-archive.asc
sudo pacman-key --add /tmp/spillebulle-archive.asc
sudo pacman-key --lsign-key 7A9EA69E033F3C3EF4F53EB4A72BC0FD5E061ADA
printf '%s\n' 'SigLevel = Required DatabaseRequired' \
  'Server = https://spillebulle.github.io/packages/arch/$arch' \
  | sudo tee /etc/pacman.d/spillebulle >/dev/null
printf '\n[spillebulle]\nInclude = /etc/pacman.d/spillebulle\n' | sudo tee -a /etc/pacman.conf >/dev/null
sudo pacman -Sy
```

Fedora, RHEL, openSUSE:

```sh
sudo rpm --import https://spillebulle.github.io/packages/spillebulle-archive.asc
sudo tee /etc/yum.repos.d/spillebulle.repo >/dev/null <<'EOF'
[spillebulle]
name=Spillebulle
baseurl=https://spillebulle.github.io/packages/rpm/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://spillebulle.github.io/packages/spillebulle-archive.asc
EOF
```

Then install an app by its name from the table (`sudo apt install umber`, `sudo dnf install umber`,
`sudo pacman -S umber-bin`), and the system's updates keep it current. You rarely need the commands above: every app's
`.deb`, `.rpm` and Arch package adds the archive itself on install, as [`ENROLMENT.md`](ENROLMENT.md) describes.

## How it works

Every publish rebuilds the whole site from the newest release of each repository in [`projects`](projects) and
replaces what GitHub Pages serves, so nothing is stored and old versions prune themselves. The details, and running it
by hand, are in [`docs/maintaining.md`](docs/maintaining.md).

## Signed and checked

The apt, rpm and pacman indexes are signed with one key, and each `.rpm` is signed too. Before deploying, the workflow
points Debian, Fedora and Arch containers at the built site, so a broken signature or index fails the job instead of
reaching a machine.

## Opting out

| System | Remove the source and keep it removed |
|---|---|
| Debian, Ubuntu | `sudo rm /etc/apt/sources.list.d/spillebulle.sources && sudo touch /etc/apt/sources.list.d/spillebulle.sources.disabled` |
| Arch | Delete the `[spillebulle]` section of `/etc/pacman.conf` and `/etc/pacman.d/spillebulle`, then `sudo touch /etc/pacman.d/spillebulle.disabled` |

## Adding a project

List its repository in [`projects`](projects), give it the dispatch token and the "Tell the archive" release step, and
have its packages enrol the machine as [`ENROLMENT.md`](ENROLMENT.md) says. The steps and the one-time setup of the
key, secrets and Pages are in [`docs/maintaining.md`](docs/maintaining.md).

## Credits

| What | By | Licence |
|---|---|---|
| [Archivo](https://github.com/Omnibus-Type/Archivo), the typeface in the banner | Omnibus-Type | SIL Open Font License 1.1 |
| [Lucide](https://lucide.dev), the `archive` icon in the mark | Lucide Contributors | ISC |

## Licence

No licence has been chosen for this repository yet, so there is no LICENSE file.
