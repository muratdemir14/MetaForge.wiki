# Privacy & Security

MetaForge is designed as a local Windows desktop application.

## Local File Processing

Files selected in MetaForge are processed locally as part of the normal metadata editing workflow.

The application does not require users to upload their selected files to a remote server for its standard metadata editing features.

## Custom Metadata Storage

Custom metadata is stored in companion JSON files next to the original files.

Example:

`document.pdf.metaforge.json`

These files remain under the user's local file management.

## User Responsibility

Users should:

- Keep backups of important files.
- Avoid editing files they do not have permission to modify.
- Protect sensitive files on their computer.
- Review metadata before sharing files publicly.

## PDF Signatures

Editing a digitally signed PDF can invalidate its existing signature.

Always consider the consequences before modifying signed documents.

## Third-Party Libraries

MetaForge uses third-party libraries, including:

- TagLib#
- Magick.NET
- iText

Each dependency has its own licensing and distribution terms.

## Privacy Statement

MetaForge's normal metadata editing workflow is designed to process selected files locally rather than upload them to a remote server.