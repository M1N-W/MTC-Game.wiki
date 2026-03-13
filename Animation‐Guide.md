# 🎨 Animation & Position Editing Guide

เมื่อต้องแก้ animation ของตัวละครใดๆ:

# 🎨 ชี้จุดแก้ไข: Animation, ตำแหน่ง, ท่าถืออาวุธ ใน PlayerRenderer.js

## 📚 บทนำ

เวลาคุณอยากแก้เรื่อง:
- ❓ **Animation** — การเคลื่อนไหว (การเดิน, การวิ่ง, การยิง, การเจ็บ)
- ❓ **Position** — ตำแหน่งตัวละคร/อาวุธ บนจอ
- ❓ **Weapon pose** — ท่าถืออาวุธ (ยิง, วางให้)

ต้องรู้ว่า **ไฟล์ไหน** ที่ต้องแก้ และ **บรรทัดไหน**

---

## 🎯 คำตอบสั้น ๆ

| สิ่งที่ต้องแก้ | ไฟล์ | ชื่อ function | ตำแหน่ง |
|-------------|-----|-----------------|--------|
| **Animation** (moveT, bob, stretch, etc) | `PlayerRenderer.js` | `_getLimbParams()` | L.444-522 |
| **Kao body position** | `PlayerRenderer.js` | `_drawKao()` | L.610-800+ |
| **Kao weapon pose** | `PlayerRenderer.js` | `_drawKao()` (LAYER 4) | L.750-800 |
| **Kao body layers** | `PlayerRenderer.js` | `_drawKao()` (LAYER 0-3) | L.700-750 |
| **Animation state** (dash, hurt, etc) | `KaoPlayer.js` | `entity._anim` object | Constructor + update() |

---

## 🔍 ส่วนที่ 1: Animation Parameters — `_getLimbParams()`

### 📍 ที่ไหน?
**File:** `PlayerRenderer.js`  
**Function:** `static _getLimbParams(entity, now, speedCap = 180)`  
**บรรทัด:** L.444-522

### 🎬 มันคำนวณอะไร?

```javascript
// บรรทัด 444-522
static _getLimbParams(entity, now, speedCap = 180) {
    // ─────────────────────────────────────────────────
    // 1. moveT — ความเร็วในการเดิน (0 = ยืน, 1 = วิ่งเต็มที่)
    // ─────────────────────────────────────────────────
    const A = entity._anim ?? {};
    const spd = Math.hypot(entity.vx ?? 0, entity.vy ?? 0);
    const rawMoveT = Math.min(1, spd / speedCap);
    const moveT = A.smoothMoveT !== undefined 
        ? Math.min(1, A.smoothMoveT * (speedCap / 180)) 
        : rawMoveT;
    // ▼ ใช้ moveT สำหรับ:
    //   - Bob (ขึ้นลง)
    //   - Stretch (ยืดหดตัว)
    //   - Run lean (เอนตัว)
    //   - Foot swing (ปีกขา)

    // ─────────────────────────────────────────────────
    // 2. bob — ขึ้นลงตามจังหวะการเดิน
    // ─────────────────────────────────────────────────
    const bob = Math.sin(entity.walkCycle ?? 0);
    // ▼ ใช้ bob สำหรับ:
    //   - Body bounce
    //   - Shadow scale
    //   - Weapon bob

    // ─────────────────────────────────────────────────
    // 3. breathe — หายใจ (สำหรับ idle animation)
    // ─────────────────────────────────────────────────
    const breathe = Math.sin(now / 220);
    // ▼ ใช้ breathe สำหรับ:
    //   - Chest expansion
    //   - Slight body scale

    // ─────────────────────────────────────────────────
    // 4. stretchX / stretchY — ยืดหดตัว
    // ─────────────────────────────────────────────────
    const stretchX = 1 + breathe * 0.025 + moveT * bob * 0.09;
    const stretchY = 1 - breathe * 0.025 - moveT * Math.abs(bob) * 0.065;
    // ▼ ใช้ใน ctx.scale(stretchX, stretchY)
    // ▼ ปรับ 0.09 / 0.065 เพื่อเพิ่ม/ลด "squash-stretch"

    // ─────────────────────────────────────────────────
    // 5. shootLift / shootReach — ยกแขนขณะยิง
    // ─────────────────────────────────────────────────
    const sT = A.shootT ?? 0;  // 0→1 ขณะยิง
    const shootLift = sT * -8;   // px ขึ้น (ปลายลบ = ขึ้น)
    const shootReach = sT * 5;   // px ไปข้างหน้า
    // ▼ ปรับ -8 และ 5 เพื่อเปลี่ยนความสูง/ระยะของแขน

    // ─────────────────────────────────────────────────
    // 6. runLean — เอนตัวขณะวิ่ง (เรเดียน)
    // ─────────────────────────────────────────────────
    const runLean = moveT * 0.12;  // max ~6.9°
    // ▼ ปรับ 0.12 เพื่อเปลี่ยนมุมเอนตัว

    // ─────────────────────────────────────────────────
    // 7. dashStretchX — ยืดตัวขณะ dash
    // ─────────────────────────────────────────────────
    const dT = A.dashT ?? 0;  // 0→1 ขณะ dash
    const dashStretchX = 1 + dT * 0.18;  // ยืดแนวนอน
    // ▼ ปรับ 0.18 เพื่อเปลี่ยนการยืด

    // ─────────────────────────────────────────────────
    // 8. hurtPushX / hurtPushY — นำตัวหลังโดนดา
    // ─────────────────────────────────────────────────
    const hT = A.hurtT ?? 0;  // 0→1 ขณะโดนดา
    const aimAngle = A.smoothAngle ?? (entity.angle ?? 0);
    const hurtPushX = -Math.cos(aimAngle) * hT * 6;
    const hurtPushY = -Math.sin(aimAngle) * hT * 6;
    // ▼ ปรับ 6 เพื่อเปลี่ยนความยาวการดึงตัวหลัง

    return {
        moveT, bob, breathe,
        stretchX, stretchY,
        bobOffsetY,
        shootLift, shootReach,
        hurtPushX, hurtPushY,
        runLean,
        dashStretchX,
        animState: A.state ?? "idle",
        shadowScaleX, shadowScaleY, shadowAlphaMod,
        footL, footR,
    };
}
```

### 🔧 ใช้ยังไง?

```javascript
// ในทุก _draw function (Kao, Auto, Poom, Pat):
const limb = PlayerRenderer._getLimbParams(entity, now, 180);

// แล้วจึงเรียกใช้ค่าเหล่านี้:
ctx.scale(limb.stretchX, limb.stretchY);  // ← ยืดหด
ctx.translate(limb.hurtPushX, limb.hurtPushY);  // ← นำตัวหลังโดนดา
ctx.rotate(limb.runLean);  // ← เอนตัววิ่ง
```

### ✏️ เวลาแก้ Animation

**ถ้าคุณต้องการ:**
- เพิ่ม/ลด bounce ขณะเดิน → แก้ `bob * 0.09` (L.457)
- เปลี่ยนความสูงแขนขณะยิง → แก้ `shootLift = sT * -8` (L.462)
- เพิ่มมุมเอนตัวขณะวิ่ง → แก้ `moveT * 0.12` (L.476)

**ขั้นตอน:**
1. หา `_getLimbParams()` บรรทัด 444
2. ปรับค่า (numbers ที่เป็น multiplier)
3. Test ในเกม

---

## 🎯 ส่วนที่ 2: ตำแหน่งตัวละคร — `_drawKao()`

### 📍 ที่ไหน?
**File:** `PlayerRenderer.js`  
**Function:** `static _drawKao(entity, ctx)`  
**บรรทัด:** L.610-850+

### 🏗️ โครงสร้าง _drawKao()

```
_drawKao() ทำงานแบบ "LAYERS":

┌─────────────────────────────────────────┐
│ LAYER 0: Background effects              │
│ (Weapon Master aura, sniper laser, etc) │
│ บรรทัด: 617-667                         │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│ LAYER 1: Body setup & transform          │
│ (ctx.save, translate, rotate, scale)    │
│ บรรทัด: 700-730                         │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│ LAYER 2: Body parts                      │
│ (Head, torso, limbs — circles/rects)    │
│ บรรทัด: 730-760                         │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│ LAYER 3: Weapon positioning              │
│ (ปืน, ม้วนอาวุธ)                        │
│ บรรทัด: 760-800                         │
└─────────────────────────────────────────┘
         ↓
┌─────────────────────────────────────────┐
│ LAYER 4: Restore & post-effects          │
│ (ctx.restore, effects)                  │
│ บรรทัด: 800-830                         │
└─────────────────────────────────────────┘
```

### 🔍 ดูแต่ละ LAYER

#### LAYER 1: Body Transform (บรรทัด 700-730)
```javascript
// บรรทัด 700-730
ctx.save();  // ← save canvas state ก่อน
ctx.translate(screen.x, screen.y);  // ← ย้ายไปตำแหน่งตัวละคร
ctx.rotate(angle);  // ← หมุนให้หน้าไปหา mouse
ctx.scale(limb.stretchX, limb.stretchY);  // ← ยืดหดตัว
ctx.translate(limb.hurtPushX, limb.hurtPushY);  // ← นำหลังโดนดา
ctx.rotate(limb.runLean);  // ← เอนตัววิ่ง
```

**หากต้องแก้ตำแหน่งตัวละครทั้งหมด:**
- แก้ `ctx.translate(screen.x, screen.y)` ← ตำแหน่งศูนย์กลาง
- หากต้องยกตัวขึ้น: `ctx.translate(screen.x, screen.y - 10)`

#### LAYER 2: Body Parts (บรรทัด 730-760)
```javascript
// ตัวอย่าง: วาดตัว (simplified)
ctx.beginPath();
ctx.arc(0, 0, entity.radius, 0, Math.PI * 2);  // ← ตัว (radius ปกติ 20px)
ctx.fillStyle = "#1a1a2e";  // ← สี
ctx.fill();

// วาดหัว (ตำแหน่งเขื่อ)
ctx.beginPath();
ctx.arc(
    0,                           // ← x relative (ศูนย์กลาง)
    -entity.radius * 0.7,       // ← y relative (ขึ้น)
    entity.radius * 0.5,        // ← ขนาดหัว
    0, Math.PI * 2
);
ctx.fill();
```

**หากต้องแก้ตำแหน่งส่วนต่าง ๆ ของตัว:**
- **หัว**: ปรับ `0, -entity.radius * 0.7` ← y offset (ลบ = ขึ้น)
- **แขน**: ปรับ coordinates ของแขน
- **ขา**: ปรับ coordinates ของขา

#### LAYER 3: Weapon (บรรทัด 760-800)
```javascript
// ตัวอย่าง: วาดปืน
const aimAngle = Math.atan2(
    window.mouse.wy - entity.y,
    window.mouse.wx - entity.x
);

ctx.save();  // save อีกครั้งสำหรับ weapon
ctx.rotate(aimAngle);  // ← หมุนปืนไปยัง mouse
ctx.translate(28, 0);  // ← ตำแหน่งปืน (28px ไปข้างหน้า)

// วาดปืน
ctx.beginPath();
ctx.rect(-2, -4, 20, 8);  // ← ลำกล้อง
ctx.fillStyle = "#3b82f6";  // ← สี
ctx.fill();

ctx.restore();
```

**หากต้องแก้ท่าถืออาวุธ:**
- `ctx.translate(28, 0)` ← 28 = ระยะห่างจากตัว, 0 = ขึ้นลง
- `ctx.rect(-2, -4, 20, 8)` ← ขนาด/ตำแหน่งลำกล้อง

---

## 💡 ตัวอย่าง: แก้ตำแหน่งหัว Kao

**ปัญหา:** หัว Kao อยู่ต่ำเกินไป

**วิธีแก้:**
1. เปิด `PlayerRenderer.js` → หา `_drawKao()` (L.610)
2. ค้นหา "head" หรือ "arc" ที่วาดหัว
3. ปรับ y offset:
   ```javascript
   // ❌ เก่า
   ctx.arc(0, -entity.radius * 0.7, entity.radius * 0.5, 0, Math.PI * 2);
   
   // ✅ ใหม่ (ยกขึ้น)
   ctx.arc(0, -entity.radius * 0.9, entity.radius * 0.5, 0, Math.PI * 2);
   ```

---

## 📝 ส่วนที่ 3: Animation State — `entity._anim`

### 📍 ที่ไหน?
**File:** `KaoPlayer.js`  
**Object:** `entity._anim`  
**บรรทัด:** ตั้งค่าในหลาย ๆ ที่

### 🔧 `_anim` Object มีอะไรบ้าง?

```javascript
// KaoPlayer.js โดยปกติจะตั้ง:
entity._anim = {
    state: "idle",           // idle, walking, dashing, hurt
    moveT: 0,               // 0→1 (ใช้ใน _getLimbParams)
    smoothMoveT: 0,         // lerp version
    shootT: 0,              // 0→1 ขณะยิง (arm lift)
    hurtT: 0,               // 0→1 ขณะโดนดา (flinch)
    dashT: 0,               // 0→1 ขณะ dash (stretch)
    angle: 0,               // ทิศทางหน้า (radians)
    smoothAngle: 0,         // lerp version
    ...
};
```

### ✏️ เวลาแก้ Animation State

**ถ้าต้องเพิ่ม animation ใหม่:**
1. เพิ่ม property ใน `entity._anim`
   ```javascript
   entity._anim.spinT = 0;  // 0→1 การหมุน
   ```

2. อัปเดตในฟังก์ชัน update() ของ KaoPlayer
   ```javascript
   if (someCondition) {
       entity._anim.spinT = Math.min(1, entity._anim.spinT + dt / 0.3);
   } else {
       entity._anim.spinT = Math.max(0, entity._anim.spinT - dt / 0.5);
   }
   ```

3. ใช้ใน PlayerRenderer
   ```javascript
   const spinT = entity._anim.spinT ?? 0;
   ctx.rotate(spinT * Math.PI * 2);  // หมุน 360°
   ```

---

## 📋 สรุป: เวลาแก้อะไร ให้ไปตรงไหน

| ต้องแก้ | ไฟล์ | Function | บรรทัด | ตัวอย่าง |
|--------|-----|---------|--------|---------|
| **Bounce ขณะเดิน** | PlayerRenderer.js | `_getLimbParams()` | 457 | `moveT * bob * 0.09` |
| **ความสูงแขน** | PlayerRenderer.js | `_getLimbParams()` | 462 | `shootLift = sT * -8` |
| **เอนตัววิ่ง** | PlayerRenderer.js | `_getLimbParams()` | 476 | `moveT * 0.12` |
| **ตำแหน่งหัว** | PlayerRenderer.js | `_drawKao()` LAYER2 | ~735 | `arc(0, -entity.radius * X, ...)` |
| **ตำแหน่งปืน** | PlayerRenderer.js | `_drawKao()` LAYER3 | ~775 | `translate(X, Y)` |
| **ท่าเก้บปืน** | PlayerRenderer.js | `_drawKao()` LAYER3 | ~775 | `rotate(angle)` |
| **Animation state** | KaoPlayer.js | update() / constructor | ~300-600 | `entity._anim.newProperty = ...` |

---

## 🚀 Workflow เมื่อต้องแก้ไข

```
1. บอกปัญหา:
   "หัวของ Kao ต่ำเกินไป"

2. ผมถามกลับ:
   "ช่วยบอก — มันต่ำขนาดไหน? ขึ้นขึ้นมัน ~20px?"
   "อยากให้เปลี่ยน animation แรก ๆ หรือหลังจากเปลี่ยนท่าต่าง ๆ?"

3. ผมให้ fix:
   "เปิด PlayerRenderer.js → หา _drawKao() → บรรทัด 735 → ปรับ
    ctx.arc(0, -entity.radius * 0.7, ...) 
    เป็น
    ctx.arc(0, -entity.radius * 0.85, ...)"

4. คุณลอง:
   - เปลี่ยน code
   - Test ในเกม
   - บอกผลลัพธ์

5. ปรับจนได้ประมาณ ✓
```

---

## 💬 คำแนะนำ

**เวลาคุณต้องแก้ animation/position:**

✅ **ดีที่สุด:**
```
"หัวของ Kao อยู่ต่ำเกินไป ขึ้นอีก ~15px ได้ไหม?
 ตอนนี้หัวสัมพันธ์กับตัวแบบ -0.7 × radius"
```

❌ **อาจเบลอ:**
```
"ยายหัวให้ดีขึ้น"
```

✅ **ปานกลาง:**
```
"ส่วน head positioning ใน _drawKao() ที่วาดหัว ลองยกขึ้น"
```

---

## 🎯 ข้อมูลเพิ่มเติม

- **Canvas coordinate system**: 
  - `ctx.translate(x, y)` = ย้ายศูนย์กลาง
  - ลบ y = ขึ้น / บวก y = ลง
  
- **Animation timing**:
  - `dt` = เวลาที่ผ่านไปในวินาที (~0.016 ที่ 60fps)
  - `0.3 / dt` = เวลา 0.3 วินาทีให้ value โต 0→1

- **Transform order**:
  ```
  ctx.save()
  ctx.translate() ← position
  ctx.rotate()    ← facing direction
  ctx.scale()     ← squash/stretch
  [วาดบอดี]
  ctx.restore()
  ```