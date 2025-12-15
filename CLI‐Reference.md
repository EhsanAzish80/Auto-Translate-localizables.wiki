# Command Line Reference

## Synopsis

```bash
python3 translate_xliff.py [OPTIONS]
```

## Options

### `-w, --workspace PATH`

Specify the workspace directory containing `.xcloc` folders.

**Default**: Current directory

**Example**:
```bash
python3 translate_xliff.py --workspace ~/Projects/MyApp/localization
```

### `-d, --dry-run`

Preview mode - shows what would be translated without making any changes.

**Example**:
```bash
python3 translate_xliff.py --dry-run
```

### `-s, --skip LANGUAGES`

Languages to skip during translation.

**Default**: `en ar` (English and Arabic)

**Example**:
```bash
python3 translate_xliff.py --skip en es ar zh-Hans
```

### `-o, --only LANGUAGES`

Translate only the specified languages.

**Example**: 
```bash
python3 translate_xliff.py --only de fr ja ko zh-Hans
```

## Examples

### Translate All Languages Except English

```bash
python3 translate_xliff.py --skip en
```

### Translate Only German and French

```bash
python3 translate_xliff.py --only de fr
```

### Dry Run for Specific Workspace

```bash
python3 translate_xliff.py --workspace /path/to/workspace --dry-run
```

### Translate European Languages Only

```bash
python3 translate_xliff.py --only de fr it es pt nl sv da no fi
```

### Skip Already Supported Languages

```bash
python3 translate_xliff.py --skip en es fr de ja ko zh-Hans
```

## Exit Codes

- `0` - Success
- `1` - Error (missing files, invalid XLIFF, etc.)

## Output Format

The CLI provides detailed output including:
- Files being processed
- Translation status for each entry
- Summary statistics
- Any errors or warnings