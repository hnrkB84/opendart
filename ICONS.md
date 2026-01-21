# PWA Icon Setup

The `manifest.json` requires PNG icons. You can generate them from the `icon.svg` file.

## Quick Setup

### Option 1: Use Online Tool (Easiest)
1. Go to https://realfavicongenerator.net/
2. Upload `icon.svg`
3. Generate all icons
4. Download and extract to project root

### Option 2: Use ImageMagick (Command Line)
```bash
# Install ImageMagick first
# macOS: brew install imagemagick
# Ubuntu: sudo apt-get install imagemagick

# Generate 192x192
convert icon.svg -resize 192x192 icon-192.png

# Generate 512x512
convert icon.svg -resize 512x512 icon-512.png
```

### Option 3: Use Online SVG to PNG Converter
1. Go to https://cloudconvert.com/svg-to-png
2. Upload `icon.svg`
3. Set dimensions to 192x192 and 512x512
4. Download both files

### Option 4: Skip Icons (Testing Only)
For testing, you can temporarily remove the `icons` array from `manifest.json`:

```json
{
  "name": "OpenDart - 501 Scorer",
  "short_name": "OpenDart",
  "start_url": "/",
  "display": "fullscreen",
  "orientation": "landscape",
  "background_color": "#252932",
  "theme_color": "#e89b3c"
}
```

## Files Needed

- `icon-192.png` - 192x192 pixels
- `icon-512.png` - 512x512 pixels
- (Optional) `screenshot-landscape.png` - 1280x720 pixels showing the app

## Testing

After adding icons:
1. Deploy to GitHub Pages
2. Open on mobile device
3. Look for "Add to Home Screen" prompt
4. Install and test fullscreen mode
