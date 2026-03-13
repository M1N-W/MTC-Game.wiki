# ❓ Frequently Asked Questions

## For Developers

### Q: ทำไม animation ผิด?
A: Check 3 files:
1. PlayerRenderer.js → _getLimbParams()
2. PlayerRenderer.js → _draw [Char]()
3. [Char]Player.js → update()

See [Animation Guide](https://github.com/[username]/MTC-Game/wiki/Animation-Guide)

### Q: ต้องแก้ config ตรงไหน?
A: `js/config.js` → `BALANCE.characters.[charId]`

### Q: Constructor vs Instance คืออะไร?
A: See [Prompt Memory](https://github.com/[username]/MTC-Game/wiki/Prompt-Memory) → Constructor vs Instance Pattern section

---

## For AI Users

### Q: ฉันเป็น AI ตัวใหม่ ต้องอ่านอะไร?
A: Read in this order:
1. [Prompt Memory](https://github.com/[username]/MTC-Game/wiki/Prompt-Memory) (5 min)
2. [Project Overview](https://github.com/[username]/MTC-Game/wiki/Project-Overview) (10 min)
3. [Animation Guide](https://github.com/[username]/MTC-Game/wiki/Animation-Guide) (5 min)
4. [Known Issues](https://github.com/[username]/MTC-Game/wiki/Known-Issues) (skim)

Then ask how to help!

### Q: ที่ไหนเก็บ Prompt Memory?
A: [Prompt Memory Wiki Page](https://github.com/[username]/MTC-Game/wiki/Prompt-Memory)

### Q: ต้อง copy-paste ใน PROJECT_OVERVIEW.md ไหม?
A: No! Read from wiki instead. It's updated automatically.