# Backup & Restore

MetaForge includes a backup mechanism for supported audio metadata editing operations.

## Automatic Audio Backups

Before saving supported audio metadata changes, MetaForge creates a timestamped backup.

This provides an additional recovery option if a metadata change produces an unwanted result.

## Why Backups Matter

Metadata changes can affect information stored inside a file. Keeping backups helps protect the original data.

## Restoring a File

If you need to restore an audio file:

1. Locate the backup created before the metadata change.
2. Identify the correct backup using its timestamp.
3. Keep the modified file separate.
4. Restore the backup according to your file management workflow.

## Custom Metadata Backups

Custom metadata is stored in companion JSON files.

To preserve custom metadata, keep the corresponding JSON files together with their original files.

## Recommendations

- Keep independent copies of important files.
- Do not delete backup files until you are certain they are no longer needed.
- Store important files in a separate backup location.

## Limitations

The automatic timestamped backup feature described here applies to supported audio metadata saving operations. Do not assume that every file format has the same automatic backup behavior.