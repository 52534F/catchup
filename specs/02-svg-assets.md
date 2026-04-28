# Functional Specification: SVG Assets Generation

## Overview
Create detailed SVG assets programmatically using JavaScript. Assets are generated via `SVGGenerator.js` and loaded into Phaser textures.

## Requirements

### 1. SVG Generator Module
Create `src/utils/SVGGenerator.js` with functions to generate SVG strings for all game assets.

### 2. Player SVG (Detailed)
- Character: Inventor (Petter Smart-style)
- Details required:
  - Hat (scientist/inventor style)
  - Glasses
  - Vest/jacket
  - Backpack with inventor tools
  - Walking animation frames (minimum 2 frames)
- SVG: Use `<path>`, `<circle>`, `<rect>`, gradients for details
- Size: 32x48 pixels (scalable via SVG viewBox)

### 3. Zombie SVG (Detailed)
- Details required:
  - Rotten clothes with tears
  - Outstretched arms
  - Bloody details
  - Walking animation (2+ frames)
- SVG: Use appropriate colors (#556b2f greenish skin, tattered clothes)
- Size: 32x48 pixels

### 4. Monster SVG (Detailed)
- For castle/interior areas
- Details required:
  - Spikes/horns
  - Glowing red eyes
  - Slimy textures (use SVG filters)
  - Scary appearance
- Size: 48x64 pixels

### 5. Stone SVG (Detailed)
- Rolling/falling stones
- Details required:
  - Stone texture (use SVG patterns or noise filters)
  - Moss/rimer details
  - Irregular shape (not perfect circle)
- Size: 24x24 to 48x48 pixels (varied)

### 6. Spike Wall SVG (Detailed)
- Metal wall with sharp spikes
- Details required:
  - Metal texture (gradients)
  - Sharp spikes along one edge
  - Bloody details on spikes
- Size: 32x200 pixels (tall wall)

### 7. Coin SVG
- Gold coin with shimmer effect
- Details: Use gradients, possibly simple animation hint
- Size: 16x16 pixels

### 8. Platform/Ground SVG
- Mountain/ground texture
- Details: Stone texture, snow on peaks
- Size: 64x32 pixels (tileable)

### 9. Castle SVG
- Palace/castle for level decoration
- Details: Towers, windows, gates, stone texture
- Size: 128x128 pixels (or larger)

### 10. Loading SVGs into Phaser
- In `BootScene.preload()`, generate SVG strings
- Convert to Blob/ObjectURL
- Load with `this.load.svg(key, url)`

## Acceptance Criteria
- [ ] `SVGGenerator.js` created with all generation functions
- [ ] All SVG assets generate without errors
- [ ] Assets load into Phaser textures successfully
- [ ] Visual quality: Detailed enough to match game style
- [ ] Animation frames work (for player and zombie)

## Dependencies
- Spec: 01-project-setup.md

## Created
2026-04-28
