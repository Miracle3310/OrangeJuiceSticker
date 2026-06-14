# 100% Orange Juice Sticker Downloader

A collection of tools and resources for downloading all emotes/stickers from the **100% Orange Juice** game wiki.

## Overview

This project provides:

- **Browser console script** (`download_console.js`) - Automatically download all emotes directly from your browser
- **Python URL list** (`all_emote_urls.py`) - Complete list of all emote URLs for programmatic access
- **Pre-downloaded stickers** (`OJ_stickers/`) - Ready-to-use collection of 861 emote images
- **Wiki page backup** (`emoji.html`) - Saved copy of the Emotes wiki page

## Files

| File | Description |
|------|-------------|
| `download_console.js` | Browser console script - paste into browser DevTools on the wiki page |
| `all_emote_urls.py` | Python dictionary containing all emote names and URLs |
| `OJ_stickers/` | Directory containing 861 downloaded emote PNG images |
| `100OJ_All_Stickers.zip` | Complete collection of all stickers in a single zip file |
| `emoji.html` | Backup of the Emotes wiki page |

## Usage

### Browser Console Method

1. Open https://orangejuice.wiki/wiki/Emotes in your browser
2. Open Developer Tools (F12)
3. Go to Console tab
4. Paste the contents of `download_console.js`
5. Press Enter to start downloading
6. The script will automatically save progress every 100 images

### Python URL List

Import the URLs in your Python project:

```python
from all_emote_urls import EMOTE_URLS

for name, url in EMOTE_URLS.items():
    print(f"Downloading {name}...")
```

## Stickers

The project includes 861 emotes from the following categories:

- **Default Emotes** (20) - Basic expressions like smile, angry, etc.
- **General Emotes** - Various game-related icons
- **Special Emotes** - Premium/limited emotes
- **Character Pose Emotes** - Character-specific emotes

## License

These emotes are property of Fruitbat Factory and Orange Juice Wiki. Use for personal purposes only.

## Sources

- [100% Orange Juice Wiki - Emotes](https://orangejuice.wiki/wiki/Emotes)
- [Orange Juice Wiki](https://orangejuice.wiki/)