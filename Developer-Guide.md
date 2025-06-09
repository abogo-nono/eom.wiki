# Developer Guide

Welcome to the EOM development documentation! This guide will help you contribute to the project.

## 📋 Table of Contents

- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Architecture Overview](#architecture-overview)
- [Contributing Guidelines](#contributing-guidelines)
- [Code Style](#code-style)
- [Testing](#testing)
- [Building and Packaging](#building-and-packaging)

## 🚀 Development Setup

### Prerequisites

- Python 3.8 or higher
- Git
- Virtual environment tool (venv, conda, etc.)
- IDE (VS Code, PyCharm, etc.)

### Setting Up Development Environment

1. **Fork and clone the repository**:
   ```bash
   git clone https://github.com/YOUR_USERNAME/eom.git
   cd eom
   ```

2. **Create virtual environment**:
   ```bash
   python -m venv venv
   
   # Windows
   venv\Scripts\activate
   
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install development dependencies**:
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-dev.txt  # Development tools
   ```

4. **Install pre-commit hooks**:
   ```bash
   pre-commit install
   ```

5. **Run the application**:
   ```bash
   python main.py
   ```

### Development Tools

- **Code Formatting**: Black
- **Linting**: Pylint, Flake8
- **Type Checking**: MyPy
- **Testing**: Pytest
- **Documentation**: Sphinx

## 🏗️ Project Structure

```
eom/
├── main.py                 # Application entry point
├── app_ui.py              # UI definition (generated)
├── requirements.txt       # Production dependencies
├── requirements-dev.txt   # Development dependencies
├── README.md             # Project overview
├── LICENSE               # GPL-3.0 license
├── .gitignore           # Git ignore rules
├── assets/              # Images, icons, resources
├── controllers/         # Business logic controllers
│   ├── __init__.py
│   └── metadata_controller.py
├── utils/               # Utility modules
│   ├── __init__.py
│   ├── validators.py
│   └── worker_thread.py
├── widgets/             # Custom UI widgets
│   ├── __init__.py
│   └── report_widget.py
├── extractors/          # Metadata extraction logic
│   ├── __init__.py
│   ├── image_extractor.py
│   ├── video_extractor.py
│   ├── audio_extractor.py
│   └── document_extractor.py
├── tests/               # Test suite
│   ├── __init__.py
│   ├── test_extractors.py
│   ├── test_controllers.py
│   └── test_utils.py
└── docs/                # Documentation
    ├── conf.py
    └── source/
```

## 🏛️ Architecture Overview

### Design Pattern: MVC (Model-View-Controller)

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│      View       │    │   Controller    │    │      Model      │
│   (UI Layer)    │◄──►│ (Business Logic)│◄──►│  (Data Layer)   │
│                 │    │                 │    │                 │
│ - MainWindow    │    │ - MetadataCtrl  │    │ - Extractors    │
│ - Custom Widgets│    │ - FileValidator │    │ - File Handlers │
│ - UI Components │    │ - WorkerThread  │    │ - Data Models   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Key Components

**View Layer (UI)**:
- `main.py`: Main window and application entry
- `app_ui.py`: UI layout and components
- `widgets/`: Custom widget implementations

**Controller Layer (Business Logic)**:
- `controllers/metadata_controller.py`: Main business logic
- `utils/validators.py`: Input validation
- `utils/worker_thread.py`: Background processing

**Model Layer (Data)**:
- `extractors/`: Format-specific metadata extraction
- File I/O operations
- Data transformation and export

### Threading Model

```
Main Thread (UI)
    │
    ├── UI Events & Updates
    │
    └── Worker Thread
        ├── File Processing
        ├── Metadata Extraction
        └── Progress Updates → Main Thread
```

## 🤝 Contributing Guidelines

### Getting Started

1. **Check existing issues** for bugs or feature requests
2. **Create a new issue** to discuss major changes
3. **Fork the repository** and create a feature branch
4. **Make your changes** following our coding standards
5. **Write tests** for new functionality
6. **Submit a pull request** with a clear description

### Branch Naming Convention

- `feature/description` - New features
- `bugfix/description` - Bug fixes
- `hotfix/description` - Critical fixes
- `docs/description` - Documentation updates

### Commit Message Format

```
type(scope): short description

Longer description if needed.

Fixes #123
```

**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

**Examples**:
- `feat(extractor): add support for HEIC images`
- `fix(ui): resolve metadata table sorting issue`
- `docs(readme): update installation instructions`

### Pull Request Guidelines

1. **Clear title and description**
2. **Reference related issues**
3. **Include screenshots** for UI changes
4. **Ensure tests pass**
5. **Update documentation** if needed

## 🎨 Code Style

### Python Style Guide

We follow PEP 8 with some modifications:

```python
# Good
def extract_metadata(file_path: str) -> Dict[str, Any]:
    """Extract metadata from the given file.
    
    Args:
        file_path: Path to the file to process
        
    Returns:
        Dictionary containing extracted metadata
        
    Raises:
        FileNotFoundError: If file doesn't exist
        ValueError: If file format is unsupported
    """
    if not os.path.exists(file_path):
        raise FileNotFoundError(f"File not found: {file_path}")
    
    # Implementation here
    return metadata_dict

# Bad
def extract(path):
    # No documentation
    return stuff
```

### Code Formatting

```bash
# Format code with Black
black .

# Check with flake8
flake8 .

# Type checking with MyPy
mypy .
```

### Import Organization

```python
# Standard library imports
import os
import sys
from typing import Dict, List, Optional

# Third-party imports
from PySide6.QtWidgets import QWidget, QVBoxLayout
from PIL import Image

# Local imports
from controllers.metadata_controller import MetadataController
from utils.validators import FileValidator
```

## 🧪 Testing

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=. --cov-report=html

# Run specific test file
pytest tests/test_extractors.py

# Run with verbose output
pytest -v
```

### Test Structure

```python
import pytest
from unittest.mock import Mock, patch
from controllers.metadata_controller import MetadataController

class TestMetadataController:
    """Test cases for MetadataController."""
    
    def setup_method(self):
        """Set up test fixtures."""
        self.controller = MetadataController()
    
    def test_extract_image_metadata(self):
        """Test image metadata extraction."""
        # Arrange
        file_path = "tests/fixtures/sample.jpg"
        
        # Act
        result = self.controller.extract_metadata(file_path)
        
        # Assert
        assert result is not None
        assert "camera_make" in result
        assert "creation_date" in result
    
    @patch('os.path.exists')
    def test_extract_nonexistent_file(self, mock_exists):
        """Test handling of non-existent files."""
        # Arrange
        mock_exists.return_value = False
        
        # Act & Assert
        with pytest.raises(FileNotFoundError):
            self.controller.extract_metadata("nonexistent.jpg")
```

### Test Categories

- **Unit Tests**: Individual component testing
- **Integration Tests**: Component interaction testing
- **UI Tests**: User interface testing
- **Performance Tests**: Speed and memory usage

## 📦 Building and Packaging

### Development Build

```bash
# Run from source
python main.py

# Create development package
python setup.py develop
```

### Production Build

```bash
# Install build tools
pip install pyinstaller

# Build executable
pyinstaller --onefile --windowed main.py

# Build with custom icon (Windows)
pyinstaller --onefile --windowed --icon=assets/icon.ico main.py

# Build for distribution
python setup.py sdist bdist_wheel
```

### Cross-Platform Building

**Windows**:
```bash
pyinstaller --onefile --windowed --icon=assets/icon.ico main.py
```

**macOS**:
```bash
pyinstaller --onefile --windowed --icon=assets/icon.icns main.py
```

**Linux**:
```bash
pyinstaller --onefile main.py
```

### Docker Development

```dockerfile
FROM python:3.10-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
CMD ["python", "main.py"]
```

## 🔧 Development Workflow

### Daily Development

1. **Pull latest changes**:
   ```bash
   git pull origin main
   ```

2. **Create feature branch**:
   ```bash
   git checkout -b feature/new-feature
   ```

3. **Make changes and test**:
   ```bash
   pytest
   black .
   flake8 .
   ```

4. **Commit and push**:
   ```bash
   git add .
   git commit -m "feat: add new feature"
   git push origin feature/new-feature
   ```

5. **Create pull request** on GitHub

### Release Process

1. **Update version** in `__init__.py`
2. **Update CHANGELOG.md**
3. **Create release branch**
4. **Build and test** executables
5. **Create GitHub release**
6. **Deploy to package managers**

## 🐛 Debugging

### Common Debug Techniques

```python
# Logging
import logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

def problematic_function():
    logger.debug("Starting function")
    # Your code here
    logger.error("Something went wrong")

# PDB Debugging
import pdb
pdb.set_trace()  # Breakpoint

# Print debugging
print(f"Variable value: {variable}")
```

### Performance Profiling

```python
import cProfile
import pstats

# Profile your code
cProfile.run('your_function()', 'profile_stats')
stats = pstats.Stats('profile_stats')
stats.sort_stats('tottime').print_stats(10)
```

## 📚 Resources

- **PySide6 Documentation**: https://doc.qt.io/qtforpython/
- **Python Style Guide**: https://pep8.org/
- **Git Best Practices**: https://git-scm.com/book
- **Testing with Pytest**: https://pytest.org/

## 🤔 Need Help?

- **Documentation**: Check this wiki first
- **GitHub Issues**: Search existing issues
- **Discussions**: Join community discussions
- **Code Review**: Request help in pull requests

---

← [User Guide](User-Guide) | [API Reference](API-Reference) →