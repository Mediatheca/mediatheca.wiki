# Release channels

> Status: approved requirements for future releases.

Three independent release channels are planned.

| Channel | Intended audience |
|---|---|
| Stable | Everyday use |
| Beta | Testing upcoming releases |
| Alpha | Experimental releases |

## Channel persistence

The selected channel is preserved during
manual and automatic updates.

Each channel distributes only its own releases.

Publishing a stable release does not trigger
an automatic channel switch.

## Switching channels

Only the administrator may change channels,
without uninstalling the server.

Configuration and data compatibility must
be checked before changing versions.

## Testing

Alpha and beta testers must not be trapped
on an unsuitable release.

Recovery to stable will be tested from
the first alpha and beta distributions.

- [Downgrading and recovery](Downgrade-EN)
