# Linux package installation

Download one **x86-64** package and **SHA256SUMS** from the [same EngiMind release](https://github.com/elijahizkiel/engimind-releases/releases). Open a terminal in a directory containing just those two files. Check that `uname -m` prints `x86_64`.

```bash
sha256sum --check --ignore-missing SHA256SUMS
```

Continue only if the downloaded package is listed as OK. These local packages are unsigned. Verify the download source as well as the checksum. The package installs the standalone executable at `/usr/bin/engimind` and requires no separate Python environment.

| Distribution | Install or upgrade a local package | Remove |
|---|---|---|
| Ubuntu and Debian | `sudo apt install ./engimind_*.deb` | `sudo apt remove engimind` |
| Fedora | `sudo dnf install ./engimind-*.rpm` | `sudo dnf remove engimind` |
| Arch Linux | `sudo pacman -U ./engimind-*.pkg.tar.zst` | `sudo pacman -R engimind` |

The first packages were tested with Ubuntu 24.04, Debian 13, Fedora and Arch Linux. Older systems can lack compatible system libraries. Use only one installation method per machine or check which executable your shell selects.

```bash
command -v engimind
/usr/bin/engimind doctor
/usr/bin/engimind provider list
```

Package management tracks installation and removal locally. These downloads do not configure a software repository or an automatic update channel. For an upgrade, download a newer package and checksum list into a fresh directory and repeat the steps above. Removing the package leaves user project data in place.

Native engineering tools such as KiCad, FreeCAD and ngspice are separate installations.
