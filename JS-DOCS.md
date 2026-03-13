"File Header Documentation" หรือ "Module-level JSDoc" — โปรเจกต์นี้ใช้ style แบบ ASCII art table + section index ซึ่งออกแบบมาเพื่อ AI navigation โดยเฉพาะ (ให้ grep ได้จาก line number แทนการอ่านทั้งไฟล์)
เป็น pattern ที่รวม 3 อย่างไว้ด้วยกัน:
JSDoc block (/** ... */) — standard JS documentation format
Table of Contents with line numbers — ให้ AI grep ได้ตรงจุดโดยไม่ต้องอ่านทั้งไฟล์
Architecture notes + ⚠️ pitfall warnings — บอก cross-file dependency ที่ไม่เห็นจากโค้ดอย่างเดียว
AI สามารถ grep -n "L\." แล้วเปิดตรง line ที่ต้องการได้เลย