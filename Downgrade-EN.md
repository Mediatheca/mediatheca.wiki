# Downgrading and recovery

> Status: planned from the first alpha and beta releases.

## Purpose

Experimental releases may contain defects.

Administrators must be able to return to an earlier
version without completely reinstalling the server.

## Backup before migration

Every database schema migration requires
an automatic, consistent and verified backup.

If the backup fails, migration must not begin.

## Direct downgrade

A direct downgrade may be offered when configuration
and data are compatible with the target version.

Otherwise, it must be refused.

## Recovery

When a direct downgrade is impossible,
a compatible backup must be restored.

Before confirmation, administrators must be informed
of the backup date, target version and possible
loss of data recorded after the backup.

Cancellation must be possible.

Without a compatible backup, recovery must be refused.

## Limitations

Universal database backward compatibility
is not guaranteed.

Data integrity and controlled recovery take priority.

These procedures will be tested on AMD64 and ARM64
from the first alpha and beta distributions.

Final commands will be documented after validation.
