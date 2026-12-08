# Development Guide

This guide provides an overview of the MetaForge development environment.

## Technology Stack

MetaForge is built using:

- C#
- WPF
- .NET 8
- TagLib#
- Magick.NET
- iText

## Requirements

To build MetaForge from source, you need:

- Windows 10 or Windows 11.
- .NET 8 SDK.
- Git.
- A compatible development environment.

## Getting the Source Code

Clone the repository:

```bash
git clone https://github.com/muratdemir14/MetaForge.git
```

Open the repository directory:

```bash
cd MetaForge
```

## Restore Dependencies

```bash
dotnet restore
```

## Build the Project

```bash
dotnet build -c Release
```

## Run the Application

```bash
dotnet run --project .\MetaForge.csproj
```

## Main Technologies

### WPF

Used to build the Windows desktop user interface.

### TagLib#

Used for supported standard audio metadata operations.

### Magick.NET

Used for supported image metadata operations, including EXIF and XMP.

### iText

Used for PDF document properties and XMP metadata.

## Development Notes

- Keep the application compatible with its intended Windows environment.
- Preserve existing project structure unless a change is necessary.
- Consider file format limitations when implementing metadata features.
- Protect original files during editing operations.
- Review third-party dependency licenses before distributing builds.

## Build Configuration

The project uses .NET 8 and can be built using the .NET CLI commands listed above.