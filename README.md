# PlaylistMerge

<p align="center">
<a href="https://t10rin.github.io/PlaylistMerge/"><img src="https://img.shields.io/badge/PlaylistMerge-öffnen-blue?style=for-the-badge"></a>
</p>

Combine several playlist exports into one file. Works with CSV and M3U, for example from Metrolist. Your files stay in your browser and are never uploaded.

## How to use

1. Open the page ([t10rin.github.io/PlaylistMerge/](https://t10rin.github.io/PlaylistMerge/)) and add your playlist files, or drop them onto the page.
2. Choose whether duplicate songs should be removed.
3. Enter a file name and download the merged file.

## Good to know

- CSV files are merged with CSV files, M3U files with M3U files. There is no conversion between the two formats.
- Duplicates are detected by the song URL.
- The merged file keeps the order in which you added the files.
- All CSV files in one merge need the same columns. Files with different columns are skipped.
- Everything runs locally in your browser. There is no server and no tracking.

## Run it yourself

The whole tool is a single `index.html` file. Open it in a browser, or host it with GitHub Pages.

## Disclaimer

Not affiliated with Metrolist or YouTube Music.

## Vibecoded

This project was vibecoded with the help of AI. It works for the playlist exports it was tested with, but there are no guarantees. Keep a backup of your original files.
