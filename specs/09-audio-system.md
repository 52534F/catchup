# Functional Specification: Audio System

## Overview
Implement audio for the game: background music, sound effects, and audio management. Use audio files downloaded from the internet (free sources) and document licenses in LICENSE.md.

## Requirements

### 1. Audio Files Needed
Download free audio files (from freesound.org, opengameart.org, or similar) and place in `assets/audio/`:

**Sound Effects:**
- `jump.wav` - Player jumps
- `coin.wav` - Coin collected (+1)
- `crush.wav` - When something is crushed (stone/zombie)
- `zombie-groan.wav` - Zombie idle sounds
- `zombie-eat.wav` - Zombie eating brain
- `zombie-die.wav` - Zombie dies
- `stone-roll.wav` - Stone rolling
- `stone-fall.wav` - Stone falling
- `stone-hit.wav` - Stone hits ground
- `death.wav` - Player dies
- `spike-wall.wav` - Spike wall appears/spawns
- `level-complete.wav` - Level completed
- `hurt.wav` - Player takes damage

**Music:**
- `menu-music.mp3` - Main menu background music
- `level1-music.mp3` - Level 1 music
- `level2-music.mp3` - Level 2 music
- `level3-music.mp3` - Level 3 music
- `death-music.mp3` - Death scene music

### 2. Audio Manager
Create `src/systems/AudioManager.js` to handle:
- Loading all audio assets
- Playing background music (loop)
- Playing sound effects (one-shot)
- Volume control (master, music, sfx)
- Mute/unmute

### 3. Phaser Audio Implementation
- Load audio in `BootScene.preload()`:
  ```javascript
  this.load.audio('jump', 'assets/audio/jump.wav');
  ```
- Play sounds:
  ```javascript
  this.sound.play('jump');
  ```
- Play music (looping):
  ```javascript
  this.music = this.sound.add('level1-music', { loop: true });
  this.music.play();
  ```

### 4. Sound Triggers
- **Player jumps** → play `jump.wav`
- **Coin earned** → play `coin.wav`
- **Zombie crushed** → play `crush.wav` + `zombie-die.wav`
- **Stone hits ground** → play `stone-hit.wav`
- **Player dies** → play `death.wav`, stop bg music
- **Level complete** → play `level-complete.wav`
- **Spike wall spawns** → play `spike-wall.wav`

### 5. LICENSE.md Update
Add section at bottom of LICENSE.md:
```markdown
## Audio Assets

### Background Music
- level1-music.mp3:
  - Source: [URL]
  - License: [License type, e.g., CC BY 3.0]
  - Author: [Author name]

### Sound Effects
- jump.wav:
  - Source: [URL]
  - License: [License type]
  - Author: [Author name]
...
```

### 6. Audio Constraints
- Use Web Audio API (Phaser default) with HTML5 Audio fallback
- Handle autoplay policy (some browsers require user gesture to start audio)
- Start music after first user interaction (click/tap)

## Acceptance Criteria
- [ ] All audio files downloaded and placed in `assets/audio/`
- [ ] Audio files load without errors
- [ ] Sound effects play at correct times
- [ ] Background music plays and loops correctly
- [ ] Volume control works
- [ ] LICENSE.md updated with all audio sources and licenses
- [ ] Audio works across scenes (music continues or stops as designed)

## Dependencies
- Spec: 01-project-setup.md

## Created
2026-04-28
