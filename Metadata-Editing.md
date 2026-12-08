# Metadata Editing

MetaForge allows users to inspect and edit supported metadata in audio files, images, and PDF documents.

## What Is Metadata?

Metadata is information stored inside or alongside a file. Examples include:

- Title
- Author
- Artist
- Album
- Description
- Copyright
- Creation information
- Image EXIF information
- PDF document properties

Available fields depend on the file format.

## Editing Audio Metadata

MetaForge uses TagLib# to work with supported audio tags.

Typical metadata may include:

- Title
- Artist
- Album
- Album artist
- Genre
- Year
- Track number
- Comments

Not every field is available for every audio format.

## Editing Image Metadata

MetaForge uses Magick.NET for supported EXIF and XMP operations.

Depending on the image, available metadata may include:

- Image description
- Copyright
- Author information
- EXIF properties
- XMP properties

## Editing PDF Metadata

MetaForge uses iText to work with supported PDF document properties and XMP metadata.

Some PDFs may not be editable because of encryption, digital signatures, corruption, or document permissions.

## Saving Changes

1. Select a file.
2. Review its available metadata.
3. Edit the desired fields.
4. Save the changes.

For supported audio metadata operations, MetaForge creates a timestamped backup before saving.

## Important Considerations

- Metadata support varies by format.
- Editing a signed PDF can invalidate its signature.
- Keep separate backups of important files.
- Some metadata may not be preserved by other applications.