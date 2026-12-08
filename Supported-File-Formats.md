# Supported File Formats

MetaForge supports metadata operations for several file categories.

The exact fields available depend on the file format, its internal structure, and the libraries used by the application.

## Audio Files

MetaForge uses TagLib# to read and edit supported standard audio tags.

Supported formats include:

- MP3
- FLAC
- OGG
- OGA
- Opus
- WMA
- M4A
- MP4 audio
- WAV
- AIFF

Available metadata fields depend on the format and codec.

## Image Files

MetaForge uses Magick.NET for supported image metadata operations.

Supported formats include:

- JPEG
- TIFF
- PNG

Supported operations include reading and editing available EXIF and XMP metadata.

## PDF Files

MetaForge uses iText to work with PDF metadata.

Supported operations include:

- Viewing document properties.
- Editing supported document properties.
- Working with XMP metadata.

## Custom Metadata

Custom metadata is stored separately in companion JSON files.

This feature is available independently of the standard metadata structures supported by each file format.

## Limitations

Some files cannot be edited because they are:

- Encrypted.
- Digitally signed.
- Corrupted.
- Protected by permissions.
- Missing writable metadata fields.

Changing a digitally signed PDF can invalidate its existing signature.

## Important

The supported format list does not mean that every possible metadata field can be read or written in every file. Actual support depends on the file's structure and available metadata.