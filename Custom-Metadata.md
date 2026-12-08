# Custom Metadata

MetaForge provides a custom metadata system for storing additional information about files.

Unlike standard metadata editing, custom metadata is stored in a separate JSON companion file.

## How It Works

When custom metadata is associated with a file, MetaForge uses a companion JSON file next to the original file.

Example:

Original file:

`example.jpg`

Companion file:

`example.jpg.metaforge.json`

The original file is not modified by this custom metadata operation.

## Why Use Custom Metadata?

Custom metadata can be useful when:

- You want to store additional information.
- The original file format does not support a desired field.
- You want to keep custom information separate from standard metadata.
- You want to apply the same custom metadata to multiple files.

## Bulk Custom Metadata

MetaForge supports applying custom metadata to multiple files.

This can help users organize groups of files using consistent custom information.

## Important Notes

- Companion JSON files must remain available for the associated custom metadata.
- Moving or renaming files may require keeping their companion files together.
- Deleting a companion JSON file removes the separately stored custom metadata.
- Custom metadata is not automatically embedded into the original file.