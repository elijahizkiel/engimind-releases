# EngiMind

EngiMind is a local-first command-line assistant for engineering projects, requirements, verification and optional model-assisted reviews. This repository hosts user documentation and downloadable builds.

## Download

Open [Releases](https://github.com/elijahizkiel/engimind-releases/releases) and select the executable that matches your operating system and processor. Download SHA256SUMS from the same release. Each build includes the Python runtime. Native engineering applications are installed separately.

Linux users can also [install a package with APT, DNF or Pacman](docs/LINUX.md).

| Platform | File prefix | Verify the downloaded file |
|---|---|---|
| Windows | engimind-windows | `Get-FileHash .\engimind-windows-x86_64.exe -Algorithm SHA256` |
| macOS | engimind-macos | `shasum -a 256 engimind-macos-*` |
| Linux | engimind-linux | `sha256sum engimind-linux-*` |

Compare the hash with SHA256SUMS. Use only matching builds that you trust. The executables are unsigned. Some operating systems may restrict their use.

## Run

On Windows rename the executable to `engimind.exe`, open PowerShell in its folder and run `.\engimind.exe doctor`.

On macOS or Linux rename the download to `engimind`, open Terminal in its folder and run the following commands.

```bash
chmod +x ./engimind
./engimind doctor
```

Add the executable directory to your user PATH for access from other folders. Continue with [Getting started](USAGE.md).

## Compatibility

The CLI includes project management, SQLite storage, diagnostics and model adapters. Optional engineering workflows require compatible tools. Native CAD publication requires a POSIX environment, FreeCAD workers require a compatible Python 3.12 runtime, and desktop automation is outside the standalone distribution. Review all engineering results before relying on them.

## Documentation

- [Architecture](docs/ARCHITECTURE.md) explains components, data storage and external services.
- [Design](docs/DESIGN.md) follows a voltage-divider requirement from approval to verification.
- [Linux packages](docs/LINUX.md) covers APT, DNF and Pacman installation and removal.

## License and feedback

EngiMind is proprietary software by Elias Hizkiel Alota. Personal and internal business use are free. Redistribution and resale are prohibited under the [license](LICENSE).

[Request a feature or report a bug](https://github.com/elijahizkiel/engimind-releases/issues/new/choose) using the [reporting guide](docs/REPORTING.md). This repository accepts issues only. For suspected vulnerabilities, follow the [security policy](SECURITY.md) and keep details private.
