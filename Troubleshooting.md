# Troubleshooting

This page covers common issues that may occur while using MetaForge.

## MetaForge Does Not Start

Possible causes:

- The .NET 8 Windows Desktop Runtime is missing.
- The installation is incomplete.
- Application files are missing or damaged.

Possible solutions:

1. Verify that the .NET 8 Windows Desktop Runtime is installed.
2. Reinstall MetaForge if necessary.
3. Make sure the downloaded installer package was extracted correctly.

## A File Cannot Be Edited

Possible causes:

- The file format is not supported.
- The file is read-only.
- The file is encrypted.
- The file is corrupted.
- The file has restricted permissions.
- The requested metadata field is not supported.

Check the file's properties and verify that it is accessible.

## PDF Editing Problems

Some PDF files cannot be edited because of encryption, digital signatures, corruption, or permission restrictions.

Remember that modifying a digitally signed PDF can invalidate its signature.

## Metadata Fields Are Missing

Metadata fields depend on the file format and its internal structure.

A field available in one format may not exist in another.

## Custom Metadata Is Missing

Check whether the corresponding companion JSON file still exists.

For example:

`example.jpg.metaforge.json`

Make sure the original file and its companion JSON file are stored together.

## Audio Metadata Changes Are Not Visible

Some applications display metadata differently.

Try reopening the file or checking it with another metadata viewer.

## Still Having Problems?

If the issue continues, report:

- Your Windows version.
- The MetaForge version.
- The affected file format.
- The steps that caused the problem.
- Any error message displayed by the application.

Do not share private files or sensitive personal information when reporting issues.