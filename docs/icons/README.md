# PWA Icons

## Current Status
Placeholder SVG icon created. PNG conversion pending.

## To generate PNG icons:

### Option 1: Using ImageMagick (if installed)
```bash
magick icon.svg -resize 192x192 icon-192.png
magick icon.svg -resize 512x512 icon-512.png
```

### Option 2: Using Inkscape (if installed)
```bash
inkscape icon.svg --export-filename=icon-192.png --export-width=192 --export-height=192
inkscape icon.svg --export-filename=icon-512.png --export-width=512 --export-height=512
```

### Option 3: Using online converter
1. Go to https://cloudconvert.com/svg-to-png
2. Upload icon.svg
3. Convert to 192x192 and 512x512 sizes
4. Save as icon-192.png and icon-512.png

### Option 4: Using Node.js with sharp
```bash
npm install -D sharp
node -e "const sharp = require('sharp'); sharp('icon.svg').resize(192, 192).png().toFile('icon-192.png'); sharp('icon.svg').resize(512, 512).png().toFile('icon-512.png');"
```

## Design Notes
- Background: #09090b (matches dark theme)
- Icon: Chat bubble with AI sparkle
- Text: "AC" for AiChatney
- Can be replaced with custom design later
