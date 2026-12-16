# Server administration

> Status: planned V1 requirements.

## Live configuration

Routine administrative operations should not
require restarting Mediatheca.

This includes server settings, media libraries,
users, permissions, metadata and extensions.

Changes must be validated before being applied.
An invalid configuration must not replace
a working configuration.

## Service continuity

Administrative changes must not unnecessarily
interrupt active playback sessions.

Permission changes remain subject to the
server's security rules.

## Restarts

Restarts are reserved for operations that
technically require them.

Administrators must be informed beforehand.

Mediatheca must not automatically restart
the host operating system.

## See also

- [Installation and updates](APT-EN)
- [Release channels](Channels-EN)
- [Downgrading and recovery](Downgrade-EN)
