# Functional Specification: Game Scenes

## Overview
Implement Phaser scenes for the game: BootScene, MenuScene, LevelScenes (1-3), DeathScene, and LevelCompleteScene.

## Requirements

### 1. Scene Structure
Create the following scene classes in `src/scenes/`:

#### BootScene (`BootScene.js`)
- Preload all assets (SVG, audio, level data)
- Show loading progress bar
- After load: start MenuScene

#### MenuScene (`MenuScene.js`)
- Display game title: "Oppfinnerens Eventyr" (or similar)
- "Start Game" button → starts Level 1
- "Audio: On/Off" toggle
- Display total coins collected (if persistent)
- Play menu music

#### LevelScene (Base class or separate: `Level1Scene.js`, `Level2Scene.js`, `Level3Scene.js`)
- Accepts level configuration (from LevelData.js)
- Initialize:
  - Player
  - Platforms (from level data)
  - WaveManager
  - CoinManager
  - AudioManager
  - HUD
- Camera follows player
- Update all systems in `update()`
- Check win/lose conditions
- Start LevelCompleteScene when level finished
- Start DeathScene when player dies (0 lives)

#### DeathScene (`DeathScene.js`)
- Full-screen animation: Zombie eating brain
- SVG-based animation (or sequence of images)
- Text: "Hjernen din ble et festmåltid!" (Your brain became a feast!)
- Button: "Prøv igjen" (Try again) → restart current level
- Button: "Tilbake til meny" (Back to menu) → start MenuScene
- Play death music

#### LevelCompleteScene (`LevelCompleteScene.js`)
- Congratulations text
- Show coins collected in level
- Show total coins
- Button: "Neste nivå" (Next level) → start next level (if not last)
- Button: "Tilbake til meny" → start MenuScene
- Play level-complete music

### 2. Scene Communication
- Pass data between scenes using `scene.start(key, data)`
- Use Phaser registry for global data (total coins, audio preferences)
- Example: `this.scene.start('Level1', { coins: 0 })`

### 3. Scene Management
- Use `this.scene.start()` to switch scenes
- Use `this.scene.stop()` to stop current scene
- Use `this.scene.wake()` / `this.scene.sleep()` if needed
- Background music: Use global sound manager (not scene-specific) to avoid stopping

### 4. Level Configuration
Create `src/utils/LevelData.js` with level definitions:
```javascript
const levels = {
  'level1': {
    name: 'Fjellets fot',
    platforms: [...],
    zombieSpawns: [...],
    stoneWaves: [...],
    music: 'level1-music',
    ...
  },
  ...
};
```

### 5. HUD (Head-Up Display)
Create HUD in LevelScene (or separate scene rendered on top):
- Lives: ❤️❤️❤️
- Coins: 🪙 X
- Wave info: "Wave 3/5" and "Zombies: 1/2"
- Level name/indicator

## Acceptance Criteria
- [ ] All scenes created and functional
- [ ] Scene transitions work correctly
- [ ] BootScene loads all assets
- [ ] MenuScene displays correctly with buttons
- [ ] LevelScenes load correct level data
- [ ] DeathScene shows full-screen animation
- [ ] LevelCompleteScene shows level results
- [ ] HUD displays all required info
- [ ] Scene communication works (data passing)

## Dependencies
- Spec: 01-project-setup.md, 02-svg-assets.md, 03-player.md, 04-physics-platforms.md, 05-zombies.md, 06-stones.md, 07-wave-manager.md, 08-coin-system.md, 09-audio-system.md

## Created
2026-04-28
