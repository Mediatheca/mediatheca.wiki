# Installation and updates on Debian

> Status: official repository planned, not yet available.

## Official APT repository

Mediatheca plans to provide a signed APT repository
configured during initial installation.

AMD64 and ARM64 will be supported.

## Manual updates

Updates will use standard Debian commands:

    sudo apt update
    sudo apt upgrade

Manually downloading each new package
should no longer be necessary.

## Automatic updates

Compatibility with unattended-upgrades is planned.

Automatic updates remain an administrator choice.
Installation must not change global settings
for unrelated repositories.

## Data preservation

Updates must preserve configuration, libraries,
users, permissions, favorites, playback history
and server data.

A verified backup is mandatory before
any database schema migration.

Repository addresses, signing keys and installation
commands will be published after package validation.

## See also

- [Release channels](Channels-EN)
- [Downgrading and recovery](Downgrade-EN)
