# TwoTone Cleaner

A TwoTone Creative internal tool that removes hidden metadata (EXIF, GPS, XMP, IPTC, C2PA Content Credentials, AI-generator tags) from images and videos, and checks files before and after cleaning. Everything runs in the visitor's browser. No file is ever uploaded.

**Live page:** https://jamestwotone.github.io/twotone-cleaner/

## What's in this repository

| File | What it is |
|---|---|
| `index.html` | The whole app in one file. GitHub Pages serves this as the live page. |
| `wordpress-embed-code.html` | The code to paste into a WordPress **Custom HTML** block. It shows the live page inside your site and sizes it automatically. |
| `README.md` | This page. |

## Putting it on WordPress

1. Open `wordpress-embed-code.html` above and click the **Copy raw file** button (two overlapping squares, top right of the file).
2. In WordPress, add a **Custom HTML** block to your page and paste.
3. Save. The page's own password protects it on your site.

## Updating it

Replace `index.html` with a new version. GitHub Pages republishes it within a minute or two, and the WordPress page picks up the change automatically. Nothing to re-paste.

## Notes

- This repository is public, which GitHub requires for free Pages hosting. The page contains no data, and it tells search engines not to index it.
- Not supported: pixel watermarks (SynthID), TIFF/RAW/BMP/SVG/PDF, WebM/MKV/AVI, fragmented MP4.
