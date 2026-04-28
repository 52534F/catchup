# Functional Specification: Death Animation

## Overview
Implement the full-screen death animation showing a zombie feasting on the player's brain when the player runs out of lives.

## Requirements

### 1. DeathScene Content
The DeathScene displays:
- Full-screen background (dark, bloody, or game-over themed)
- Animation: Zombie eating brain
- Text: "Hjernen din ble et festmåltid!" (Your brain became a feast!)
- Final stats: Coins collected in level, total coins
- Buttons:
  - "Prøv igjen" (Try again) → restart current level
  - "Tilbake til meny" (Back to menu) → return to MenuScene

### 2. Brain-Eating Animation
Create a full-screen animation using one of these methods:

**Option A: SVG Animation (Recommended)**
- Create a large SVG showing zombie and brain
- Use SVG animations (`<animate>`, `<animateTransform>`)
- Or use Phaser tweens to animate SVG elements

**Option B: Sprite Sheet Animation**
- Create sprite sheet of zombie eating animation
- Use Phaser's animation system to play it full-screen

**Option C: Static Image + Text**
- Show a static gruesome image
- Use text animations (Phaser tweens) for dramatic effect

### 3. Animation Sequence
1. Player dies (lives = 0)
2. Fade to black (0.5 seconds)
3. Show DeathScene with animation
4. Play death music (`death-music.mp3`)
5. After animation: Show buttons for retry/menu

### 4. Sound Effects
- Play `death.wav` when player dies
- Play `zombie-eat.wav` during brain-eating animation
- Play `death-music.mp3` as background music in DeathScene

### 5. Implementation in DeathScene
```javascript
class DeathScene extends Phaser.Scene {
  create(data) {
    // Full-screen dark background
    this.add.rectangle(400, 300, 800, 600, 0x000000, 0.8);
    
    // Zombie eating brain animation
    this.zombie = this.add.sprite(400, 300, 'zombie-brain-eat');
    this.zombie.play('eat-brain-anim');
    
    // Text
    this.add.text(400, 100, 'Hjernen din ble et festmåltid!', {
      fontSize: '32px',
      fill: '#ff0000',
      align: 'center'
    }).setOrigin(0.5);
    
    // Buttons
    this.createButtons();
    
    // Play music
    this.music = this.sound.add('death-music', { loop: true });
    this.music.play();
  }
}
```

### 6. Restart Level
When "Prøv igjen" is clicked:
- Stop DeathScene music
- Restart the level: `this.scene.start('Level' + levelNumber, { ... });`

## Acceptance Criteria
- [ ] DeathScene displays full-screen
- [ ] Brain-eating animation plays (SVG, sprite, or static)
- [ ] Text displays correctly
- [ ] Sound effects and music play
- [ ] Buttons work (retry, menu)
- [ ] Stats displayed (coins, etc.)
- [ ] Animation feels gruesome and fits the game theme

## Dependencies
- Spec: 02-svg-assets.md, 09-audio-system.md, 10-scenes.md, 03-player.md

## Created
2026-04-28
