# Frequently Asked Questions (FAQ)

Common questions and answers about EOM - Eye On Metadata.

## 🔍 General Questions

### What is EOM?
EOM (Eye On Metadata) is a cross-platform desktop application that extracts, views, and manages metadata from various file formats including images, videos, audio files, and documents.

### Is EOM free to use?
Yes! EOM is completely free and open-source software released under the GPL-3.0 license.

### What platforms does EOM support?
EOM runs on Windows 10+, macOS 10.14+, and Linux (Ubuntu 18.04+). We provide pre-built executables for all platforms.

### Do I need technical knowledge to use EOM?
No! EOM is designed for both technical and non-technical users with an intuitive interface and comprehensive documentation.

## 📁 File Support

### What file formats does EOM support?
EOM supports a wide range of formats:

- **Images**: JPG, PNG, TIFF, BMP, GIF, WebP, RAW formats (CR2, NEF, ARW, etc.)
- **Videos**: MP4, AVI, MOV, MKV, WMV, FLV, WebM, 3GP
- **Audio**: MP3, WAV, FLAC, AAC, OGG, WMA, M4A, APE
- **Documents**: PDF, DOCX, XLSX, PPTX, ODT, ODS, RTF
- **Archives**: ZIP, RAR, 7Z, TAR, GZ, BZ2

### Can EOM handle RAW camera files?
Yes! EOM supports most RAW formats including CR2 (Canon), NEF (Nikon), ARW (Sony), DNG (Adobe), and many others.

### What about proprietary formats?
EOM supports many proprietary formats, but some may require additional codecs or libraries. If you encounter an unsupported format, please report it as a feature request.

### Can EOM process encrypted files?
No, EOM cannot extract metadata from encrypted or password-protected files for security reasons.

## 🔧 Features & Functionality

### What types of metadata can EOM extract?
EOM extracts comprehensive metadata including:

- **Technical data**: Resolution, bitrate, codec, file size
- **Creation info**: Timestamps, camera settings, GPS coordinates
- **Content data**: Author, title, keywords, copyright
- **EXIF data**: Camera make/model, exposure settings, ISO
- **XMP/IPTC**: Professional photography metadata

### Can EOM remove metadata from files?
Yes, but currently only from image files. This feature removes EXIF, IPTC, and XMP data while preserving image quality.

### Does EOM modify my original files?
- **Metadata extraction**: Never modifies original files
- **Metadata removal**: Creates backups before modification
- **Export**: Creates separate output files

### Can I process multiple files at once?
Yes! EOM supports batch processing of entire directories. Select "Multiple Files" mode and choose a folder containing your files.

### What export formats are available?
EOM can export metadata in multiple formats:
- **TXT**: Human-readable plain text
- **JSON**: Structured data for developers
- **CSV**: Spreadsheet-compatible format
- **XML**: Universal markup format

## 🖥️ Technical Questions

### What are the system requirements?
**Minimum**:
- OS: Windows 10, macOS 10.14, or Linux (Ubuntu 18.04+)
- RAM: 4GB
- Storage: 100MB free space
- Python 3.8+ (if running from source)

**Recommended**:
- RAM: 8GB or more
- SSD storage for better performance
- Multi-core processor for large files

### Why does EOM need so much memory for some files?
Large video files, high-resolution images, and complex documents require more memory to process. Processing files locally (not over network) and closing other applications can help.

### Can I run EOM on older systems?
EOM may work on older systems but performance will be limited. For best results, use systems that meet our minimum requirements.

### Does EOM work offline?
Yes! EOM is completely offline - it doesn't require internet connection and doesn't send any data to external servers.

## 🔒 Privacy & Security

### Does EOM collect any personal data?
No! EOM is completely privacy-focused:
- No telemetry or analytics
- No data collection
- All processing is local
- No internet connection required

### Is my metadata sent anywhere?
Never. All metadata extraction and processing happens locally on your computer. EOM doesn't connect to the internet unless you explicitly open external links.

### Can I trust EOM with sensitive files?
Yes. EOM processes files locally and creates backups before any modifications. However, always maintain your own backups of important files.

### What happens to removed metadata?
When removing metadata from images, the original data is permanently deleted. However, EOM creates backup copies of original files before processing.

## 🚨 Troubleshooting

### EOM won't start - what should I do?
1. Check system requirements
2. Restart your computer
3. Run EOM as administrator (Windows)
4. Check antivirus settings
5. Re-download from official sources
6. See our [Troubleshooting Guide](Troubleshooting)

### Why do some files show "No metadata found"?
This is normal for several reasons:
- Some files genuinely contain no metadata
- Metadata was previously stripped
- File format limitations
- Try with a camera photo to verify EOM is working

### Export fails - what's wrong?
Common causes:
- No write permission to destination folder
- Insufficient disk space
- File already open in another application
- Invalid characters in filename

### Processing is very slow - how to speed up?
1. Close other applications
2. Process smaller batches
3. Use local storage (not network drives)
4. Ensure adequate RAM
5. Use SSD storage if available

## 🤝 Contributing & Support

### How can I contribute to EOM?
Several ways to help:
- **Report bugs** on GitHub Issues
- **Suggest features** for future versions
- **Contribute code** via pull requests
- **Improve documentation** and translations
- **Help other users** in discussions

### I found a bug - how do I report it?
1. Check if it's already reported in [GitHub Issues](https://github.com/abogo-nono/eom/issues)
2. Create a new issue with detailed information
3. Include system info, error messages, and steps to reproduce
4. Add screenshots if helpful

### Can I request new features?
Absolutely! We welcome feature requests:
1. Check existing requests first
2. Create a detailed GitHub issue
3. Explain the use case and benefits
4. Be patient - development takes time

### How do I get help?
Multiple support channels:
- **Documentation**: Check this wiki first
- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For general questions
- **Email**: support@eom-app.dev for private issues

## 🔄 Updates & Versions

### How do I update EOM?
- **Executable**: Download the latest version from GitHub Releases
- **Source**: `git pull` and update dependencies
- **Future**: Automatic update checking planned

### How often is EOM updated?
We aim for regular updates with bug fixes and new features. Follow the GitHub repository for announcements.

### Will my settings be preserved during updates?
Yes, user settings and preferences are preserved across updates.

### What's planned for future versions?
Upcoming features include:
- More file format support
- Advanced filtering and search
- Batch editing capabilities
- Plugin system
- Cloud integration options

## 📊 Performance & Limitations

### What's the largest file EOM can handle?
EOM can handle very large files (several GB), but processing time and memory usage will increase accordingly. For best performance:
- Process files under 1GB individually
- Use batch processing for many small files
- Ensure adequate system resources

### How many files can I process at once?
There's no hard limit, but practical limits depend on:
- Available system memory
- File sizes and types
- System performance

For best results, process 100-500 files per batch.

### Does file location affect performance?
Yes significantly:
- **Local SSD**: Fastest
- **Local HDD**: Good
- **Network drives**: Slower
- **Cloud storage**: Slowest

Copy files locally for best performance.

## 🌍 Localization

### Is EOM available in other languages?
Currently, EOM is in English only, but we're planning internationalization for future versions.

### Can I help translate EOM?
Yes! Translation contributions are welcome. Contact us via GitHub Issues to get started.

### Will EOM support right-to-left languages?
RTL language support is planned for future versions when we implement internationalization.

---

Still have questions? Check our [Troubleshooting Guide](Troubleshooting) or [create an issue](https://github.com/abogo-nono/eom/issues/new) on GitHub.

← [Troubleshooting](Troubleshooting) | [Changelog](Changelog) →