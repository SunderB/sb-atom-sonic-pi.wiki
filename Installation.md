# Standard Installation

## Pulsar
| ⚠️ Note |
| :--- |
| The current published version is very out of date. Please use manual installation until this is fixed. |

You can install published versions of the package via Pulsar's settings menu, under the Packages tab. See [Pulsar's documentation](https://pulsar-edit.dev/docs/launch-manual/sections/using-pulsar/#pulsar-packages) for more details on installing packages.

[sb-atom-sonic-pi Package Page]( https://web.pulsar-edit.dev/packages/sb-atom-sonic-pi)

## Atom
The Atom package repository [has been shutdown as of December 2022](https://github.blog/2022-06-08-sunsetting-atom/), so the package manager in the app will not work. Please follow the instructions for manual installation.

# Manual installation (latest stable version)
## Pulsar
To install the latest stable version of sb-atom-sonic-pi (i.e. the `main` branch) manually, you can run the following command in your terminal:
```bash
pulsar -p install SunderB/sb-atom-sonic-pi
```

## Atom
To install the latest stable version of sb-atom-sonic-pi (i.e. the `main` branch) manually, you can run the following command in your terminal:
```bash
apm install SunderB/sb-atom-sonic-pi
```

### Flatpak users (Linux)
If Atom is installed via flatpak, use the following command instead:
```bash
flatpak run --command=apm io.atom.Atom install SunderB/sb-atom-sonic-pi
```

# Manual installation (latest development version)
See [Development](https://github.com/SunderB/sb-atom-sonic-pi/wiki/Development) for instructions on running the development version of the package.