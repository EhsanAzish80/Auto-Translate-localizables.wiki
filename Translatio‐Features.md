# Translation Features

## What Gets Translated

The tool only translates XLIFF entries that: 

1. ✅ Have **no** `<target>` element
2. ✅ Have an **empty** `<target>` element
3. ✅ Are marked with `state="needs-review-l10n"`

**Important**: Already translated entries are **never** overwritten.

## What Gets Preserved

### Placeholders

All iOS/macOS placeholder formats are preserved: 

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%@` | String | "Hello %@" |
| `%d` | Integer | "Count: %d" |
| `%lld` | Long long | "Size: %lld bytes" |
| `%f` | Float | "Price: %. 2f" |
| `%1$@` | Positional string | "%1$@ and %2$@" |
| `%1$d` | Positional integer | "Item %1$d of %2$d" |

### Units and Measurements

Common units are preserved:

- **Weight**: kg, lbs, g, oz
- **Volume**: ml, l, gal
- **Time**: min, sec, hr
- **Temperature**: °C, °F
- **Distance**: km, mi, m, ft

### Special Characters

- ✅ Emoji:  💧 🔥 ⭐
- ✅ Symbols:  °, ±, ×, ÷
- ✅ Currency: $, €, £, ¥

### Formatting

- ✅ **Punctuation**: Preserved at end of strings
- ✅ **Newlines**: `\n` characters maintained
- ✅ **Whitespace**: Leading/trailing spaces
- ✅ **Quotes**: Single and double quotes

## XLIFF Structure Validation

The tool ensures all translated files: 

1. Maintain valid XML structure
2. Keep proper XLIFF namespace declarations
3. Preserve file structure and hierarchy
4. Maintain translation unit IDs

## Translation Logic

### Example XLIFF Processing

**Before Translation:**
```xml
<trans-unit id="hello">
  <source>Hello %@! </source>
  <target state="needs-review-l10n"></target>
</trans-unit>
```

**After Translation (German):**
```xml
<trans-unit id="hello">
  <source>Hello %@!</source>
  <target>Hallo %@!</target>
</trans-unit>
```

### Smart Placeholder Handling

The tool intelligently: 
1. Extracts placeholders before translation
2. Translates the surrounding text
3. Reinserts placeholders in the correct positions
4. Verifies placeholder count matches source

### Edge Cases

**Multiple Placeholders:**
```
Source: "%1$@ has %2$d items"
German: "%1$@ hat %2$d Elemente"
```

**Mixed Content:**
```
Source: "Temperature: %.1f°C"
Japanese: "温度: %.1f°C"
```

## Quality Considerations

### What Works Well
- ✅ Short UI strings
- ✅ Common phrases
- ✅ Standard terminology

### What May Need Review
- ⚠️ Context-dependent strings
- ⚠️ Idioms and colloquialisms
- ⚠️ Brand names and proper nouns
- ⚠️ Technical jargon

### Best Practices

1. **Review all translations** before production use
2. **Test with native speakers** when possible
3. **Use translation memory** for consistency
4. **Provide context** in source strings when possible

## Limitations

- Translation quality depends on Google Translate
- Short strings may lack context
- Some languages may have grammatical issues with placeholders
- Plural forms are not automatically handled

## Future Enhancements

Planned features: 
- Translation memory/cache
- Custom placeholder patterns
- Translation quality scoring
- Support for other translation services (DeepL, Azure)