# Functional Specification: Project Setup and Configuration

## Overview
Set up the basic project structure with Phaser.js 3.90.0, create necessary directories, and configure the game.

## Requirements

### 1. Package Configuration
- Update `package.json` to include Phaser.js as a dependency
- Add dev scripts for development server
- Keep existing test scripts intact

### 2. Directory Structure
Create the following directory structure:
```
catchup/
├── index.html
├── package.json (updated)
├── assets/
│   ├── svg/
│   ├── audio/
│   └── tilemaps/
├── src/
│   ├── main.js
│   ├── scenes/
│   ├── entities/
│   ├── systems/
│   └── utils/
├── specs/ (already exists)
├── BACKLOG.md
├── CHANGELOG.md
└── tests/ (existing)
```

### 3. HTML Entry Point
- Create `index.html` with:
  - Canvas container with id `game-container`
  - Script tag loading Phaser from node_modules or CDN
  - Viewport meta tag for responsive design

### 4. Phaser Configuration
- Create `src/main.js` with Phaser game config:
  - Type: Phaser.AUTO
  - Dimensions: 800x600
  - Background color: `#2d3436`
  - Physics: Arcade with gravity {y: 300}
  - Scene array (to be populated later)

### 5. Dependencies Installation
- Run `npm install phaser` to install Phaser.js
- Verify installation

## Acceptance Criteria
- [ ] `package.json` updated with Phaser dependency
- [ ] All directories created
- [ ] `index.html` loads without errors
- [ ] Phaser game initializes without errors
- [ ] Development workflow functional

## Dependencies
None

## Created
2026-04-28
