# Troubleshooting Guide

This guide helps you resolve common issues with EOM - Eye On Metadata.

## 📋 Quick Diagnosis

### First Steps
1. **Restart EOM** - Solves many temporary issues
2. **Check system requirements** - Ensure your system meets minimum specs
3. **Update EOM** - Latest version may have fixes
4. **Check file permissions** - Ensure EOM can read/write files

## 🚨 Common Issues

### Installation Problems

#### "Python not found" Error
**Symptoms**: Error when running from source
**Solutions**:
```bash
# Check Python installation
python --version
# or
python3 --version

# Windows: Add Python to PATH
# Search "Environment Variables" in Start menu
# Add Python installation directory to PATH

# Linux/macOS: Install Python
# Ubuntu/Debian
sudo apt install python3 python3-pip

# macOS with Homebrew
brew install python
```

#### "Permission Denied" Error (Linux/macOS)
**Symptoms**: Cannot execute AppImage or run script
**Solutions**:
```bash
# Make AppImage executable
chmod +x EOM-Linux-x64.AppImage

# Fix script permissions
chmod +x main.py
```

#### Missing Qt Libraries (Linux)
**Symptoms**: "Qt platform plugin could not be initialized"
**Solutions**:
```bash
# Ubuntu/Debian
sudo apt install libqt6widgets6 libqt6gui6 libqt6core6

# Fedora
sudo dnf install qt6-qtbase qt6-qtbase-gui

# Arch Linux
sudo pacman -S qt6-base
```

### Application Launch Issues

#### EOM Won't Start
**Symptoms**: Application doesn't launch or crashes immediately
**Diagnostic Steps**:
1. Check system requirements
2. Run from terminal to see error messages:
   ```bash
   # Windows
   EOM.exe

   # Linux
   ./EOM-Linux-x64.AppImage

   # macOS
   /Applications/EOM.app/Contents/MacOS/EOM
   ```

**Solutions**:
- Update graphics drivers
- Install missing system libraries
- Check antivirus software (Windows)
- Verify file integrity (re-download if corrupted)

#### Slow Startup
**Symptoms**: Application takes long time to load
**Solutions**:
- Close unnecessary applications
- Check available RAM
- Run disk cleanup
- Disable startup programs

### File Processing Issues

#### "File Format Not Supported"
**Symptoms**: Error when trying to extract metadata
**Supported Formats**:
- **Images**: JPG, PNG, TIFF, BMP, GIF, WebP, RAW
- **Videos**: MP4, AVI, MOV, MKV, WMV, FLV, WebM
- **Audio**: MP3, WAV, FLAC, AAC, OGG, WMA, M4A
- **Documents**: PDF, DOCX, XLSX, PPTX, ODT
- **Archives**: ZIP, RAR, 7Z, TAR, GZ

**Solutions**:
1. Verify file extension matches content
2. Try with a different file of the same type
3. Convert file to supported format
4. Check if file is corrupted

#### "No Metadata Found"
**Symptoms**: Extraction completes but shows no metadata
**Possible Causes**:
- File genuinely contains no metadata
- Metadata was previously stripped
- File format limitations
- Corrupted metadata

**Solutions**:
1. Test with a known metadata-rich file (camera photo)
2. Try different files of the same type
3. Use a different metadata tool to verify
4. Check if file was processed by other software

#### "Permission Denied" During Processing
**Symptoms**: Cannot read or write files
**Solutions**:
```bash
# Check file permissions
ls -la filename

# Fix permissions (Linux/macOS)
chmod 644 filename

# Windows: Right-click → Properties → Security
# Ensure your user has Full Control
```

### Export Issues

#### Export Fails
**Symptoms**: Error when saving exported data
**Common Causes**:
- No write permission to destination
- Insufficient disk space
- Invalid characters in filename
- File already open in another application

**Solutions**:
1. Choose different save location
2. Free up disk space
3. Close file if open elsewhere
4. Use simple filename without special characters

#### Exported File is Empty
**Symptoms**: Export succeeds but file contains no data
**Solutions**:
1. Ensure metadata was extracted first
2. Check if any files actually contained metadata
3. Try different export format
4. Restart EOM and try again

### Interface Issues

#### UI Elements Not Displaying Correctly
**Symptoms**: Buttons missing, text cut off, layout issues
**Solutions**:
1. Restart application
2. Reset window size (minimize/maximize)
3. Check display scaling settings
4. Update graphics drivers

#### Application Freezes
**Symptoms**: EOM becomes unresponsive
**Immediate Actions**:
1. Wait - large files may take time to process
2. Check Task Manager/Activity Monitor for progress
3. Force quit if necessary (Ctrl+Alt+Del on Windows)

**Prevention**:
1. Process smaller batches
2. Close other memory-intensive applications
3. Ensure adequate system resources

### Performance Issues

#### Slow Metadata Extraction
**Symptoms**: Processing takes very long time
**Optimization Tips**:
1. **Close other applications** to free up resources
2. **Process smaller batches** instead of entire directories
3. **Use SSD storage** for better I/O performance
4. **Increase available RAM** if possible
5. **Process files locally** (not over network)

#### High Memory Usage
**Symptoms**: System becomes slow, out of memory errors
**Solutions**:
1. Restart EOM to clear memory leaks
2. Process files in smaller batches
3. Close unnecessary browser tabs and applications
4. Add more RAM if consistently problematic

### Platform-Specific Issues

#### Windows Issues

**Antivirus Blocking EOM**:
- Add EOM to antivirus whitelist
- Download only from official GitHub releases
- Temporarily disable real-time protection during installation

**Windows Defender SmartScreen**:
- Click "More info" → "Run anyway"
- EOM is not code-signed but is safe from official releases

**High DPI Display Issues**:
- Right-click EOM → Properties → Compatibility
- Check "Override high DPI scaling behavior"

#### macOS Issues

**"App is from unidentified developer"**:
```bash
# Allow in System Preferences → Security & Privacy
# Or run from terminal:
xattr -dr com.apple.quarantine /Applications/EOM.app
```

**Gatekeeper Issues**:
- Hold Option key and right-click EOM
- Select "Open" from context menu

#### Linux Issues

**AppImage Won't Run**:
```bash
# Install FUSE (if needed)
sudo apt install fuse libfuse2

# Make executable
chmod +x EOM-Linux-x64.AppImage

# Run from terminal to see errors
./EOM-Linux-x64.AppImage
```

**Missing System Libraries**:
```bash
# Check dependencies
ldd EOM-Linux-x64.AppImage

# Install missing libraries
sudo apt install libxcb-xinerama0 libxcb-cursor0
```

## 🔧 Advanced Troubleshooting

### Collecting Debug Information

#### Enable Debug Logging
Run EOM from terminal with debug mode:
```bash
# Windows
EOM.exe --debug

# Linux
./EOM-Linux-x64.AppImage --debug

# From source
python main.py --debug
```

#### System Information to Collect
When reporting issues, include:
- Operating system and version
- EOM version
- Python version (if running from source)
- Error messages (exact text)
- Steps to reproduce the problem
- Sample files (if not sensitive)

#### Log File Locations
- **Windows**: `%APPDATA%/EOM/logs/`
- **macOS**: `~/Library/Application Support/EOM/logs/`
- **Linux**: `~/.local/share/EOM/logs/`

### Database/Config Issues

#### Reset EOM Settings
```bash
# Windows
del "%APPDATA%\EOM\config.ini"

# macOS
rm "~/Library/Application Support/EOM/config.ini"

# Linux
rm "~/.local/share/EOM/config.ini"
```

#### Clear Cache
```bash
# Windows
rmdir /s "%TEMP%\EOM"

# macOS/Linux
rm -rf /tmp/EOM
```

### Network-Related Issues

#### Processing Network Files
**Symptoms**: Slow or failed processing of files on network drives
**Solutions**:
1. Copy files locally before processing
2. Ensure stable network connection
3. Use wired connection instead of WiFi for large files
4. Check network drive permissions

## 🆘 Getting Help

### Self-Help Resources
1. **Search this wiki** for similar issues
2. **Check FAQ** for common questions
3. **Review GitHub issues** for known problems
4. **Try different approaches** (different files, formats, etc.)

### When to Seek Help
Contact support if:
- Problem persists after trying solutions
- You find a new bug
- You need feature clarification
- Installation fails completely

### How to Report Issues

#### GitHub Issues
Create a new issue with:
1. **Clear title** describing the problem
2. **Detailed description** of what happened
3. **Steps to reproduce** the issue
4. **Expected vs actual behavior**
5. **System information** (OS, version, etc.)
6. **Error messages** (exact text)
7. **Screenshots** if helpful

#### Information Template
```
**Problem Description**:
Brief description of the issue

**Steps to Reproduce**:
1. Step one
2. Step two
3. Step three

**Expected Behavior**:
What should happen

**Actual Behavior**:
What actually happens

**System Information**:
- OS: [Windows 11 / macOS 13 / Ubuntu 22.04]
- EOM Version: [1.0.0]
- Python Version: [3.10.5] (if applicable)

**Error Messages**:
```
Paste any error messages here
```

**Additional Context**:
Any other relevant information
```

### Support Channels
- **🐛 Bug Reports**: [GitHub Issues](https://github.com/abogo-nono/eom/issues)
- **💬 General Help**: [GitHub Discussions](https://github.com/abogo-nono/eom/discussions)
- **📧 Private Issues**: support@eom-app.dev

---

← [User Guide](User-Guide) | [FAQ](FAQ) →