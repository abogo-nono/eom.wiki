# User Guide

This comprehensive guide will help you master all features of EOM - Eye On Metadata.

## 📖 Table of Contents

- [Getting Started](#getting-started)
- [Interface Overview](#interface-overview)
- [Extracting Metadata](#extracting-metadata)
- [Removing Metadata](#removing-metadata)
- [Exporting Data](#exporting-data)
- [Batch Processing](#batch-processing)
- [Tips and Tricks](#tips-and-tricks)

## 🚀 Getting Started

### First Launch

1. **Launch EOM** from your desktop or applications folder
2. **Familiarize yourself** with the interface
3. **Try extracting metadata** from a sample file
4. **Explore the documentation** in the Docs tab

### Basic Workflow

1. **Select a file or directory**
2. **Choose extraction type** (single file or batch)
3. **Click Extract** to analyze metadata
4. **Review the results** in the table
5. **Export data** if needed

## 🖥️ Interface Overview

### Main Navigation

EOM has four main sections accessible via the left sidebar:

- **📚 Docs**: Documentation and help content
- **🔍 Extract**: Extract metadata from files
- **🗑️ Remove**: Remove metadata from files (images only)
- **🛠️ Report**: Bug reports and support information

### Window Controls

- **Minimize**: Minimize EOM to taskbar
- **Maximize**: Toggle fullscreen mode
- **Close**: Exit the application

### Drag and Drop

EOM supports drag and drop functionality:
- Drag files directly onto the window
- Automatically switches to the Extract tab
- Populates the file path field

## 🔍 Extracting Metadata

### Single File Extraction

1. **Navigate to the Extract tab**
2. **Select "Single File"** from the dropdown
3. **Choose your file**:
   - Click the "Browse" button
   - Or drag and drop the file
4. **Click "Extract"** to start processing
5. **View results** in the metadata table

### Supported File Types

| Category | Formats | Metadata Types |
|----------|---------|----------------|
| **Images** | JPG, PNG, TIFF, BMP, GIF, WebP, RAW | EXIF, IPTC, XMP, GPS |
| **Videos** | MP4, AVI, MOV, MKV, WMV, FLV | Duration, codec, resolution, bitrate |
| **Audio** | MP3, WAV, FLAC, AAC, OGG, M4A | Artist, album, genre, bitrate |
| **Documents** | PDF, DOCX, XLSX, PPTX | Author, creation date, title |
| **Archives** | ZIP, RAR, 7Z, TAR | Creation date, compression info |

### Understanding the Results

The metadata table shows:
- **Property Name**: The metadata field name
- **Value**: The actual metadata value
- **Icons**: Visual indicators for different data types:
  - 📅 Dates and timestamps
  - 💾 File sizes and technical specs
  - ⏱️ Duration and timing
  - 🎵 Audio/video properties
  - ✍️ Content metadata (author, title, etc.)

### Multiple Files (Batch Processing)

1. **Select "Multiple Files"** from dropdown
2. **Choose a directory** containing your files
3. **Click "Extract"** to process all supported files
4. **Review results** organized by filename
5. **Each file's metadata** is displayed separately

## 🗑️ Removing Metadata

> **Note**: Metadata removal is currently supported for image files only.

### Single Image Removal

1. **Navigate to the Remove tab**
2. **Select "Single File"** from dropdown
3. **Browse for an image file**
4. **Click "Remove"** to strip metadata
5. **Confirm the action** in the dialog
6. **Check results** in the removal table

### Batch Image Removal

1. **Select "Multiple Files"** from dropdown
2. **Choose a directory** with image files
3. **Click "Remove"** to process all images
4. **Confirm the batch operation**
5. **Review removal status** for each file

### What Gets Removed

- **EXIF data**: Camera settings, GPS coordinates
- **IPTC data**: Keywords, captions, copyright
- **XMP data**: Adobe metadata, ratings
- **Thumbnail data**: Embedded preview images

### Safety Features

- **Backup creation**: Original files are backed up
- **Selective removal**: Only metadata is removed, image quality preserved
- **Batch confirmation**: Confirms before processing multiple files
- **Error handling**: Reports any files that couldn't be processed

## 📤 Exporting Data

### Export Formats

EOM supports multiple export formats:

- **TXT**: Human-readable plain text
- **JSON**: Structured data for developers
- **CSV**: Spreadsheet-compatible format
- **XML**: Universal markup format

### How to Export

1. **Extract metadata** from your files first
2. **Click "Export"** button
3. **Choose export format** from the file dialog
4. **Select save location**
5. **Click "Save"** to generate the file

### Export Examples

**TXT Format**:
```
=== Metadata for photo.jpg ===
Camera Make: Canon
Camera Model: EOS 5D Mark IV
Creation Date: 2024-01-15 14:30:22
GPS Latitude: 40.7128° N
GPS Longitude: 74.0060° W
```

**JSON Format**:
```json
{
  "photo.jpg": {
    "camera_make": "Canon",
    "camera_model": "EOS 5D Mark IV",
    "creation_date": "2024-01-15T14:30:22",
    "gps_latitude": 40.7128,
    "gps_longitude": -74.0060
  }
}
```

**CSV Format**:
```csv
Filename, Camera Make, Camera Model ,Creation Date ,GPS Latitude ,GPS Longitude
photo.jpg, Canon, EOS 5D Mark IV,2024-01-15 14:30:22,40.7128,-74.0060
```

## ⚡ Tips and Tricks

### Performance Optimization

- **Process smaller batches** for better performance
- **Close other applications** when processing large files
- **Use SSD storage** for faster file access
- **Ensure adequate RAM** for video file processing

### Keyboard Shortcuts

- **Ctrl+O** (Cmd+O on Mac): Browse for files
- **Ctrl+E** (Cmd+E on Mac): Extract metadata
- **Ctrl+S** (Cmd+S on Mac): Export data
- **F1**: Open documentation

### File Organization Tips

- **Organize by file type** for efficient batch processing
- **Use descriptive folder names** for better organization
- **Keep originals safe** before metadata removal
- **Regular backups** of processed files

### Working with Large Files

- **Video files**: May take longer to process, be patient
- **RAW images**: Contain extensive metadata, expect detailed results
- **Document files**: Some may require specific software to be installed
- **Archive files**: Processing time depends on archive size and contents

### Common Workflows

**Photography Workflow**:
1. Import photos from a camera
2. Extract metadata to catalog GPS locations
3. Export GPS data for mapping
4. Remove metadata before sharing online

**Digital Forensics Workflow**:
1. Extract metadata from evidence files
2. Export comprehensive reports
3. Analyze timestamps and technical details
4. Generate court-ready documentation

**Content Management Workflow**:
1. Batch process media libraries
2. Extract the creator and copyright information
3. Export to the spreadsheet for database import
4. Organize files based on metadata

## 🚨 Troubleshooting

### Common Issues

**No metadata found**:
- Some files genuinely contain no metadata
- Try different file types to verify EOM is working
- Check if the file is corrupted

**Export fails**:
- Ensure you have write permissions to the destination
- Check available disk space
- Try a different export format

**Slow processing**:
- Close unnecessary applications
- Process smaller batches
- Check system resources

**Interface issues**:
- Restart the application
- Check for software updates
- Verify system requirements

### Getting Help

If you need assistance:
1. Check the [FAQ](FAQ) page
2. Visit the [Troubleshooting](Troubleshooting) page
3. Search [GitHub issues](https://github.com/abogo-nono/eom/issues)
4. Create a new issue with detailed information

---

← [Installation Guide](Installation) | [Supported Formats](Supported-Formats) →