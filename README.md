# World Press Photo Downloader

This is a Python script that scrapes and downloads high-resolution photo series from the World Press Photo (WPP) collection.

https://www.worldpressphoto.org/collection/photocontest/2026

## Features

- **Automatic metadata extraction**: Finds the author and series title to neatly prefix all downloaded image filenames (e.g. `Ever Andres Mercado Puentes - Two Ways to Look at a Field - 001.jpg`).
- **Concurrent downloads**: Uses multithreading to quickly check multiple URLs in a series and download them simultaneously.
- **Smart URL resolving**: Automatically attempts to fallback to HTML parsing if OpenGraph properties aren't set, and automatically fixes relative host paths.
- **Automatic directories**: Neatly exports to `outputs/<author slug>/`.

## Setup

First, make sure to install dependencies (if you haven't already):

```bash
pip install -r requirements.txt
```

## How to Use

1. Open `get_wpp_images.py` in your editor.
2. Replace the `TARGET_URL` variable at the bottom of the script with the URL of the photo series you want to download. You can use the main series URL or specifically one of the paginated URL endpoints.
3. Run the script:

```bash
python get_wpp_images.py
```

The script will automatically detect when it has reached the end of the image series and close gracefully.
