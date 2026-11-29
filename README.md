<!-- README.md -->

# Doughmination for Equicord

A dark Discord theme based on doughmination.gay. It uses the site's near-black palette, pink highlights, IBM Plex Sans, and fading header artwork.

## Install locally

1. In Equicord, open **Settings → Themes → Local Themes → Open Themes Folder**.
2. Copy `doughmination.theme.css` into that folder and enable **Doughmination**.
3. Select a dark appearance in **Settings → Appearance**.

## Host on GitHub

Publish this folder in your repository. Open `doughmination.theme.css` on GitHub, copy its **Raw** URL, and add it under **Equicord → Themes → Online Themes**.

The theme uses the website's backdrop by default. To serve the included copy from GitHub, open `assets/background.avif` in your repository, copy its **Raw** URL, and paste it into `--dough-artwork` in the stylesheet. Absolute URLs work with both local and online theme installs.

## Customize

Edit the variables near the top of the CSS. Set `--dough-artwork: none;` for a gradient-only background or change `--dough-artwork-height` to adjust how far the image extends. The theme uses a system sans-serif if the font cannot load.
