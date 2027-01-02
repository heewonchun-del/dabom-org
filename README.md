# dabom.org (GitHub Pages)

Public site for **The Dabom Project**: **Dabom** (AI daily-life assistant) first, then **Danol** (accessible games).

## Downloads (GitHub Releases)

Large installers are **not** stored in this git tree. Links on the page point to Releases:

| Product | Release tag | Assets |
|--------|-------------|--------|
| Dabom 3.3.2 | `dabom-v3.3.2` | `Dabom_Setup_Full.exe` (optional `OllamaSetup.exe` from `dabom-v3.1.6`, same folder) |
| Matheon 4.7.0 | `matheon-v4.7.0` | `Matheon_Setup_Full.exe` (optional `OllamaSetup.exe` from `dabom-v3.1.6`) |
| Sonada 1.7.3 | `sonada-v1.7.3` | `Sonada_Setup_Full.exe` (optional `sf2.zip` from `sonada-v1.5.0`) |
| Vidiana 1.3.3 | `vidiana-v1.3.3` | `vidiana_full.exe` |
| DBCast 3.6.7 | `dbcast-v3.6.7` | `DBCast_Setup.exe` |
| DBPlayer 1.0.3 | `dbplayer-v1.0.3` | `DBPlayer_Setup.exe` |
| DBMail 2.4.2 | `dbmail-v2.4.2` | `DBMail_Setup.exe` |
| Danol 1.4.2 | `danol-v1.4.2` | `danol_setup_full.zip` (exe + Ollama) |

Dabom Full + Ollama cannot be one zip (over GitHub’s ~2 GB per-file limit), so they are separate downloads.

## Language support

`index.html` ships **9 languages**: `ar`, `de`, `en`, `es`, `fr`, `ja`, `ko`, `ru`, `zh`.

Detection order:

1. `?lang=` query parameter  
2. `localStorage` key `dabom-lang`  
3. Browser `navigator.languages` / `navigator.language`  
4. Otherwise **English**, and a chooser banner asks the visitor to pick a supported language  

### Other languages (screen-reader friendly)

Section **Other languages** (`#translate`): choose a target language from a labeled list, then activate **Open Google Translate**.  
Same-window navigation to Google Translate of the English page (`?lang=en`). No mouse-only widget.

Rebuild after editing strings:

```bat
python add_mt_strings.py
python build_index.py
```

Sources: `i18n_base.json` (en, ko, de — hand-written), `i18n_extra.json` (es, fr, ja, ru, zh, ar), `mt_targets.json`.
