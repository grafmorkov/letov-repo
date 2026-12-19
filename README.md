# Letov OS Package Repository

Official binary package repository for Letov OS, an Manjaro-based Linux distribution.

## Usage

Add the repository to `/etc/pacman.conf` or `user-repos.conf` (if you work with iso-profiles):

```ini
[letov]
SigLevel = Optional TrustAll
Server = https://raw.githubusercontent.com/grafmorkov/letov-repo/master/$arch
```

Update the package database and install packages:

```sh
sudo pacman -Sy
sudo pacman -S letov-release
```

## Packages

This repository contains prebuilt Arch Linux packages maintained for Letov OS, including distribution-specific packages and custom replacements for upstream packages.

## Building Packages

Package sources and build instructions are maintained in their respective project repositories.

For the `letov-release` package, see the [letov-release repository](https://github.com/grafmorkov/letov-release).

## Notes

- Packages are intended for Letov OS and compatible Arch-based systems.
- Repository availability depends on the configured server.
- Package signatures and repository trust should be configured appropriately before using this repository on production systems.
