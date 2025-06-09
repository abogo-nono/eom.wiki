# Installation Guide

This guide will help you install and set up EOM on your system.

## 📋 System Requirements

### Minimum Requirements
- **Operating System**: Windows 10, macOS 10.14, or Linux (Ubuntu 18.04+)
- **Python**: 3.8 or higher (if running from source)
- **RAM**: 4GB
- **Storage**: 100MB free space
- **Display**: 1024x768 resolution minimum

### Recommended Requirements
- **RAM**: 8GB or more
- **Storage**: 500MB free space
- **Display**: 1920x1080 resolution
- **Multi-core processor** for better performance with large files

## 🚀 Installation Methods

### Method 1: Download Executable (Recommended)

1. **Download the latest release**:
   - Visit the [Releases page](https://github.com/abogo-nono/eom/releases)
   - Download the appropriate version for your operating system:
     - `EOM-Windows-x64.exe` for Windows
     - `EOM-macOS.dmg` for macOS
     - `EOM-Linux-x64.AppImage` for Linux

2. **Install and run**:
   - **Windows**: Run the `.exe` file and follow the installation wizard
   - **macOS**: Open the `.dmg` file and drag EOM to Applications folder
   - **Linux**: Make the `.AppImage` executable and run it:
     ```bash
     chmod +x EOM-Linux-x64.AppImage
     ./EOM-Linux-x64.AppImage
     ```

### Method 2: Run from Source

1. **Clone the repository**:
   ```bash
   git clone https://github.com/abogo-nono/eom.git
   cd eom
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv eom_env
   
   # Activate on Windows
   eom_env\Scripts\activate
   
   # Activate on macOS/Linux
   source eom_env/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**:
   ```bash
   python main.py
   ```

### Method 3: Install via pip (Future Release)

```bash
pip install eom-metadata
eom
```

## 🔧 Dependencies

EOM requires the following Python packages:

```
PySide6>=6.5.0
Pillow>=9.0.0
exifread>=3.0.0
mutagen>=1.45.0
PyPDF2>=3.0.0
python-docx>=0.8.11
openpyxl>=3.0.9
```

## 🐧 Linux-Specific Setup

### Ubuntu/Debian
```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
sudo apt install libxcb-xinerama0  # For Qt applications
```

### Fedora/CentOS
```bash
sudo dnf install python3 python3-pip
sudo dnf install qt6-qtbase-devel  # For Qt applications
```

### Arch Linux
```bash
sudo pacman -S python python-pip
sudo pacman -S qt6-base  # For Qt applications
```

## 🍎 macOS-Specific Setup

1. **Install Homebrew** (if not already installed):
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. **Install Python**:
   ```bash
   brew install python
   ```

3. **Install Qt dependencies**:
   ```bash
   brew install qt6
   ```

## 🪟 Windows-Specific Setup

1. **Install Python** from [python.org](https://www.python.org/downloads/)
   - Make sure to check "Add Python to PATH" during installation

2. **Install Microsoft Visual C++ Redistributable** (if not already installed):
   - Download from [Microsoft's website](https://aka.ms/vs/17/release/vc_redist.x64.exe)

## ✅ Verify Installation

After installation, verify EOM is working correctly:

1. **Launch EOM**
2. **Test basic functionality**:
   - Open a sample image file
   - Extract metadata
   - Export the results

## 🔄 Updating EOM

### Executable Version
- Download and install the latest release from GitHub
- The installer will update your existing installation

### Source Version
```bash
cd eom
git pull origin main
pip install -r requirements.txt --upgrade
```

## 🗑️ Uninstalling EOM

### Windows
- Use "Add or Remove Programs" in Windows Settings
- Or run the uninstaller from the Start Menu

### macOS
- Drag EOM from the Applications folder to the Trash
- Empty Trash

### Linux
- Delete the AppImage file
- Remove any desktop entries if created

### Source Installation
- Delete the project folder
- Deactivate and remove the virtual environment

## 🚨 Troubleshooting Installation

### Common Issues

**Python not found**:
- Ensure Python 3.8+ is installed and in your PATH
- Try using `python3` instead of `python`

**Permission denied (Linux/macOS)**:
```bash
chmod +x EOM-Linux-x64.AppImage
```

**Missing Qt libraries (Linux)**:
```bash
sudo apt install libqt6widgets6 libqt6gui6 libqt6core6
```

**Antivirus blocking (Windows)**:
- Add EOM to your antivirus whitelist
- Download from official GitHub releases only

### Getting Help

If you encounter issues:
1. Check the [Troubleshooting page](Troubleshooting)
2. Search [existing issues](https://github.com/abogo-nono/eom/issues)
3. Create a [new issue](https://github.com/abogo-nono/eom/issues/new) with:
   - Your operating system and version
   - Python version (if applicable)
   - Error messages
   - Steps to reproduce the problem

---

Next: [User Guide](User-Guide) →