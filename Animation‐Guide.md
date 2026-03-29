## 📁 Animation Files
 
| ประเภท | ไฟล์ | รายละเอียด |
|--------|------|-------------|
| Player | `js/entities/player.js` | อนิเมชั่นตัวละคร |
| Enemy | `js/entities/enemy.js` | อนิเมชั่นศัตรู |
| Boss | `js/entities/boss/*.js` | อนิเมชั่นบอส |
| Effects | `js/effects.js` | Particle, Orbital |
| UI | `js/ui.js` | HUD animations |
 
---
 
## 🎨 Sprite Animation Pattern
 
```javascript
/**
 * Animation state machine
 * @property {string} currentAnim - Current animation name
 * @property {number} frameIndex - Current frame (0-based)
 * @property {number} animTimer - Time accumulator
 */
 
class Entity {
  constructor() {
    this.currentAnim = 'idle';
    this.frameIndex = 0;
    this.animTimer = 0;
    this.animSpeed = 0.1; // seconds per frame
  }
  
  updateAnimation(dt) {
    this.animTimer += dt;
    
    if (this.animTimer >= this.animSpeed) {
      this.animTimer = 0;
      this.frameIndex = (this.frameIndex + 1) % this.getFrameCount();
    }
  }
  
  getFrameCount() {
    // Return frame count for current animation
    const animData = this.animations[this.currentAnim];
    return animData.frames.length;
  }
}