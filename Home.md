# 🌍 auto-translate-localizables Wiki

**Welcome to the comprehensive documentation for auto-translate-localizables!**

A production-ready Python package that automates Xcode .xcloc localization using reproducible, CI-friendly machine translation—built for real iOS teams.

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/EhsanAzish80/Auto-Translate-localizables/releases)
[![Python](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/EhsanAzish80/Auto-Translate-localizables/blob/main/LICENSE)

---

## 📚 Documentation

### Getting Started
- **[Installation](Installation)** - How to install the package
- **[Quick Start](Quick-Start)** - Get up and running in 5 minutes
- **[Your First Translation](Your-First-Translation)** - Step-by-step tutorial

### Using the Tool
- **[CLI Reference](CLI-Reference)** - Complete command-line reference
- **[Python API](Python-API)** - Using as a Python library
- **[GUI Application](GUI-Application)** - Desktop application guide
- **[Workflow Integration](Workflow-Integration)** - Xcode export/import workflow

### Automation
- **[GitHub Actions Setup](GitHub-Actions-Setup)** - Automated CI/CD translation
- **[Auto-Translate Workflow](Auto-Translate-Workflow)** - Automatic PR creation
- **[Validation Workflow](Validation-Workflow)** - PR validation setup

### Features & Safety
- **[Placeholder Preservation](Placeholder-Preservation)** - How placeholders are protected
- **[Language Support](Language-Support)** - All 113 supported languages
- **[Safety Features](Safety-Features)** - Validation, backups, error handling
- **[CI-CD Modes](CI-CD-Modes)** - Dry-run, only-missing, fail-on-error modes

### Advanced Topics
- **[Provider Architecture](Provider-Architecture)** - Translation provider system
- **[Error Handling](Error-Handling)** - How errors are handled and reported
- **[Performance Tips](Performance-Tips)** - Optimizing for large projects
- **[Custom Configuration](Custom-Configuration)** - Advanced configuration options

### Troubleshooting & Help
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[Contributing](Contributing)** - How to contribute
- **[Changelog](Changelog)** - Version history and updates

---

## 🎯 Why This Tool Exists

**Problem:** Xcode exports `.xcloc` files for localization, but Apple provides no bulk translation workflow. Manual translation of hundreds of strings is tedious and error-prone.

**Solution:** This tool automates the entire process while maintaining safety through strict placeholder validation, XLIFF structure preservation, and CI-friendly modes.

---

## ✨ Key Features

### 🎯 Zero Configuration
- Automatically detects Xcode .xcloc folders
- Identifies source and target languages
- Finds all XLIFF files recursively

### 🛡️ Strict Safety
- Validates placeholder preservation (`%@`, `%d`, `{0}`, etc.)
- XLIFF structure validation
- Automatic backup and restore on errors
- Dry-run mode for safe preview

### 🌐 Comprehensive Language Support
- 113 languages with explicit mappings
- Regional variants (zh-Hans, zh-Hant, pt-BR, es-419)
- No Google auto-guess surprises

### ⚡ CI/CD Ready
- `--dry-run` for safe testing
- `--only-missing` for incremental updates
- `--fail-on-placeholder-mismatch` for strict validation
- Proper exit codes (0, 1, 130)
- GitHub Actions workflows included

### 🔧 Multiple Interfaces
- **CLI:** `auto-translate-xcloc` command
- **Python API:** Import and use in your scripts
- **GUI:** Desktop application with progress tracking
- **GitHub Actions:** Automated PR creation

---

## 🚀 Quick Start

### Installation
```bash
pip install auto-translate-localizables
```

### Basic Usage
```bash
# Translate all languages in workspace
auto-translate-xcloc --workspace /path/to/localization

# Preview without changes
auto-translate-xcloc --workspace /path/to/localization --dry-run

# Only translate missing strings
auto-translate-xcloc --workspace /path/to/localization --only-missing
```

### Python API
```python
from auto_translate_localizables import XLIFFTranslator

translator = XLIFFTranslator(workspace_dir="/path/to/localization")
results = translator.process_all_languages(skip_languages=['en'])
```

---

## 📖 Documentation Index

### By Task
- **I want to install the tool** → [Installation](Installation)
- **I want to translate my first project** → [Your First Translation](Your-First-Translation)
- **I want to automate with GitHub Actions** → [GitHub Actions Setup](GitHub-Actions-Setup)
- **I need all CLI options** → [CLI Reference](CLI-Reference)
- **I want to use it in Python** → [Python API](Python-API)
- **Something went wrong** → [Troubleshooting](Troubleshooting)
- **I have questions** → [FAQ](FAQ)

### By Feature
- **Placeholder handling** → [Placeholder Preservation](Placeholder-Preservation)
- **Supported languages** → [Language Support](Language-Support)
- **Safety mechanisms** → [Safety Features](Safety-Features)
- **CI/CD integration** → [CI-CD Modes](CI-CD-Modes)
- **Error messages** → [Error Handling](Error-Handling)

---

## 🤝 Getting Help

- **Issues:** [GitHub Issues](https://github.com/EhsanAzish80/Auto-Translate-localizables/issues)
- **Discussions:** [GitHub Discussions](https://github.com/EhsanAzish80/Auto-Translate-localizables/discussions)
- **Email:** ehsanazish80@gmail.com

---

## 📝 License

MIT License - see [LICENSE](https://github.com/EhsanAzish80/Auto-Translate-localizables/blob/main/LICENSE)

---

**Ready to get started?** → [Installation](Installation) → [Quick Start](Quick-Start)
