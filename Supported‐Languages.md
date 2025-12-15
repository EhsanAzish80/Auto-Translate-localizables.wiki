# Supported Languages

The Auto-Translate-localizables tool supports **100+ languages** through Google Translate integration. 

## Language Code Reference

### Major Languages

| Code | Language | Code | Language |
|------|----------|------|----------|
| ar | Arabic | ja | Japanese |
| bn | Bengali | ko | Korean |
| cs | Czech | nl | Dutch |
| da | Danish | pl | Polish |
| de | German | pt | Portuguese |
| el | Greek | pt-BR | Portuguese (Brazil) |
| en | English | ro | Romanian |
| es | Spanish | ru | Russian |
| fi | Finnish | sk | Slovak |
| fr | French | sv | Swedish |
| hi | Hindi | th | Thai |
| hu | Hungarian | tr | Turkish |
| id | Indonesian | uk | Ukrainian |
| it | Italian | vi | Vietnamese |
| zh-Hans | Chinese (Simplified) | zh-Hant | Chinese (Traditional) |

### Additional Supported Languages

- Afrikaans (af)
- Albanian (sq)
- Amharic (am)
- Armenian (hy)
- Azerbaijani (az)
- Basque (eu)
- Belarusian (be)
- Bosnian (bs)
- Bulgarian (bg)
- Catalan (ca)
- Cebuano (ceb)
- Chichewa (ny)
- Corsican (co)
- Croatian (hr)
- Esperanto (eo)
- Estonian (et)
- Filipino (fil)
- Frisian (fy)
- Galician (gl)
- Georgian (ka)
- Gujarati (gu)
- Haitian Creole (ht)
- Hausa (ha)
- Hawaiian (haw)
- Hebrew (he/iw)
- Hmong (hmn)
- Icelandic (is)
- Igbo (ig)
- Irish (ga)
- Javanese (jw)
- Kannada (kn)
- Kazakh (kk)
- Khmer (km)
- Kinyarwanda (rw)
- Kurdish (Kurmanji) (ku)
- Kyrgyz (ky)
- Lao (lo)
- Latin (la)
- Latvian (lv)
- Lithuanian (lt)
- Luxembourgish (lb)
- Macedonian (mk)
- Malagasy (mg)
- Malay (ms)
- Malayalam (ml)
- Maltese (mt)
- Maori (mi)
- Marathi (mr)
- Mongolian (mn)
- Myanmar (Burmese) (my)
- Nepali (ne)
- Norwegian (no)
- Odia (Oriya) (or)
- Pashto (ps)
- Persian (fa)
- Punjabi (pa)
- Samoan (sm)
- Scots Gaelic (gd)
- Serbian (sr)
- Sesotho (st)
- Shona (sn)
- Sindhi (sd)
- Sinhala (si)
- Slovenian (sl)
- Somali (so)
- Sundanese (su)
- Swahili (sw)
- Tajik (tg)
- Tamil (ta)
- Tatar (tt)
- Telugu (te)
- Turkmen (tk)
- Urdu (ur)
- Uyghur (ug)
- Uzbek (uz)
- Welsh (cy)
- Xhosa (xh)
- Yiddish (yi)
- Yoruba (yo)
- Zulu (zu)

## Using Language Codes

### In GUI

Language codes are automatically detected from your `.xcloc` folder names. 

### In CLI

Use the language code exactly as shown above: 

```bash
python3 translate_xliff.py --only de fr ja ko
```

## Xcode Language Code Mapping

The tool automatically maps between Google Translate codes and Xcode locale codes:

| Xcode Code | Google Translate Code |
|------------|-----------------------|
| zh-Hans | zh-CN |
| zh-Hant | zh-TW |
| pt-BR | pt |
| he | iw |

This mapping is handled automatically - you don't need to worry about it! 