# Installation Guide

Complete installation instructions for auto-translate-localizables.

---

## Requirements

- **Python:** 3.7 or higher
- **pip:** Package installer for Python
- **Operating System:** macOS, Linux, or Windows

---

## Installation Methods

### Method 1: Install from PyPI (Recommended)

**When published to PyPI:**

```bash
pip install auto-translate-localizables
```

Verify installation:
```bash
auto-translate-xcloc --version
# Output: auto-translate-xcloc 1.0.0
```

### Method 2: Install from GitHub (Current)

```bash
# Clone the repository
git clone https://github.com/EhsanAzish80/Auto-Translate-localizables.git
cd Auto-Translate-localizables

# Install in editable mode
pip install -e .
```

### Method 3: Install from Source Archive

```bash
# Download and extract the latest release
wget https://github.com/EhsanAzish80/Auto-Translate-localizables/archive/refs/tags/v1.0.0.tar.gz
tar -xzf v1.0.0.tar.gz
cd Auto-Translate-localizables-1.0.0

# Install
pip install .
```

---

## Platform-Specific Instructions

### macOS

```bash
# Install Python (if needed)
brew install python3

# Install package
pip3 install auto-translate-localizables

# Add to PATH (if needed)
export PATH="$HOME/Library/Python/3.11/bin:$PATH"

# Verify
auto-translate-xcloc --version
```

### Linux (Ubuntu/Debian)

```bash
# Install Python and pip
sudo apt update
sudo apt install python3 python3-pip

# Install package
pip3 install auto-translate-localizables

# Add to PATH (if needed)
export PATH="$HOME/.local/bin:$PATH"

# Verify
auto-translate-xcloc --version
```

### Linux (Fedora/RHEL)

```bash
# Install Python and pip
sudo dnf install python3 python3-pip

# Install package
pip3 install auto-translate-localizables

# Verify
auto-translate-xcloc --version
```

### Windows

```powershell
# Install Python from python.org
# Then install package
pip install auto-translate-localizables

# Verify
auto-translate-xcloc --version
```

---

## Development Installation

For contributors or advanced users:

```bash
# Clone repository
git clone https://github.com/EhsanAzish80/Auto-Translate-localizables.git
cd Auto-Translate-localizables

# Install in editable mode with dev dependencies
pip install -e ".[dev]"

# Or use the install script
./install_dev.sh
```

---

## Verifying Installation

### Check CLI Command

```bash
auto-translate-xcloc --version
# Expected: auto-translate-xcloc 1.0.0

auto-translate-xcloc --help
# Should show help text
```

### Check Python Import

```bash
python3 -c "from auto_translate_localizables import XLIFFTranslator; print('✓ Import successful')"
# Expected: ✓ Import successful
```

### Check Available Commands

Both commands should work:
```bash
auto-translate-xcloc --version
xcloc-translate --version
```

---

## Dependencies

The package automatically installs these dependencies:

### Required
- `deep-translator>=1.11.4` - Translation API wrapper
- `lxml>=4.9.0` - XML/XLIFF processing

### Optional (GUI)
- `tkinter` - Usually included with Python

### Development (Optional)
- `pytest>=7.0` - Testing
- `black>=22.0` - Code formatting
- `mypy>=0.950` - Type checking

---

## Troubleshooting Installation

### Command Not Found

If `auto-translate-xcloc` is not found after installation:

**macOS/Linux:**
```bash
# Find where pip installed scripts
python3 -m pip show auto-translate-localizables

# Add to PATH
export PATH="$HOME/.local/bin:$PATH"
# Or for macOS:
export PATH="$HOME/Library/Python/3.11/bin:$PATH"

# Make permanent by adding to ~/.bashrc or ~/.zshrc
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

**Windows:**
```powershell
# Add Python Scripts to PATH via System Environment Variables
# Or use Python module syntax:
python -m auto_translate_localizables.cli --help
```

### Import Errors

If you get import errors:

```bash
# Reinstall dependencies
pip install -r requirements.txt --force-reinstall

# Or reinstall the package
pip install --force-reinstall auto-translate-localizables
```

### Permission Errors

**macOS/Linux:**
```bash
# Use --user flag to install in user directory
pip install --user auto-translate-localizables
```

**Windows:**
```powershell
# Run as administrator or use --user flag
pip install --user auto-translate-localizables
```

### SSL Certificate Errors

```bash
# Use trusted host flag
pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org auto-translate-localizables
```

---

## Upgrading

### Upgrade to Latest Version

```bash
pip install --upgrade auto-translate-localizables
```

### Upgrade from GitHub

```bash
cd Auto-Translate-localizables
git pull origin main
pip install --upgrade -e .
```

---

## Uninstalling

```bash
pip uninstall auto-translate-localizables
```

---

## Next Steps

✅ Installation complete!

- **[Quick Start](Quick-Start)** - Get started in 5 minutes
- **[Your First Translation](Your-First-Translation)** - Step-by-step tutorial
- **[CLI Reference](CLI-Reference)** - All commands and options

---

## Additional Resources

- [Python Installation Guide](https://www.python.org/downloads/)
- [pip Documentation](https://pip.pypa.io/)
- [GitHub Repository](https://github.com/EhsanAzish80/Auto-Translate-localizables)
