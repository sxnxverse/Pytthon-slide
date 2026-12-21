---
theme: apple-basic
title: Python Basic to AI
favicon: /logo.png
info: |
  เวิร์กชอปสอนเขียนโปรแกรม Python พื้นฐานสำหรับมือใหม่
  ไปจนถึงการใช้ Official LLM (ChatGPT, Gemini, Claude) ช่วยเขียนและต่อยอดโค้ด
colorSchema: light
transition: slide-left
mdc: true
fonts:
  sans: Noto Sans Thai
  mono: JetBrains Mono
layout: intro
---

<div class="flex items-center gap-3 mb-5">
  <img src="/logo.png" alt="IT-Technocom Logo" class="w-11 h-11 rounded-xl shadow-sm object-cover" />
  <span class="text-xl font-bold tracking-tight text-gray-800">IT-Technocom</span>
</div>

# Python Basic to AI

จากไม่เคยเขียนโค้ดเลย สู่การเขียน Python และใช้ AI ช่วยสร้างโปรแกรมจริง

<div class="pt-8 text-sm text-gray-500">
  เวิร์กชอป 4 รอบ · ตั้งแต่พื้นฐาน Python จนถึง OOP, File Handling &amp; AI<br>
  ผู้สอน: [ระบุชื่อผู้สอน] · วันที่: [ระบุวันที่]
</div>

---
layout: default
---

<span class="badge">รอบที่ 1 · Roadmap (3 ชั่วโมง)</span>

# เส้นทางการเรียนรู้ — รอบที่ 1

<div class="grid grid-cols-2 gap-3 mt-3">
  <div class="card">
    <div class="font-bold text-blue-600">Part 1 · เตรียมเครื่อง (25 นาที)</div>
    <div class="text-sm text-gray-600 mt-1">ทำไมต้อง Python, ติดตั้ง Python + VS Code, รันไฟล์ <code>.py</code> แรกใน Terminal</div>
  </div>
  <div class="card">
    <div class="font-bold text-blue-600">Part 2 · ตัวแปรและข้อมูล (30 นาที)</div>
    <div class="text-sm text-gray-600 mt-1"><code>print</code>, <code>input</code>, ตัวแปร, ชนิดข้อมูล, <code>f-string</code> + Quiz</div>
  </div>
  <div class="card">
    <div class="font-bold text-blue-600">Part 3 · ตัดสินใจและทำซ้ำ (30 นาที)</div>
    <div class="text-sm text-gray-600 mt-1">เงื่อนไข <code>if / elif / else</code> และลูป <code>for / while</code> + Quiz</div>
  </div>
  <div class="card">
    <div class="font-bold text-blue-600">Part 4 · ข้อมูล ฟังก์ชัน และไฟล์ (35 นาที)</div>
    <div class="text-sm text-gray-600 mt-1"><code>list</code>, <code>dict</code>, <code>def</code> และการเซฟไฟล์ <code>json</code> + Quiz</div>
  </div>
  <div class="card-blue">
    <div class="font-bold text-blue-700">Part 5 · ใช้ AI ช่วยเขียนโค้ด (25 นาที)</div>
    <div class="text-sm text-gray-700 mt-1">ใช้ ChatGPT / Gemini / Claude เขียน อธิบาย และแก้บั๊กอย่างมืออาชีพ + Quiz</div>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700">Part 6 · Mini-Project v1 (35 นาที)</div>
    <div class="text-sm text-gray-700 mt-1">สร้างโปรแกรมบันทึกรายรับ-รายจ่าย แล้วใช้ AI ช่วยต่อยอดฟีเจอร์จริง</div>
  </div>
</div>

<div class="card-amber mt-3 text-xs text-center">
  📌 <b>จบรอบที่ 1 จะมีหน้าคั่นชัดเจน</b> · เลื่อนต่อหน้าถัดไปสำหรับเนื้อหา <b>รอบที่ 2 (วันต่อไป · 3 ชม.)</b>
</div>

---
layout: section
---

<span class="badge badge-amber">Pre-test · 5 นาที</span>

# แบบทดสอบก่อนเรียน (10 ข้อ)

ไม่ต้องกังวลถ้ายังทำไม่ได้นะครับ ตอบตามความเข้าใจตอนนี้ได้เลย เพื่อใช้วัดความก้าวหน้าหลังจบคอร์ส!

---
layout: default
---

<span class="badge badge-amber">Pre-test · ข้อ 1 – 2</span>

# เช็กพื้นฐานก่อนเริ่มเรียน (1/5)

<div class="grid grid-cols-2 gap-5 mt-5">
  <div class="card">
    <div class="font-bold text-blue-700 mb-3">ข้อ 1. ไฟล์โค้ดภาษา Python ใช้นามสกุลไฟล์อะไร?</div>
    <ul class="space-y-2 text-sm text-gray-700">
      <li><b>ก.</b> <code>.pt</code></li>
      <li><b>ข.</b> <code>.py</code></li>
      <li><b>ค.</b> <code>.python</code></li>
      <li><b>ง.</b> <code>.txt</code></li>
    </ul>
  </div>

  <div class="card">
    <div class="font-bold text-blue-700 mb-3">ข้อ 2. หากต้องการแสดงคำว่า <code>สวัสดี</code> ออกทางหน้าจอ ต้องใช้คำสั่งใด?</div>
    <ul class="space-y-2 text-sm text-gray-700">
      <li><b>ก.</b> <code>show("สวัสดี")</code></li>
      <li><b>ข.</b> <code>echo("สวัสดี")</code></li>
      <li><b>ค.</b> <code>print("สวัสดี")</code></li>
      <li><b>ง.</b> <code>input("สวัสดี")</code></li>
    </ul>
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Pre-test · ข้อ 3 – 4</span>

# เช็กพื้นฐานก่อนเริ่มเรียน (2/5)

<div class="grid grid-cols-2 gap-5 mt-5">
  <div class="card">
    <div class="font-bold text-blue-700 mb-3">ข้อ 3. ในภาษา Python เครื่องหมายใดใช้เขียน "คอมเมนต์" ที่โปรแกรมจะไม่รัน?</div>
    <ul class="space-y-2 text-sm text-gray-700">
      <li><b>ก.</b> <code>#</code></li>
      <li><b>ข.</b> <code>//</code></li>
      <li><b>ค.</b> <code>@</code></li>
      <li><b>ง.</b> <code>$</code></li>
    </ul>
  </div>

  <div class="card">
    <div class="font-bold text-blue-700 mb-3">ข้อ 4. ข้อมูล <code>"100"</code> (มีเครื่องหมายคำพูดครอบ) เป็นข้อมูลชนิดใด?</div>
    <ul class="space-y-2 text-sm text-gray-700">
      <li><b>ก.</b> จำนวนเต็ม (<code>int</code>)</li>
      <li><b>ข.</b> ทศนิยม (<code>float</code>)</li>
      <li><b>ค.</b> ข้อความ (<code>str</code>)</li>
      <li><b>ง.</b> ค่าความจริง (<code>bool</code>)</li>
    </ul>
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Pre-test · ข้อ 5 – 6</span>

# เช็กพื้นฐานก่อนเริ่มเรียน (3/5)

<div class="grid grid-cols-2 gap-5 mt-4">
  <div class="card">
    <div class="font-bold text-blue-700 mb-2">ข้อ 5. โค้ดนี้จะแสดงผลลัพธ์อะไร?</div>

```python
price = 50
qty = 3
print(price * qty)
```

    <div class="grid grid-cols-2 gap-2 text-sm text-gray-700 mt-3">
      <div><b>ก.</b> <code>503</code></div>
      <div><b>ข.</b> <code>53</code></div>
      <div><b>ค.</b> <code>150</code></div>
      <div><b>ง.</b> <code>price * qty</code></div>
    </div>
  </div>

  <div class="card">
    <div class="font-bold text-blue-700 mb-2">ข้อ 6. โค้ดนี้จะแสดงคำว่าอะไร?</div>

```python
score = 70
if score >= 50:
    print("ผ่าน")
else:
    print("ไม่ผ่าน")
```

    <div class="grid grid-cols-2 gap-2 text-sm text-gray-700 mt-2">
      <div><b>ก.</b> <code>ผ่าน</code></div>
      <div><b>ข.</b> <code>ไม่ผ่าน</code></div>
      <div><b>ค.</b> <code>70</code></div>
      <div><b>ง.</b> ไม่แสดงอะไรเลย</div>
    </div>
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Pre-test · ข้อ 7 – 8</span>

# เช็กพื้นฐานก่อนเริ่มเรียน (4/5)

<div class="grid grid-cols-2 gap-5 mt-5">
  <div class="card">
    <div class="font-bold text-blue-700 mb-3">ข้อ 7. หากต้องการให้โปรแกรมทำคำสั่งเดิมซ้ำๆ หลายรอบ ควรใช้คำสั่งกลุ่มใด?</div>
    <ul class="space-y-2 text-sm text-gray-700">
      <li><b>ก.</b> <code>if</code> / <code>else</code></li>
      <li><b>ข.</b> <code>print</code> / <code>input</code></li>
      <li><b>ค.</b> <code>for</code> / <code>while</code></li>
      <li><b>ง.</b> <code>int</code> / <code>str</code></li>
    </ul>
  </div>

  <div class="card">
    <div class="font-bold text-blue-700 mb-3">ข้อ 8. กำหนด <code>menus = ["กะเพรา", "ข้าวผัด", "ก๋วยเตี๋ยว"]</code> คำสั่ง <code>print(menus[0])</code> ได้อะไร?</div>
    <ul class="space-y-2 text-sm text-gray-700">
      <li><b>ก.</b> <code>กะเพรา</code></li>
      <li><b>ข.</b> <code>ข้าวผัด</code></li>
      <li><b>ค.</b> <code>ก๋วยเตี๋ยว</code></li>
      <li><b>ง.</b> Error เพราะไม่มีตำแหน่งที่ 0</li>
    </ul>
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Pre-test · ข้อ 9 – 10</span>

# เช็กพื้นฐานก่อนเริ่มเรียน (5/5)

<div class="grid grid-cols-2 gap-5 mt-4">
  <div class="card">
    <div class="font-bold text-blue-700 mb-2">ข้อ 9. เมื่อรันโค้ดแล้วเจอ Error วิธีถาม AI ที่ได้ผลดีที่สุดคือข้อใด?</div>
    <ul class="space-y-1.5 text-xs text-gray-700 leading-relaxed">
      <li><b>ก.</b> พิมพ์แค่ว่า "โค้ดพัง ช่วยแก้หน่อย"</li>
      <li><b>ข.</b> สั่งให้ลบแล้วเขียนใหม่ทั้งหมดโดยไม่ส่งโค้ดเดิม</li>
      <li><b>ค.</b> ส่งทั้งโค้ด + ข้อความ Error ทั้งหมด + บอกเป้าหมายที่ต้องการ</li>
      <li><b>ง.</b> ส่งเฉพาะบรรทัดแรกของโค้ดโดยไม่ต้องส่ง Error</li>
    </ul>
  </div>

  <div class="card">
    <div class="font-bold text-blue-700 mb-2">ข้อ 10. ข้อใด <u>ไม่ควร</u> ทำเมื่อใช้ AI ช่วยเขียนโค้ด?</div>
    <ul class="space-y-1.5 text-xs text-gray-700 leading-relaxed">
      <li><b>ก.</b> ขอให้ AI ช่วยอธิบายโค้ดทีละบรรทัด</li>
      <li><b>ข.</b> ลองรันและตรวจสอบโค้ดที่ AI เขียนให้ก่อนใช้งาน</li>
      <li><b>ค.</b> นำรหัสผ่านหรือข้อมูลลับของลูกค้าไปวางในแชต AI</li>
      <li><b>ง.</b> บอก AI ว่าเราเป็นมือใหม่ ขอโค้ดที่อ่านง่าย</li>
    </ul>
  </div>
</div>

---
layout: section
---

<span class="badge">Part 1</span>

# เปิดคอร์ส & เตรียมเครื่อง

เริ่มต้นจากศูนย์ พร้อมรันโค้ด Python บรรทัดแรกบนเครื่องของเรา

---
layout: default
---

<span class="badge">Part 1 · Why Python?</span>

# ทำไมต้องเรียน Python ในยุคที่มี AI?

<div class="grid grid-cols-2 gap-5 mt-5">
  <div class="card">
    <h3 class="text-lg mb-2">1. อ่านง่ายใกล้เคียงภาษาอังกฤษ</h3>
    <p class="text-sm text-gray-600">ไม่ต้องจำสัญลักษณ์ซับซ้อน มือใหม่ทำความเข้าใจโครงสร้างได้เร็วที่สุดในบรรดาภาษาโปรแกรม</p>
  </div>
  <div class="card">
    <h3 class="text-lg mb-2">2. ทำได้แทบทุกอย่าง</h3>
    <p class="text-sm text-gray-600">งานออฟฟิศอัตโนมัติ, จัดการไฟล์ Excel/CSV, เว็บไซต์, วิเคราะห์ข้อมูล ไปจนถึงงาน AI</p>
  </div>
  <div class="card-blue">
    <h3 class="text-lg mb-2">3. AI เขียน Python เก่งมาก</h3>
    <p class="text-sm text-gray-700">ChatGPT, Gemini และ Claude ถูกเทรนด้วยโค้ด Python มหาศาล จึงให้คำตอบที่แม่นยำ</p>
  </div>
  <div class="card-green">
    <h3 class="text-lg mb-2">4. อ่านโค้ดเป็น = คุม AI ได้</h3>
    <p class="text-sm text-gray-700">เราไม่จำเป็นต้องจำทุกคำสั่ง แต่ต้อง <b>อ่านเข้าใจ สั่งงานเป็น และตรวจสอบได้</b> เมื่อ AI เขียนให้</p>
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 1 · Setup</span>

# ติดตั้ง 2 เครื่องมือหลัก

เราต้องใช้โปรแกรม 2 ตัวบนเครื่อง:

1. **Python 3** (ตัวแปลภาษาสำหรับรันโค้ด)
   - ดาวน์โหลดที่ `python.org/downloads`
2. **VS Code** (โปรแกรมสำหรับเขียนโค้ด)
   - ดาวน์โหลดที่ `code.visualstudio.com`
   - ติดตั้งส่วนเสริม (Extension) ชื่อ **Python** โดย Microsoft

::right::

<div class="pl-6 mt-10">
  <div class="card-amber">
    <div class="font-bold text-amber-800 mb-2">⚠️ จุดสำคัญสำหรับ Windows!</div>
    <p class="text-sm text-amber-900">
      ตอนกดติดตั้ง Python อย่าลืมติ๊กช่องด้านล่างสุด:
    </p>
    <div class="mt-2 p-2 bg-white rounded border border-amber-300 font-mono text-xs text-center">
      ☑️ Add python.exe to PATH
    </div>
    <p class="text-xs text-amber-800 mt-2">
      ถ้าลืมติ๊ก จะพิมพ์คำสั่ง <code>python</code> ใน Terminal ไม่เจอครับ
    </p>
  </div>

  <div class="card mt-4 text-sm">
    <div class="font-bold mb-1">เช็กว่าติดตั้งสำเร็จหรือยัง</div>
    เปิด Terminal แล้วพิมพ์:
    <div class="mt-1 font-mono text-xs bg-white p-2 rounded border">python --version</div>
  </div>
</div>

---
layout: default
---

<span class="badge">Part 1 · VS Code</span>

# รู้จักหน้าตา VS Code และ Terminal

เปิดโฟลเดอร์งานใหม่ชื่อ `python-workshop` ใน VS Code แล้วดู 3 ส่วนหลัก:

<div class="grid grid-cols-3 gap-4 mt-5">
  <div class="card">
    <div class="font-bold text-blue-600 mb-2">1. Explorer (ด้านซ้าย)</div>
    <p class="text-sm text-gray-600">ใช้ดูรายการไฟล์ สร้างไฟล์ใหม่ เช่น <code>hello.py</code> และจัดระเบียบโฟลเดอร์</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-600 mb-2">2. Editor (ตรงกลาง)</div>
    <p class="text-sm text-gray-600">พื้นที่พิมพ์โค้ด Python พร้อมสีไฮไลต์ช่วยให้อ่านง่ายและแจ้งเตือนคำผิด</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-600 mb-2">3. Terminal (ด้านล่าง)</div>
    <p class="text-sm text-gray-600">ช่องพิมพ์คำสั่งเพื่อรันไฟล์ <code>.py</code> และดูผลลัพธ์ (เปิดด้วย <code>Ctrl + `</code>)</p>
  </div>
</div>

<div class="card-blue mt-5 text-sm">
  <b>Tips:</b> ทุกครั้งที่แก้โค้ดเสร็จ อย่าลืมกด <code>Ctrl + S</code> (Mac: <code>Cmd + S</code>) เพื่อบันทึกไฟล์ก่อนรันเสมอ!
</div>

---
layout: two-cols
---

<span class="badge">Part 1 · First Code</span>

# รันโปรแกรมแรก `hello.py`

1. สร้างไฟล์ใหม่ชื่อ `hello.py`
2. พิมพ์โค้ดด้านล่างแล้วกด Save (`Ctrl + S`)

```python
# โปรแกรมแรกของฉัน
print("สวัสดี Python!")
print("วันนี้ฉันจะเริ่มเขียนโค้ดเป็นแล้ว")
```

3. เปิด Terminal แล้วพิมพ์คำสั่งรัน:

```bash
# Windows
python hello.py

# macOS / Linux
python3 hello.py
```

::right::

<div class="pl-6 mt-12">
  <div class="card">
    <div class="text-xs font-bold text-gray-500 uppercase tracking-wider mb-2">ผลลัพธ์ใน Terminal</div>
    <pre class="bg-gray-900 text-green-400 p-4 rounded-lg text-sm font-mono leading-relaxed">PS C:\python-workshop> python hello.py
สวัสดี Python!
วันนี้ฉันจะเริ่มเขียนโค้ดเป็นแล้ว</pre>
  </div>

  <div class="card-green mt-4 text-sm">
    🎉 <b>ยินดีด้วย!</b> ถ้าเห็นข้อความนี้ขึ้นใน Terminal แปลว่าเครื่องของคุณพร้อมลุยต่อแล้ว
  </div>
</div>

---
layout: default
---

<span class="badge">Part 1 · Golden Rules</span>

# กฎเหล็ก 3 ข้อของมือใหม่ Python

<div class="grid grid-cols-3 gap-4 mt-6">
  <div class="card">
    <div class="text-2xl mb-2">Aa</div>
    <div class="font-bold mb-1">1. ตัวเล็ก-ตัวใหญ่ไม่เหมือนกัน</div>
    <p class="text-sm text-gray-600"><code>print()</code> ถูก แต่ <code>Print()</code> ผิด (Case-sensitive)</p>
  </div>
  <div class="card">
    <div class="text-2xl mb-2">⇥</div>
    <div class="font-bold mb-1">2. การเว้นวรรคด้านหน้าสำคัญ</div>
    <p class="text-sm text-gray-600">Python ใช้การย่อหน้า (Indentation 4 ช่อง) เพื่อบอกขอบเขตของโค้ด</p>
  </div>
  <div class="card">
    <div class="text-2xl mb-2">#</div>
    <div class="font-bold mb-1">3. เครื่องหมาย # คือคอมเมนต์</div>
    <p class="text-sm text-gray-600">ข้อความหลัง <code>#</code> Python จะข้ามไป ไว้เขียนโน้ตอธิบายให้คนอ่านเข้าใจ</p>
  </div>
</div>

```python
# บรรทัดนี้เป็นคอมเมนต์ คอมพิวเตอร์จะไม่รัน
print("โค้ดบรรทัดนี้จะถูกรัน")  # คอมเมนต์ต่อท้ายบรรทัดก็ได้
```

---
layout: section
---

<span class="badge">Part 2</span>

# พื้นฐานข้อมูล & ตัวแปร

รับค่าจากผู้ใช้ เก็บข้อมูลลงตัวแปร คำนวณ และแสดงผลอย่างสวยงาม

---
layout: two-cols
---

<span class="badge">Part 2 · Input & Output</span>

# แสดงผล `print()` และรับค่า `input()`

- `print(...)` ส่งข้อความออกหน้าจอ Terminal
- `input(...)` หยุดรอให้ผู้ใช้พิมพ์ข้อความแล้วกด Enter

```python
# ถามชื่อผู้ใช้แล้วเก็บไว้ในตัวแปร name
name = input("คุณชื่ออะไรครับ: ")

# แสดงคำทักทาย
print("ยินดีต้อนรับคุณ", name)
```

::right::

<div class="pl-6 mt-12">
  <div class="card">
    <div class="text-xs font-bold text-gray-500 uppercase mb-2">ตัวอย่างการทำงาน</div>
    <pre class="bg-gray-900 text-gray-100 p-4 rounded-lg text-sm font-mono">คุณชื่ออะไรครับ: <span class="text-yellow-300">สมชาย</span>
ยินดีต้อนรับคุณ สมชาย</pre>
  </div>
  <div class="card-amber mt-4 text-sm">
    <b>ข้อควรรู้:</b> ค่าที่ได้จาก <code>input()</code> จะเป็น <b>ข้อความ (str)</b> เสมอ แม้ผู้ใช้จะพิมพ์ตัวเลขก็ตาม!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 2 · Variables</span>

# ตัวแปร (Variables) = กล่องเก็บข้อมูล

ใช้เครื่องหมาย `=` เพื่อเก็บค่าไว้ในชื่อที่เราตั้งเอง

```python
# เก็บข้อมูลลงตัวแปร
item_name = "กาแฟเย็น"
price = 55
quantity = 2

# นำตัวแปรมาคำนวณต่อได้
total = price * quantity
print(total)  # ผลลัพธ์: 110
```

::right::

<div class="pl-6 mt-10">
  <div class="card">
    <div class="font-bold mb-2">กฎการตั้งชื่อตัวแปรที่ดี</div>
    <ul class="text-sm space-y-1.5 text-gray-700">
      <li>✅ ใช้ภาษาอังกฤษตัวเล็ก คั่นคำด้วย <code>_</code> เช่น <code>total_price</code></li>
      <li>✅ ตั้งชื่อให้สื่อความหมาย อ่านแล้วรู้ทันทีว่าเก็บอะไร</li>
      <li>❌ ห้ามขึ้นต้นด้วยตัวเลข เช่น <code>1st_item</code></li>
      <li>❌ ห้ามเว้นวรรค เช่น <code>my price</code></li>
      <li>❌ ห้ามซ้ำคำสงวน เช่น <code>if</code>, <code>for</code>, <code>print</code></li>
    </ul>
  </div>
</div>

---
layout: default
---

<span class="badge">Part 2 · Data Types</span>

# ชนิดข้อมูลพื้นฐาน 4 แบบที่เจอบ่อยที่สุด

| ชนิดข้อมูล | ชื่อย่อใน Python | ตัวอย่าง | ใช้ทำอะไร |
| :--- | :---: | :--- | :--- |
| **ข้อความ (String)** | `str` | `"สวัสดี"`, `'กาแฟ'` | เก็บตัวอักษร ชื่อ ข้อความ (ต้องอยู่ใน `""` หรือ `''`) |
| **จำนวนเต็ม (Integer)** | `int` | `10`, `0`, `-50` | นับจำนวน อายุ คะแนน |
| **ทศนิยม (Float)** | `float` | `59.50`, `3.14` | ราคาสินค้า เปอร์เซ็นต์ น้ำหนัก |
| **ความจริง (Boolean)** | `bool` | `True`, `False` | เช็กเงื่อนไข ใช่/ไม่ใช่ (ตัวแรกพิมพ์ใหญ่เสมอ) |

```python
# ใช้คำสั่ง type() เพื่อเช็กชนิดข้อมูลได้
print(type("กาแฟ"))   # <class 'str'>
print(type(55))       # <class 'int'>
print(type(55.5))     # <class 'float'>
print(type(True))     # <class 'bool'>
```

---
layout: two-cols
---

<span class="badge">Part 2 · Type Casting</span>

# แปลงชนิดข้อมูลเพื่อคำนวณ

เพราะ `input()` คืนค่าเป็นข้อความ (`str`) ถ้าจะเอามาคำนวณ ต้องแปลงเป็น `int()` หรือ `float()` ก่อน

```python
# รับราคาและจำนวนสินค้า
price = float(input("ราคาสินค้า (บาท): "))
qty = int(input("จำนวน (ชิ้น): "))

# คำนวณยอดรวม
total = price * qty
print("ยอดรวมทั้งหมด:", total, "บาท")
```

::right::

<div class="pl-6 mt-10">
  <div class="card-red text-sm">
    <div class="font-bold text-red-700 mb-1">❌ ถ้าลืมแปลงชนิดข้อมูล</div>
    <code>"50" + "50"</code> จะได้ <code>"5050"</code> (เอาข้อความมาต่อกัน) ไม่ใช่ <code>100</code>!
  </div>

  <div class="card mt-4 text-sm">
    <div class="font-bold mb-1">เครื่องหมายคำนวณพื้นฐาน</div>
    <div class="grid grid-cols-2 gap-1 font-mono text-xs mt-2">
      <div><code>+</code> บวก</div>
      <div><code>-</code> ลบ</div>
      <div><code>*</code> คูณ</div>
      <div><code>/</code> หาร</div>
      <div><code>//</code> หารปัดเศษทิ้ง</div>
      <div><code>%</code> หารเอาเศษ</div>
    </div>
  </div>
</div>

---
layout: default
---

<span class="badge">Part 2 · f-string</span>

# จัดรูปแบบข้อความสวยๆ ด้วย `f-string`

เติมตัว `f` หน้าเครื่องหมายคำพูด แล้วใส่ตัวแปรไว้ใน `{ }` อ่านง่ายและจัดทศนิยมได้ทันที

```python
item = "ชาเขียว"
price = 65.5
qty = 3
total = price * qty

# แบบเดิม (ต่อข้อความยุ่งยาก)
print("ซื้อ " + item + " จำนวน " + str(qty) + " แก้ว รวม " + str(total) + " บาท")

# แบบ f-string (แนะนำ! อ่านง่ายมาก)
print(f"ซื้อ {item} จำนวน {qty} แก้ว รวม {total:,.2f} บาท")
```

<div class="card-blue mt-4 text-sm">
  <b>ผลลัพธ์:</b> <code>ซื้อ ชาเขียว จำนวน 3 แก้ว รวม 196.50 บาท</code><br>
  <span class="text-xs text-gray-600">ทริค: <code>:,.2f</code> แปลว่า ใส่ลูกน้ำคั่นหลักพัน และแสดงทศนิยม 2 ตำแหน่ง</span>
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 2</span>

# พิมพ์ `100` กับ `250` แต่ผลลัพธ์ได้ `100250` ต้องแก้บรรทัดไหน?

```python
income1 = input("รายรับก้อนที่ 1: ")
income2 = input("รายรับก้อนที่ 2: ")
total = income1 + income2
print(f"รวมรายรับทั้งหมด: {total} บาท")
```

<div class="grid grid-cols-2 gap-2.5 mt-3 text-sm">
  <div class="card"><b>ก.</b> เปลี่ยน <code>+</code> เป็น <code>*</code></div>
  <div class="card"><b>ข.</b> ครอบ <code>input(...)</code> ด้วย <code>int()</code> หรือ <code>float()</code></div>
  <div class="card"><b>ค.</b> ลบตัว <code>f</code> หน้าข้อความใน <code>print()</code></div>
  <div class="card"><b>ง.</b> เปลี่ยนชื่อตัวแปร <code>total</code> เป็น <code>sum</code></div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ข!</b> เพราะ <code>input()</code> คืนค่าเป็นข้อความ (<code>str</code>) เสมอ การเอา <code>"100" + "250"</code> จึงได้ <code>"100250"</code> ต้องแปลงเป็นตัวเลขด้วย <code>float(input(...))</code> ก่อนบวกครับ
</div>

---
layout: section
---

<span class="badge">Part 3</span>

# การตัดสินใจ & การทำงานซ้ำ

ทำให้โปรแกรมคิดเองได้ตามเงื่อนไข และทำงานซ้ำๆ แทนเราได้อัตโนมัติ

---
layout: default
---

<span class="badge">Part 3 · Comparison</span>

# ตัวดำเนินการเปรียบเทียบและตรรกะ

ผลลัพธ์ของการเปรียบเทียบจะเป็น `True` (จริง) หรือ `False` (เท็จ) เสมอ

<div class="grid grid-cols-2 gap-5 mt-4">
  <div>
    <h3 class="text-base mb-2">เปรียบเทียบค่า</h3>

| เครื่องหมาย | ความหมาย | ตัวอย่าง |
| :---: | :--- | :--- |
| `==` | เท่ากับ (ใช้ `=` สองตัว!) | `x == 10` |
| `!=` | ไม่เท่ากับ | `x != 0` |
| `>` / `>=` | มากกว่า / มากกว่าเท่ากับ | `age >= 18` |
| `<` / `<=` | น้อยกว่า / น้อยกว่าเท่ากับ | `price < 100` |

  </div>
  <div>
    <h3 class="text-base mb-2">เชื่อมเงื่อนไข (Logic)</h3>
    <div class="card space-y-2 text-sm">
      <div><code>and</code> — ต้องเป็นจริง <b>ทั้งสองฝั่ง</b></div>
      <div><code>or</code> — เป็นจริงแค่ <b>ฝั่งใดฝั่งหนึ่ง</b> ก็พอ</div>
      <div><code>not</code> — กลับค่าจริงเป็นเท็จ / เท็จเป็นจริง</div>
    </div>
    <div class="card-amber mt-3 text-xs">
      ⚠️ ระวังสับสน: <code>=</code> คือกำหนดค่าใส่ตัวแปร, ส่วน <code>==</code> คือถามว่าเท่ากันไหม
    </div>
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 3 · Conditionals</span>

# การตัดสินใจด้วย `if / elif / else`

ใช้แยกทางเดินของโปรแกรมตามเงื่อนไขที่ตั้งไว้

```python
budget = 500
spent = float(input("วันนี้ใช้เงินไปกี่บาท: "))

if spent > budget:
    print("เกินงบแล้ว! ลองลดรายจ่ายดูนะ")
elif spent == budget:
    print("ใช้งบพอดีเป๊ะเลย")
else:
    remain = budget - spent
    print(f"เยี่ยมมาก! เหลือเงินอีก {remain:.0f} บาท")
```

::right::

<div class="pl-6 mt-12 space-y-3 text-sm">
  <div class="card">
    <b><code>if</code></b> — ตรวจเงื่อนไขแรก ถ้าจริงให้ทำทันที
  </div>
  <div class="card">
    <b><code>elif</code></b> — (else if) ตรวจเงื่อนไขถัดไปเมื่ออันบนไม่จริง (มีกี่อันก็ได้)
  </div>
  <div class="card">
    <b><code>else</code></b> — ทางเลือกสุดท้ายเมื่อไม่ตรงเงื่อนไขไหนเลย
  </div>
  <div class="card-blue text-xs">
    สังเกตเครื่องหมาย <b><code>:</code> (โคลอน)</b> ท้ายบรรทัดเงื่อนไข และ <b>การย่อหน้า 4 ช่อง</b> ด้านในเสมอ!
  </div>
</div>

---
layout: default
---

<span class="badge">Part 3 · Indentation</span>

# การย่อหน้า (Indentation) — หัวใจของ Python

บรรทัดที่ย่อหน้าเข้ามาตรงกัน จะถือว่าอยู่ใน "กลุ่มคำสั่งเดียวกัน"

<div class="grid grid-cols-2 gap-5 mt-4">
  <div class="card-green">
    <div class="font-bold text-green-700 mb-2">✅ แบบที่ถูกต้อง</div>

```python
score = 80

if score >= 50:
    print("สอบผ่าน!")
    print("ยินดีด้วยครับ")

print("จบการตรวจสอบ")  # รันเสมอ
```

  </div>
  <div class="card-red">
    <div class="font-bold text-red-700 mb-2">❌ แบบที่ Error</div>

```python
score = 80

if score >= 50:
print("สอบผ่าน!")  # ลืมย่อหน้า!
# IndentationError: expected an indented block
```

  </div>
</div>

<div class="card mt-4 text-sm">
  💡 <b>Tip ใน VS Code:</b> แค่กดปุ่ม <code>Tab</code> โปรแกรมจะเว้นวรรคให้ 4 ช่องอัตโนมัติ และหลังพิมพ์ <code>:</code> แล้วกด Enter มันจะย่อหน้าให้เองด้วย!
</div>

---
layout: two-cols
---

<span class="badge">Part 3 · For Loop</span>

# ทำงานซ้ำแบบรู้จำนวนรอบด้วย `for`

เมื่ออยากทำสิ่งเดิมซ้ำๆ เช่น นับเลข หรือวนดูข้อมูลทีละตัว

```python
# วนซ้ำ 5 รอบ (เริ่มจาก 0 ถึง 4)
for i in range(5):
    print(f"รอบที่ {i + 1}")
```

หรือกำหนดจุดเริ่มต้นและจุดสิ้นสุดเอง:

```python
# ท่องสูตรคูณแม่ 5 (ตั้งแต่ 1 ถึง 12)
for n in range(1, 13):
    print(f"5 x {n} = {5 * n}")
```

::right::

<div class="pl-6 mt-12">
  <div class="card">
    <div class="font-bold mb-2">เข้าใจ <code>range()</code> แบบไวๆ</div>
    <ul class="text-sm space-y-2 text-gray-700">
      <li><code>range(5)</code> → <code>0, 1, 2, 3, 4</code></li>
      <li><code>range(1, 6)</code> → <code>1, 2, 3, 4, 5</code></li>
      <li><code>range(0, 10, 2)</code> → <code>0, 2, 4, 6, 8</code></li>
    </ul>
  </div>
  <div class="card-amber mt-4 text-xs">
    จำง่ายๆ: ตัวเลขตัวหลังของ <code>range(start, stop)</code> จะ <b>หยุดก่อนถึงตัวนั้น 1 ก้าว</b> เสมอ
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 3 · While Loop</span>

# ทำงานซ้ำตามเงื่อนไขด้วย `while`

ใช้เมื่อ **ไม่รู้ล่วงหน้าว่าจะวนกี่รอบ** เช่น เมนูโปรแกรมที่วนรับคำสั่งไปเรื่อยๆ จนกว่าผู้ใช้จะกดออก

```python
# เมนูวนซ้ำจนกว่าจะพิมพ์ q
while True:
    cmd = input("พิมพ์ข้อความ (หรือ q เพื่อออก): ")

    if cmd == "q":
        print("ลาก่อนครับ!")
        break  # ออกจากลูปทันที

    print(f"คุณพิมพ์ว่า: {cmd}")
```

::right::

<div class="pl-6 mt-12 space-y-3 text-sm">
  <div class="card-blue">
    <b><code>while True:</code> + <code>break</code></b><br>
    เป็นแพตเทิร์นยอดนิยมสำหรับทำเมนูโปรแกรม (เราจะใช้แบบนี้ใน Mini-Project ด้วย!)
  </div>
  <div class="card-red">
    <b>ระวัง Infinite Loop (วนไม่รู้จบ)!</b><br>
    ถ้าเผลอรันลูปที่ไม่มีวันหยุด ให้กด <code>Ctrl + C</code> ใน Terminal เพื่อสั่งหยุดโปรแกรมได้ทันที
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 3</span>

# โค้ดด้านล่างนี้จะพิมพ์ตัวเลขอะไรออกมาบ้าง?

```python
for num in range(1, 7):
    if num % 2 == 0:
        print(num)
```

<div class="grid grid-cols-2 gap-2.5 mt-3 text-sm">
  <div class="card"><b>ก.</b> <code>1, 3, 5</code></div>
  <div class="card"><b>ข.</b> <code>2, 4, 6</code></div>
  <div class="card"><b>ค.</b> <code>2, 4, 6, 8</code></div>
  <div class="card"><b>ง.</b> <code>1, 2, 3, 4, 5, 6, 7</code></div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ข!</b> เพราะ <code>range(1, 7)</code> ได้เลข <code>1, 2, 3, 4, 5, 6</code> (ไม่รวม 7) และ <code>num % 2 == 0</code> คือหาร 2 ลงตัว (เลขคู่) จึงพิมพ์ <code>2, 4, 6</code> ครับ
</div>

---
layout: center
class: text-center
---

<span class="badge badge-amber">☕ พักเบรก · รอบที่ 1</span>

# พักเบรก 15 นาที

<div class="card max-w-lg mx-auto mt-5 text-sm text-gray-700">
  พักสายตา ยืดเส้นยืดสาย หรือถามคำถามช่วงครึ่งแรก (Part 1–3) ได้เลยครับ<br>
  <b>กลับมาเจอกันอีก 15 นาที</b> เพื่อลุยต่อ <b>Part 4–6 (List, Dict, JSON, AI &amp; Mini-Project)</b>
</div>

---
layout: section
---

<span class="badge">Part 4</span>

# จัดกลุ่มข้อมูล ฟังก์ชัน & บันทึกไฟล์

เครื่องมือ 4 อย่างสุดท้ายก่อนเริ่มสร้างโปรแกรมจริง: `list`, `dict`, `def` และ `json`

---
layout: two-cols
---

<span class="badge">Part 4 · List</span>

# เก็บข้อมูลหลายตัวด้วย `list`

ใช้เครื่องหมาย `[ ]` เก็บข้อมูลเรียงต่อกันเป็นรายการ และเริ่มนับตำแหน่ง (Index) จาก `0`

```python
# สร้าง list เก็บชื่อเมนู
menus = ["กะเพรา", "ข้าวผัด", "ก๋วยเตี๋ยว"]

# เข้าถึงข้อมูลด้วยตำแหน่ง (เริ่มที่ 0)
print(menus[0])   # กะเพรา
print(menus[-1])  # ก๋วยเตี๋ยว (ตัวสุดท้าย)

# เพิ่มข้อมูลต่อท้าย
menus.append("ส้มตำ")

# วนลูปแสดงทุกเมนู
for food in menus:
    print(f"- {food}")
```

::right::

<div class="pl-6 mt-12 space-y-3 text-sm">
  <div class="card">
    <div class="font-bold mb-1">คำสั่งที่ใช้บ่อยกับ List</div>
    <ul class="space-y-1 text-gray-700 font-mono text-xs">
      <li><code>len(menus)</code> — นับจำนวนสมาชิก</li>
      <li><code>menus.append(x)</code> — เพิ่มต่อท้าย</li>
      <li><code>menus.remove(x)</code> — ลบค่าที่ต้องการ</li>
      <li><code>sum(numbers)</code> — หาผลรวมตัวเลข</li>
    </ul>
  </div>
  <div class="card-blue text-xs">
    Python วนลูปผ่าน <code>list</code> ได้ตรงๆ ด้วย <code>for item in my_list:</code> อ่านง่ายเหมือนภาษาคน!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 4 · Dictionary</span>

# เก็บข้อมูลแบบคู่ Key–Value ด้วย `dict`

ใช้เครื่องหมาย `{ }` เมื่อข้อมูล 1 ชิ้นมีหลายคุณสมบัติ เช่น รายการค่าใช้จ่าย 1 รายการ

```python
# 1 รายการมีทั้งชื่อ ประเภท และจำนวนเงิน
record = {
    "title": "ค่ากาแฟ",
    "type": "expense",
    "amount": 60
}

# ดึงค่ามาใช้ด้วยชื่อ Key
print(record["title"])   # ค่ากาแฟ
print(record["amount"])  # 60

# เพิ่มหรือแก้ไขค่าได้ทันที
record["category"] = "อาหาร"
```

::right::

<div class="pl-6 mt-12 space-y-3 text-sm">
  <div class="card">
    <b>ต่างจาก List ยังไง?</b><br>
    - <code>list</code> อ้างอิงด้วย <b>ลำดับตัวเลข</b> (0, 1, 2)<br>
    - <code>dict</code> อ้างอิงด้วย <b>ชื่อป้าย (Key)</b> เช่น <code>"title"</code>, <code>"amount"</code>
  </div>
  <div class="card-green">
    💡 <b>สำคัญมาก:</b> โครงสร้าง <code>dict</code> ใน Python หน้าตาเหมือนไฟล์ <b>JSON</b> แทบจะ 100% ทำให้เซฟลงไฟล์ได้ง่ายมาก!
  </div>
</div>

---
layout: default
---

<span class="badge">Part 4 · List of Dicts</span>

# รวมพลัง `list` ของ `dict` — โครงสร้างข้อมูลจริง!

เมื่อเรามีรายการรายรับ-รายจ่ายหลายๆ รายการ เราก็เอา `dict` หลายๆ ก้อนมาเรียงไว้ใน `list`

```python
records = [
    {"title": "เงินเดือน", "type": "income", "amount": 25000},
    {"title": "ค่าข้าวกลางวัน", "type": "expense", "amount": 85},
    {"title": "ค่ารถไฟฟ้า", "type": "expense", "amount": 47},
]

# วนลูปสรุปรายการทั้งหมด
for item in records:
    print(f"[{item['type']}] {item['title']}: {item['amount']} บาท")
```

<div class="card-blue mt-4 text-sm">
  โครงสร้าง <code>list</code> ของ <code>dict</code> แบบนี้แหละ คือหัวใจของโปรแกรมจัดการข้อมูลแทบทุกตัวบนโลก!
</div>

---
layout: two-cols
---

<span class="badge">Part 4 · Functions</span>

# สร้างฟังก์ชันด้วย `def`

จัดกลุ่มโค้ดที่ต้องใช้บ่อยๆ ให้เป็นคำสั่งของเราเอง เพื่อไม่ให้เขียนซ้ำและอ่านง่ายขึ้น

```python
# นิยามฟังก์ชันคำนวณราคาหลังหักส่วนลด
def calc_discount(price, percent):
    discount = price * (percent / 100)
    final_price = price - discount
    return final_price  # ส่งค่ากลับออกไป

# เรียกใช้งานฟังก์ชันซ้ำกี่ครั้งก็ได้
p1 = calc_discount(1000, 15)
p2 = calc_discount(450, 10)

print(f"สินค้า 1 เหลือ {p1:.2f} บาท")
print(f"สินค้า 2 เหลือ {p2:.2f} บาท")
```

::right::

<div class="pl-6 mt-12 space-y-3 text-sm">
  <div class="card">
    <b>องค์ประกอบของฟังก์ชัน</b>
    <ul class="mt-1.5 space-y-1 text-gray-700">
      <li><code>def</code> — คำสั่งประกาศสร้างฟังก์ชัน</li>
      <li><b>ชื่อฟังก์ชัน</b> — เช่น <code>calc_discount</code></li>
      <li><b>Parameters</b> — ข้อมูลที่รับเข้ามาใน <code>(...)</code></li>
      <li><code>return</code> — ส่งผลลัพธ์กลับไปให้คนเรียก</li>
    </ul>
  </div>
  <div class="card-green text-xs">
    เวลาสั่ง AI ช่วยเขียนโปรแกรม การแบ่งงานเป็นฟังก์ชันย่อยๆ จะทำให้แก้โค้ดได้ง่ายขึ้นมาก!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 4 · File I/O</span>

# อ่านและเขียนไฟล์ข้อความด้วย `with open()`

ข้อมูลในตัวแปรจะหายเมื่อปิดโปรแกรม ถ้าอยากเก็บถาวรต้องบันทึกลงไฟล์

```python
# เขียนข้อความลงไฟล์ note.txt ("w" = write)
with open("note.txt", "w", encoding="utf-8") as f:
    f.write("รายการซื้อของวันนี้\n")
    f.write("- ไข่ไก่ 1 แผง\n")

# อ่านข้อความจากไฟล์ ("r" = read)
with open("note.txt", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)
```

::right::

<div class="pl-6 mt-12 space-y-3 text-sm">
  <div class="card">
    <b>โหมดเปิดไฟล์ที่ใช้บ่อย</b>
    <ul class="mt-1.5 space-y-1 text-gray-700">
      <li><code>"r"</code> — อ่านไฟล์ (Read)</li>
      <li><code>"w"</code> — เขียนทับใหม่ทั้งหมด (Write)</li>
      <li><code>"a"</code> — เขียนต่อท้ายไฟล์เดิม (Append)</li>
    </ul>
  </div>
  <div class="card-amber text-xs">
    ⚠️ <b>ห้ามลืมสำหรับภาษาไทย:</b> ใส่ <code>encoding="utf-8"</code> ทุกครั้ง ไม่งั้นภาษาไทยใน Windows อาจแสดงผลเป็นภาษาต่างดาว!
  </div>
</div>

---
layout: default
---

<span class="badge">Part 4 · JSON</span>

# บันทึก `list` / `dict` ลงไฟล์ด้วย `json`

Python มีโมดูล `json` มาให้ในตัว ไม่ต้องลงอะไรเพิ่ม เซฟข้อมูลทั้งก้อนและโหลดกลับมาใช้งานได้ทันที

```python
import json

records = [
    {"title": "เงินเดือน", "type": "income", "amount": 25000},
    {"title": "ค่ากาแฟ", "type": "expense", "amount": 60},
]

# 1. บันทึกลงไฟล์ expenses.json
with open("expenses.json", "w", encoding="utf-8") as f:
    json.dump(records, f, ensure_ascii=False, indent=2)

# 2. โหลดข้อมูลกลับมาจากไฟล์
with open("expenses.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)

print(f"โหลดสำเร็จ {len(loaded)} รายการ!")
```

<div class="card-blue mt-3 text-xs">
  ทริค: <code>ensure_ascii=False</code> ช่วยให้เปิดไฟล์ JSON แล้วอ่านภาษาไทยออก, ส่วน <code>indent=2</code> ช่วยจัดย่อหน้าให้สวยงาม
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 4</span>

# ต้องเติมคำสั่งคู่ใดลงใน `___` เพื่อให้เพิ่มรายการและนับจำนวนได้?

```python
records = []
new_item = {"title": "ข้าวมันไก่", "amount": 120}

records.___(new_item)
print(f"ตอนนี้มีทั้งหมด {___(records)} รายการ")
```

<div class="grid grid-cols-2 gap-2.5 mt-3 text-sm">
  <div class="card"><b>ก.</b> <code>add</code> และ <code>count</code></div>
  <div class="card"><b>ข.</b> <code>push</code> และ <code>size</code></div>
  <div class="card"><b>ค.</b> <code>append</code> และ <code>len</code></div>
  <div class="card"><b>ง.</b> <code>insert</code> และ <code>sum</code></div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ค!</b> ใช้ <code>records.append(new_item)</code> เพื่อเพิ่ม dict ต่อท้าย list และใช้ <code>len(records)</code> เพื่อนับจำนวนสมาชิก (ได้ผลลัพธ์ <code>ตอนนี้มีทั้งหมด 1 รายการ</code>)
</div>

---
layout: section
---

<span class="badge badge-purple">Part 5</span>

# ใช้ AI (Official LLM) ช่วยเขียนโค้ด Python

เปลี่ยน ChatGPT, Gemini หรือ Claude ให้กลายเป็นรุ่นพี่ Pair Programmer ส่วนตัว (ไม่ต้องใช้ API)

---
layout: default
---

<span class="badge badge-purple">Part 5 · Mindset</span>

# AI คือ "รุ่นพี่ช่วยเขียนโค้ด" ไม่ใช่เครื่องปั๊มโค้ด

เราสามารถเปิดหน้าเว็บ/แอป Official ของ **ChatGPT**, **Gemini** หรือ **Claude** มาช่วยได้ 3 บทบาทหลัก:

<div class="grid grid-cols-3 gap-4 mt-5">
  <div class="card-blue">
    <div class="text-2xl mb-2">✍️</div>
    <div class="font-bold mb-1">1. ช่วยร่าง & ต่อยอดโค้ด</div>
    <p class="text-sm text-gray-700">บอกความต้องการเป็นภาษาไทย ให้ AI ช่วยเขียนฟังก์ชันใหม่หรือปรับปรุงโค้ดเดิมของเรา</p>
  </div>
  <div class="card-green">
    <div class="text-2xl mb-2">🔍</div>
    <div class="font-bold mb-1">2. ช่วยอธิบายทีละบรรทัด</div>
    <p class="text-sm text-gray-700">เจอโค้ดที่งงก็แปะถามได้เลย สั่งให้อธิบายแบบมือใหม่เข้าใจง่าย พร้อมยกตัวอย่าง</p>
  </div>
  <div class="card-amber">
    <div class="text-2xl mb-2">🛠️</div>
    <div class="font-bold mb-1">3. ช่วยหาบั๊ก (Debug)</div>
    <p class="text-sm text-gray-700">โปรแกรมพัง Error แดงเถือก? ก๊อปโค้ด + ข้อความ Error ไปให้ AI ช่วยวิเคราะห์และชี้จุดแก้</p>
  </div>
</div>

<div class="card mt-5 text-sm text-center">
  <b>หัวใจสำคัญ:</b> เพราะเราเรียนพื้นฐาน Python Part 1–4 มาแล้ว วันนี้เราจึง <b>อ่านโค้ดที่ AI ให้รู้เรื่อง และคุมมันได้!</b>
</div>

---
layout: default
---

<span class="badge badge-purple">Part 5 · Prompting Formula</span>

# สูตรเขียน Prompt ให้ได้โค้ด Python ที่รันผ่านจริง

ใช้สูตร **4 องค์ประกอบ**: `บริบท (Context)` + `เป้าหมาย (Goal)` + `ข้อจำกัด (Constraints)` + `รูปแบบคำตอบ`

<div class="grid grid-cols-2 gap-4 mt-4">
  <div class="card-red">
    <div class="font-bold text-red-700 mb-2">❌ Prompt ที่คลุมเครือ</div>
    <div class="bg-white p-3 rounded border border-red-200 text-sm italic">
      "เขียนโปรแกรมรายรับรายจ่ายด้วย Python ให้หน่อย"
    </div>
    <ul class="text-xs text-red-800 mt-3 space-y-1">
      <li>• AI อาจใช้ Library ซับซ้อนที่เรายังไม่ได้ติดตั้ง</li>
      <li>• โค้ดอาจยาวและยากเกินระดับมือใหม่</li>
      <li>• ไม่รู้ว่าจะเซฟข้อมูลยังไง หรือรันแบบไหน</li>
    </ul>
  </div>

  <div class="card-green">
    <div class="font-bold text-green-700 mb-2">✅ Prompt ที่ดีและชัดเจน</div>
    <div class="bg-white p-3 rounded border border-green-200 text-xs leading-relaxed">
      "ฉันเป็นมือใหม่ Python ใช้ VS Code บน Windows อยากสร้างโปรแกรมรายรับ-รายจ่ายบน Terminal ขอใช้แค่ Python มาตรฐาน (ไม่ต้องลง library เพิ่ม) เก็บข้อมูลลงไฟล์ JSON แบ่งเป็นฟังก์ชันอ่านง่าย และใส่คอมเมนต์ภาษาไทยทุกส่วน"
    </div>
    <ul class="text-xs text-green-800 mt-2 space-y-1">
      <li>• ได้โค้ดที่รันผ่านทันที ไม่มี Error จาก Library</li>
      <li>• อ่านเข้าใจง่าย แก้ไขต่อได้เอง</li>
    </ul>
  </div>
</div>

---
layout: two-cols
---

<span class="badge badge-purple">Part 5 · Explain & Debug</span>

# เทคนิคให้ AI อธิบายโค้ด & แก้บั๊ก

**1. เมื่ออยากเข้าใจโค้ดที่ AI เขียนให้:**

<div class="prompt-box mt-2">
  "ช่วยอธิบายโค้ดนี้ทีละบรรทัดแบบเข้าใจง่ายสำหรับมือใหม่หน่อย ว่าแต่ละบรรทัดทำหน้าที่อะไร:<br>
  [วางโค้ดตรงนี้]"
</div>

**2. เมื่อรันแล้วเจอ Error ใน Terminal:**

<div class="prompt-box mt-2">
  "ฉันรันโค้ด Python นี้แล้วเจอ Error ด้านล่าง ช่วยบอกหน่อยว่าเกิดจากอะไร และต้องแก้ตรงบรรทัดไหนบ้าง:<br>
  โค้ด: [วางโค้ด]<br>
  Error: [ก๊อปข้อความ Error จาก Terminal มาวางทั้งหมด]"
</div>

::right::

<div class="pl-6 mt-12">
  <div class="card">
    <div class="font-bold text-sm mb-2">ตัวอย่าง Error ที่ควรก๊อปไปให้ AI</div>
    <pre class="bg-gray-900 text-red-400 p-3 rounded-lg text-xs font-mono leading-relaxed">Traceback (most recent call last):
  File "app.py", line 12, in &lt;module&gt;
    total = price + 50
TypeError: can only concatenate str
(not "int") to str</pre>
    <p class="text-xs text-gray-600 mt-2">
      💡 <b>ทริค:</b> ก๊อปมาทั้งก้อนตั้งแต่ <code>Traceback</code> จนถึงบรรทัดสุดท้าย AI จะชี้เลขบรรทัดที่ผิดได้แม่นเป๊ะ!
    </p>
  </div>
</div>

---
layout: default
---

<span class="badge badge-purple">Part 5 · Safety Rules</span>

# กฎ 4 ข้อในการใช้ AI เขียนโค้ดอย่างปลอดภัย

<div class="grid grid-cols-2 gap-4 mt-5">
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">1. อ่านก่อนรันเสมอ</div>
    <p class="text-sm text-gray-600">อย่าก๊อปวางแล้วกดรันทันทีโดยไม่อ่าน โดยเฉพาะโค้ดที่ยุ่งเกี่ยวกับการลบไฟล์หรือแก้ไขระบบในเครื่อง</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">2. ห้ามส่งข้อมูลลับให้ AI</div>
    <p class="text-sm text-gray-600">ห้ามวางรหัสผ่าน, ข้อมูลส่วนตัวลูกค้า, เลขบัตรประชาชน หรือข้อมูลลับของบริษัทลงในแชต AI</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">3. ขอให้แก้ทีละอย่าง (Step-by-step)</div>
    <p class="text-sm text-gray-600">อย่าสั่งเพิ่มทีเดียว 10 ฟีเจอร์ ให้เพิ่มทีละ 1 ฟีเจอร์ รันเทสต์ให้ผ่านก่อน แล้วค่อยไปต่อ</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">4. เซฟสำรองก่อนแก้ใหญ่</div>
    <p class="text-sm text-gray-600">ถ้าโค้ดเดิมรันได้อยู่แล้ว ให้ก๊อปไฟล์สำรองไว้ก่อน (เช่น <code>app_v1.py</code>) เผื่อ AI แก้แล้วพังจะได้ย้อนกลับได้</p>
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 5</span>

# เลือก Prompt ที่ดีที่สุดเมื่อโปรแกรม Error!

รันไฟล์ `expense.py` แล้วเกิด `ValueError: could not convert string to float: 'ห้าสิบ'` ข้อใดคือการถาม AI ที่ดีที่สุด?

<div class="grid grid-cols-2 gap-2.5 mt-3 text-xs">
  <div class="card"><b>ก.</b> "โค้ดพัง ช่วยแก้ให้หน่อย"</div>
  <div class="card"><b>ข.</b> "เขียนโปรแกรมใหม่ให้หมดเลย อันนี้รันไม่ได้"</div>
  <div class="card"><b>ค.</b> "รันโค้ดนี้แล้วเจอ <code>ValueError: could not convert string to float: 'ห้าสิบ'</code> [แนบโค้ด] ช่วยอธิบายสาเหตุและแก้ให้ดักกรณีพิมพ์ตัวอักษรด้วย"</div>
  <div class="card"><b>ง.</b> ส่งเฉพาะชื่อไฟล์ <code>expense.py</code> ไปให้ AI เดาเองว่าผิดตรงไหน</div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ค!</b> เพราะให้ทั้ง <b>ข้อความ Error จริง</b> + <b>โค้ดเดิม</b> + <b>เป้าหมายชัดเจน</b> (ให้ดักกรณีพิมพ์ผิดด้วย <code>try/except</code>) ทำให้ AI แก้ได้ตรงจุดและเรายังเข้าใจสาเหตุไปด้วย
</div>

---
layout: section
---

<span class="badge badge-green">Part 6</span>

# Mini-Project: โปรแกรมรายรับ-รายจ่าย

ลงมือสร้าง `expense_tracker.py` ด้วยพื้นฐาน Python แล้วใช้ AI ช่วยต่อยอดฟีเจอร์จริง!

---
layout: default
---

<span class="badge badge-green">Part 6 · Blueprint</span>

# ภาพรวมโปรเจกต์ `expense_tracker.py`

เราจะรวมความรู้ทั้งหมดตั้งแต่ Part 1–4 มาสร้างโปรแกรมที่ใช้งานได้จริงบน Terminal:

<div class="grid grid-cols-3 gap-4 mt-5">
  <div class="card">
    <div class="font-bold text-green-700 mb-1">1. เพิ่มรายการ</div>
    <p class="text-sm text-gray-600">รับชื่อรายการ ประเภท (รายรับ/รายจ่าย) และจำนวนเงิน เก็บเป็น <code>dict</code> ใน <code>list</code></p>
  </div>
  <div class="card">
    <div class="font-bold text-green-700 mb-1">2. ดูสรุปยอด</div>
    <p class="text-sm text-gray-600">วนลูป <code>for</code> แสดงทุกรายการ คำนวณรายรับรวม รายจ่ายรวม และยอดคงเหลือ</p>
  </div>
  <div class="card">
    <div class="font-bold text-green-700 mb-1">3. บันทึกถาวร</div>
    <p class="text-sm text-gray-600">เซฟลงไฟล์ <code>expenses.json</code> อัตโนมัติ ปิดโปรแกรมแล้วเปิดใหม่ข้อมูลไม่หาย!</p>
  </div>
</div>

<div class="card-blue mt-5 text-sm">
  <b>ขั้นที่ 1:</b> สร้างไฟล์ใหม่ชื่อ <code>expense_tracker.py</code> ใน VS Code แล้วนำโค้ดตั้งต้นใน 2 สไลด์ถัดไปลองรันให้ผ่านก่อนครับ
</div>

---
layout: default
---

<span class="badge badge-green">Part 6 · Starter Code (1/2)</span>

# โค้ดตั้งต้น: โหลด/เซฟไฟล์ และเพิ่มรายการ

<div class="grid grid-cols-2 gap-4 mt-3 code-compact">
  <div>
    <div class="text-xs font-bold text-gray-500 mb-1">1) โหลดและบันทึกไฟล์ JSON</div>

```python
import json
import os

FILE_NAME = "expenses.json"

def load_records():
    if not os.path.exists(FILE_NAME):
        return []
    with open(FILE_NAME, "r", encoding="utf-8") as f:
        return json.load(f)

def save_records(records):
    with open(FILE_NAME, "w", encoding="utf-8") as f:
        json.dump(records, f, ensure_ascii=False, indent=2)
```

  </div>
  <div>
    <div class="text-xs font-bold text-gray-500 mb-1">2) ฟังก์ชันเพิ่มรายการใหม่</div>

```python
def add_record(records):
    title = input("ชื่อรายการ: ")
    rec_type = input("ประเภท (1=รายรับ, 2=รายจ่าย): ")
    amount = float(input("จำนวนเงิน (บาท): "))

    records.append({
        "title": title,
        "type": "income" if rec_type == "1" else "expense",
        "amount": amount
    })
    save_records(records)
    print("✅ บันทึกเรียบร้อย!\n")
```

  </div>
</div>

---
layout: default
---

<span class="badge badge-green">Part 6 · Starter Code (2/2)</span>

# โค้ดตั้งต้น: สรุปยอด และเมนูหลัก

<div class="grid grid-cols-2 gap-4 mt-3 code-compact">
  <div>
    <div class="text-xs font-bold text-gray-500 mb-1">3) ฟังก์ชันแสดงสรุปยอด</div>

```python
def show_summary(records):
    if not records:
        print("ยังไม่มีรายการครับ\n")
        return

    income = sum(r["amount"] for r in records if r["type"] == "income")
    expense = sum(r["amount"] for r in records if r["type"] == "expense")

    print("\n--- รายการทั้งหมด ---")
    for i, r in enumerate(records, 1):
        sign = "+" if r["type"] == "income" else "-"
        print(f"{i}. {r['title']} : {sign}{r['amount']:,.2f} บาท")

    print(f"รายรับ: {income:,.2f} | รายจ่าย: {expense:,.2f}")
    print(f"คงเหลือ: {income - expense:,.2f} บาท\n")
```

  </div>
  <div>
    <div class="text-xs font-bold text-gray-500 mb-1">4) เมนูหลักของโปรแกรม</div>

```python
records = load_records()

while True:
    print("=== โปรแกรมรายรับ-รายจ่าย ===")
    print("1. เพิ่มรายการ  2. ดูสรุปยอด  3. ออก")
    choice = input("เลือกเมนู (1-3): ")

    if choice == "1":
        add_record(records)
    elif choice == "2":
        show_summary(records)
    elif choice == "3":
        print("ขอบคุณที่ใช้งานครับ!")
        break
```

  </div>
</div>

---
layout: default
---

<span class="badge badge-green">Part 6 · AI Workshop Challenge</span>

# โจทย์ลงมือทำ: ใช้ AI ช่วยต่อยอดฟีเจอร์!

เปิด **ChatGPT / Gemini / Claude** วางโค้ด `expense_tracker.py` ของเรา แล้วลองเลือกต่อยอดอย่างน้อย **1–2 ภารกิจ**:

<div class="grid grid-cols-3 gap-4 mt-4">
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">⭐ ระดับง่าย</div>
    <p class="text-sm text-gray-700">เพิ่ม <b>วันที่อัตโนมัติ</b> และ <b>หมวดหมู่</b> (เช่น อาหาร, เดินทาง, อื่นๆ) พร้อมกัน Error เวลาผู้ใช้พิมพ์จำนวนเงินผิด</p>
  </div>
  <div class="card-blue">
    <div class="font-bold text-blue-700 mb-1">⭐⭐ ระดับกลาง</div>
    <p class="text-sm text-gray-700">เพิ่มเมนู <b>ลบรายการตามลำดับเลข</b> และเมนู <b>ค้นหารายการจากชื่อ</b></p>
  </div>
  <div class="card-amber">
    <div class="font-bold text-amber-800 mb-1">⭐⭐⭐ ระดับท้าทาย</div>
    <p class="text-sm text-gray-700">เพิ่มเมนู <b>Export เป็นไฟล์ CSV</b> เพื่อนำไปเปิดดูต่อใน Microsoft Excel / Google Sheets ได้เลย!</p>
  </div>
</div>

<div class="prompt-box mt-4 text-xs">
  <b>ตัวอย่าง Prompt ตั้งต้น:</b> "นี่คือโค้ด Python โปรแกรมรายรับ-รายจ่ายของฉัน [วางโค้ด] ช่วยเพิ่มฟีเจอร์ [ระบุฟีเจอร์ที่เลือก] โดยใช้แค่ Python มาตรฐาน อธิบายจุดที่เพิ่มให้เข้าใจง่าย และแสดงโค้ดฉบับเต็มให้หน่อย"
</div>

---
layout: center
class: text-center
---

<span class="badge badge-green">Wrap Up · รอบที่ 1</span>

# ยินดีด้วย! จบรอบที่ 1 แล้ว 🎉

<div class="grid grid-cols-3 gap-4 mt-5 text-left">
  <div class="card">
    <div class="font-bold text-blue-600 mb-1">สิ่งที่คุณทำได้ในรอบที่ 1</div>
    <p class="text-xs text-gray-600">ติดตั้ง Python + VS Code, เขียนตัวแปร เงื่อนไข ลูป ลิสต์ ดิกชันนารี ฟังก์ชัน และเซฟไฟล์ JSON</p>
  </div>
  <div class="card">
    <div class="font-bold text-purple-600 mb-1">พลังเสริมจาก AI</div>
    <p class="text-xs text-gray-600">รู้วิธีสั่ง ChatGPT / Gemini / Claude ให้ช่วยเขียน อธิบาย และแก้บั๊กโค้ด Python อย่างปลอดภัย</p>
  </div>
  <div class="card">
    <div class="font-bold text-green-600 mb-1">พร้อมลุยต่อรอบที่ 2</div>
    <p class="text-xs text-gray-600">วันต่อไปเราจะอัปเกรดโปรแกรมให้กัน Error ได้ ใช้ วันที่/โมดูล และติดตั้ง Library ภายนอกด้วย <code>pip</code>!</p>
  </div>
</div>

<div class="mt-6 text-sm text-gray-500">
  คำถามเพิ่มเติมของรอบที่ 1? ถามได้เลยครับ · แล้วพบกันใหม่รอบถัดไป!
</div>

---
layout: center
class: text-center
---

<span class="badge badge-amber">⏸️ หน้าคั่นระหว่างรอบ</span>

# สิ้นสุดเนื้อหารอบที่ 1 (3 ชั่วโมง)

<div class="card-amber max-w-xl mx-auto mt-5 text-sm">
  <b>สำหรับผู้สอน / ผู้เรียน:</b> หยุดสไลด์วันนี้ไว้ที่หน้านี้ได้เลยครับ<br>
  เลื่อนสไลด์หน้าถัดไปเมื่อเริ่มเรียน <b>รอบที่ 2 (วันต่อไป · 3 ชั่วโมง)</b>
</div>

<div class="grid grid-cols-4 gap-2.5 max-w-2xl mx-auto mt-5 text-xs text-gray-600">
  <div class="card"><b>Part 7</b><br>Tuples, Sets, None &amp; Match</div>
  <div class="card"><b>Part 8</b><br>Try...Except &amp; Modules</div>
  <div class="card"><b>Part 9</b><br>PIP &amp; VirtualEnv</div>
  <div class="card-green"><b>Part 10</b><br>Mini-Project v2</div>
</div>

---
layout: section
---

<span class="badge badge-purple">รอบที่ 2 · วันต่อไป (3 ชั่วโมง)</span>

# Python ระดับใช้งานจริง & ต่อยอดด้วย AI

เติมหัวข้อสำคัญที่คนเขียน Python ต้องรู้ เพื่อสร้างโปรแกรมที่เสถียรและใช้งานได้จริงในงานประจำวัน

---
layout: default
---

<span class="badge badge-purple">รอบที่ 2 · Roadmap (3 ชั่วโมง)</span>

# เส้นทางการเรียนรู้ — รอบที่ 2

<div class="grid grid-cols-2 gap-3.5 mt-4">
  <div class="card">
    <div class="font-bold text-blue-600">Part 7 · ข้อมูล &amp; เงื่อนไขเพิ่มเติม (45 นาที)</div>
    <div class="text-sm text-gray-600 mt-1"><code>tuple</code>, <code>set</code>, <code>None</code>, String/List Slicing, <code>match / case</code> + Quiz</div>
  </div>
  <div class="card">
    <div class="font-bold text-blue-600">Part 8 · กันโปรแกรมพัง &amp; โมดูลมาตรฐาน (50 นาที)</div>
    <div class="text-sm text-gray-600 mt-1"><code>try / except</code>, <code>Modules</code>, <code>datetime</code>, <code>math</code>, <code>RegEx</code> + Quiz</div>
  </div>
  <div class="card-blue">
    <div class="font-bold text-blue-700">Part 9 · Library ภายนอก (35 นาที)</div>
    <div class="text-sm text-gray-700 mt-1">ติดตั้งแพ็กเกจด้วย <code>pip</code> และแยกโปรเจกต์ด้วย <code>VirtualEnv (.venv)</code> + Quiz</div>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700">Part 10 · Mini-Project v2 (50 นาที)</div>
    <div class="text-sm text-gray-700 mt-1">อัปเกรด <code>expense_tracker.py</code> ให้กันพัง ลงวันที่อัตโนมัติ และ Export Excel ด้วย AI</div>
  </div>
</div>

---
layout: section
---

<span class="badge">Part 7</span>

# ข้อมูล & เงื่อนไขเพิ่มเติมที่ต้องรู้

รู้จัก `Tuples`, `Sets`, `None`, เทคนิคจัดการข้อความ/ลิสต์ และ `match / case`

---
layout: two-cols
---

<span class="badge">Part 7 · Tuples &amp; Sets</span>

# `Tuple` (ห้ามแก้) และ `Set` (ไม่ซ้ำ)

นอกจาก `list` `[ ]` ยังมีกลุ่มข้อมูลอีก 2 แบบที่เจอบ่อยในโค้ดจริง:

```python
# 1. Tuple ใช้ () — เก็บค่าคงที่ที่ไม่อยากให้ใครแก้
colors = ("แดง", "เขียว", "น้ำเงิน")
print(colors[0])  # แดง
# colors[0] = "ดำ"  <-- Error! แก้ค่าไม่ได้

# 2. Set ใช้ {} — เก็บค่าไม่ซ้ำกัน (ตัดตัวซ้ำให้อัตโนมัติ)
categories = {"อาหาร", "เดินทาง", "อาหาร", "ช้อปปิ้ง"}
print(categories)
# ผลลัพธ์: {'อาหาร', 'เดินทาง', 'ช้อปปิ้ง'}
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>เมื่อไหร่ใช้ <code>tuple</code>?</b><br>
    เก็บข้อมูลที่ตายตัว ไม่ควรเปลี่ยน เช่น พิกัด <code>(lat, lng)</code>, ชื่อวันในสัปดาห์, ค่าสี RGB
  </div>
  <div class="card-blue">
    <b>เมื่อไหร่ใช้ <code>set</code>?</b><br>
    อยาก <b>ลบข้อมูลซ้ำ</b> ออกจาก list แบบไวๆ แค่ครอบด้วย <code>set(my_list)</code>!
  </div>
  <div class="card-amber text-xs">
    ⚠️ <code>set</code> ไม่มีลำดับ (อ้างอิงด้วย <code>[0]</code> ไม่ได้) แต่เช็กว่ามีข้อมูลอยู่ไหม (<code>"อาหาร" in categories</code>) ได้เร็วมาก!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 7 · None</span>

# ค่าว่าง `None` ใน Python

`None` แปลว่า **"ยังไม่มีค่า / ว่างเปล่า"** (ไม่ใช่ `0` และไม่ใช่ข้อความว่าง `""`)

```python
# ตัวอย่างฟังก์ชันค้นหารายการ
def find_item(records, keyword):
    for r in records:
        if keyword in r["title"]:
            return r
    return None  # หาไม่เจอ ให้คืนค่า None

result = find_item(records, "กาแฟ")

if result is None:
    print("ไม่พบรายการที่ค้นหา")
else:
    print(f"เจอแล้ว: {result['title']}")
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>วิธีเช็กค่า <code>None</code> ที่ถูกต้อง</b>
    <ul class="mt-1 space-y-1 text-gray-700">
      <li>✅ ใช้ <code>if x is None:</code></li>
      <li>✅ ใช้ <code>if x is not None:</code></li>
      <li>⚠️ เลี่ยงการใช้ <code>== None</code></li>
    </ul>
  </div>
  <div class="card-green text-xs">
    <b>เกร็ดความรู้:</b> ฟังก์ชันที่ไม่ได้เขียน <code>return</code> จะคืนค่า <code>None</code> กลับมาให้อัตโนมัติเสมอ!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 7 · String &amp; List Tricks</span>

# เทคนิคจัดการ `String` & `List` ที่ใช้ทุกวัน

**1. ทำความสะอาดข้อความจาก `input()`**

```python
raw = "  ค่ากาแฟเย็น  "
clean = raw.strip()          # ตัดช่องว่างหัว-ท้าย -> "ค่ากาแฟเย็น"
lower = "YES".lower()        # แปลงเป็นตัวเล็ก -> "yes"

# แยกข้อความด้วยลูกน้ำเป็น list
tags = "อาหาร,เดินทาง,ที่พัก".split(",")
# -> ['อาหาร', 'เดินทาง', 'ที่พัก']
```

**2. ตัดแบ่งข้อมูลด้วย Slicing `[start:stop]`**

```python
nums = [10, 20, 30, 40, 50]
print(nums[0:3])   # [10, 20, 30] (3 ตัวแรก)
print(nums[-2:])   # [40, 50]     (2 ตัวสุดท้าย)
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card-blue">
    <b>ทำไม <code>.strip().lower()</code> ถึงสำคัญมาก?</b><br>
    เวลาผู้ใช้เผลอพิมพ์ <code>" Q "</code> หรือ <code>"Yes "</code> โปรแกรมจะไม่พลาดเงื่อนไขเพราะช่องว่างหรือตัวพิมพ์ใหญ่!
  </div>
  <div class="card">
    <b>Method ข้อความยอดฮิต</b>
    <ul class="mt-1 text-xs font-mono space-y-1 text-gray-700">
      <li><code>.strip()</code> — ตัดเว้นวรรคหัว-ท้าย</li>
      <li><code>.lower()</code> / <code>.upper()</code> — ตัวเล็ก/ใหญ่</li>
      <li><code>.replace("เก่า", "ใหม่")</code> — แทนที่คำ</li>
      <li><code>.split(",")</code> — แยกคำเป็น list</li>
    </ul>
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 7 · Match / Case</span>

# แยกหลายทางเลือกด้วย `match / case`

ตั้งแต่ Python 3.10+ ใช้ `match / case` แทน `if / elif` ยาวๆ ได้ (เหมาะกับเมนูโปรแกรมมาก!)

```python
choice = input("เลือกเมนู (1-4): ").strip()

match choice:
    case "1":
        print("เพิ่มรายการใหม่")
    case "2":
        print("ดูสรุปยอดทั้งหมด")
    case "3":
        print("ค้นหารายการ")
    case "4":
        print("ออกจากโปรแกรม")
    case _:
        print("กรุณาเลือกเลข 1-4 เท่านั้น")
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>สังเกต <code>case _:</code> ด้านล่างสุด</b><br>
    เครื่องหมาย <code>_</code> ทำหน้าที่เหมือน <code>else</code> — คือจับทุกกรณีที่ไม่ตรงกับด้านบนเลย
  </div>
  <div class="card-green text-xs">
    <b>เลือกใช้อะไรดี?</b><br>
    • เทียบค่าตรงๆ หลายกรณี (เช่น เมนู 1–5) → ใช้ <code>match / case</code> อ่านง่ายมาก<br>
    • เทียบช่วงตัวเลข (เช่น <code>score >= 80</code>) → ใช้ <code>if / elif / else</code>
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 7</span>

# โค้ดด้านล่างนี้จะแสดงผลลัพธ์เป็นตัวเลขกี่ตัว?

```python
tags = ["อาหาร", "เดินทาง", "อาหาร", "กาแฟ", "เดินทาง"]
unique_tags = set(tags)
print(len(unique_tags))
```

<div class="grid grid-cols-2 gap-2.5 mt-3 text-sm">
  <div class="card"><b>ก.</b> <code>2</code></div>
  <div class="card"><b>ข.</b> <code>3</code></div>
  <div class="card"><b>ค.</b> <code>5</code></div>
  <div class="card"><b>ง.</b> Error เพราะแปลง list เป็น set ไม่ได้</div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ข (<code>3</code>)!</b> เพราะ <code>set(tags)</code> จะตัดคำที่ซ้ำกันออก เหลือเพียง <code>{'อาหาร', 'เดินทาง', 'กาแฟ'}</code> จำนวน 3 ตัวครับ
</div>

---
layout: section
---

<span class="badge">Part 8</span>

# กันโปรแกรมพัง & โมดูลมาตรฐาน

ดัก Error ด้วย `try / except`, จัดระเบียบโค้ดด้วย `Modules`, ใช้วันที่ `datetime`, `math` และรู้จัก `RegEx`

---
layout: two-cols
---

<span class="badge">Part 8 · Try / Except</span>

# กันโปรแกรมเด้งปิดด้วย `try / except`

ถ้าผู้ใช้พิมพ์ `"ห้าสิบ"` แทน `50` โปรแกรมปกติจะพังทันที — เราดักไว้ด้วย `try / except` ได้!

```python
while True:
    try:
        amount = float(input("จำนวนเงิน (บาท): "))
        break  # แปลงเป็นตัวเลขผ่าน -> ออกจากลูป
    except ValueError:
        print("❌ กรุณาพิมพ์เป็นตัวเลขเท่านั้นครับ")

print(f"บันทึกยอด {amount:,.2f} บาทสำเร็จ!")
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>โครงสร้างการทำงาน</b>
    <ul class="mt-1 space-y-1 text-gray-700">
      <li><code>try:</code> — โค้ดที่อาจเกิด Error</li>
      <li><code>except:</code> — สิ่งที่ให้ทำแทนเมื่อเกิด Error</li>
      <li><code>finally:</code> — ทำเสมอไม่ว่าจะพังหรือไม่ (ใส่หรือไม่ใส่ก็ได้)</li>
    </ul>
  </div>
  <div class="card-amber text-xs">
    <b>Error ยอดฮิตที่ควรดัก:</b> <code>ValueError</code> (แปลงตัวเลขไม่ได้), <code>FileNotFoundError</code> (หาไฟล์ไม่เจอ), <code>ZeroDivisionError</code> (หารด้วย 0)
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 8 · Modules</span>

# จัดระเบียบโค้ดด้วย `Modules` (`import`)

โมดูลก็คือไฟล์ `.py` ที่รวมฟังก์ชันไว้ให้เราดึงมาใช้ได้ โดยไม่ต้องเขียนใหม่ทั้งหมด

```python
# 1. ดึงโมดูลมาตรฐานที่มาพร้อม Python
import json
from os import path

# 2. แยกไฟล์โค้ดของตัวเองได้ด้วย!
# สมมติสร้างไฟล์ชื่อ helper.py ที่มีฟังก์ชัน format_baht()
import helper

print(helper.format_baht(1500))  # 1,500.00 บาท
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>3 วิธีเขียน <code>import</code> ที่เจอบ่อย</b>
    <ul class="mt-1 text-xs font-mono space-y-1 text-gray-700">
      <li><code>import math</code> → เรียก <code>math.sqrt(16)</code></li>
      <li><code>from math import sqrt</code> → เรียก <code>sqrt(16)</code></li>
      <li><code>import datetime as dt</code> → ตั้งชื่อย่อให้สั้นลง</li>
    </ul>
  </div>
  <div class="card-blue text-xs">
    💡 เมื่อโปรเจกต์เริ่มยาวเกิน 100 บรรทัด การแยกไฟล์เป็นโมดูลย่อย (เช่น <code>storage.py</code>, <code>menu.py</code>) จะทำให้ทั้งเราและ AI อ่าน-แก้โค้ดได้ง่ายขึ้นมาก!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 8 · Dates</span>

# จัดการวันที่และเวลาด้วย `datetime`

ใช้ประทับวันที่อัตโนมัติให้รายการรายรับ-รายจ่าย หรือตั้งชื่อไฟล์ตามวันที่ได้ทันที

```python
from datetime import datetime

# ดึงวัน-เวลาปัจจุบัน
now = datetime.now()

# จัดรูปแบบเป็นข้อความอ่านง่ายด้วย strftime
date_str = now.strftime("%Y-%m-%d")
time_str = now.strftime("%d/%m/%Y %H:%M")

print("วันที่:", date_str)    # เช่น 2026-12-19
print("เวลา:", time_str)     # เช่น 19/12/2026 09:30
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>รหัสรูปแบบ <code>strftime</code> ที่ใช้บ่อย</b>
    <div class="grid grid-cols-2 gap-1 font-mono text-xs mt-1.5 text-gray-700">
      <div><code>%Y</code> ปี 4 หลัก</div>
      <div><code>%m</code> เดือน (01–12)</div>
      <div><code>%d</code> วัน (01–31)</div>
      <div><code>%H</code> ชั่วโมง (00–23)</div>
      <div><code>%M</code> นาที (00–59)</div>
      <div><code>%S</code> วินาที (00–59)</div>
    </div>
  </div>
  <div class="card-green text-xs">
    💡 รูปแบบ <code>YYYY-MM-DD</code> (เช่น <code>2026-12-19</code>) เรียงลำดับจากเก่าไปใหม่ได้ตรงเป๊ะที่สุด!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 8 · Math &amp; RegEx</span>

# `math` และ `RegEx (re)` ฉบับใช้จริง

**1. `math` — คำนวณทางคณิตศาสตร์**

```python
import math

print(math.ceil(4.2))    # ปัดขึ้น -> 5
print(math.floor(4.9))   # ปัดลง  -> 4
print(math.sqrt(25))     # รากที่สอง -> 5.0
```

**2. `re` (RegEx) — ตรวจรูปแบบข้อความ (เช่น เบอร์โทร/อีเมล)**

```python
import re

phone = "081-234-5678"
# เช็กรูปแบบเบอร์โทร XXX-XXX-XXXX
if re.match(r"^\d{3}-\d{3}-\d{4}$", phone):
    print("✅ รูปแบบเบอร์โทรถูกต้อง")
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card-blue">
    <b>มือใหม่ต้องท่อง RegEx ไหม?</b><br>
    <b>ไม่ต้องท่องเลยครับ!</b> แค่รู้ว่ามีโมดูล <code>re</code> ไว้ตรวจ/ดึงข้อความตามแพตเทิร์น แล้วสั่งให้ <b>ChatGPT / Gemini / Claude</b> ช่วยเขียนและอธิบาย Pattern ให้เราได้เลย!
  </div>
  <div class="prompt-box text-xs">
    "ช่วยเขียน RegEx ใน Python ด้วยโมดูล <code>re</code> สำหรับเช็กว่าข้อความเป็นอีเมลที่ถูกต้องหรือไม่ พร้อมตัวอย่างทดสอบ 3 เคส"
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 8</span>

# ถ้าอยากกันไม่ให้โปรแกรมพังตอนผู้ใช้พิมพ์ `"abc"` ลงใน `int(input())` ควรใช้โครงสร้างใด?

<div class="grid grid-cols-2 gap-2.5 mt-4 text-sm">
  <div class="card"><b>ก.</b> <code>if / else</code> ครอบบรรทัด <code>int()</code></div>
  <div class="card"><b>ข.</b> <code>try / except ValueError</code></div>
  <div class="card"><b>ค.</b> <code>for / in range()</code></div>
  <div class="card"><b>ง.</b> <code>import math</code></div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ข!</b> เมื่อ <code>int("abc")</code> แปลงไม่ได้ Python จะโยน <code>ValueError</code> การใช้ <code>try / except ValueError</code> จะจับ Error ไว้แล้วแสดงข้อความเตือนแทนที่โปรแกรมจะเด้งปิดครับ
</div>

---
layout: center
class: text-center
---

<span class="badge badge-amber">☕ พักเบรก · รอบที่ 2</span>

# พักเบรก 15 นาที

<div class="card max-w-lg mx-auto mt-5 text-sm text-gray-700">
  พักสายตาหรือทบทวน <code>try / except</code> และ <code>datetime</code> กันก่อนนะครับ<br>
  <b>กลับมาเจอกันอีก 15 นาที</b> เพื่อลุยต่อ <b>Part 9–10 (PIP, VirtualEnv &amp; Mini-Project v2)</b>
</div>

---
layout: section
---

<span class="badge badge-blue">Part 9</span>

# โลกของ Library ภายนอก (`PIP` & `VirtualEnv`)

ติดตั้งเครื่องมือสำเร็จรูปจากนักพัฒนาทั่วโลกมาใช้ในโปรเจกต์ของเราอย่างเป็นระเบียบ

---
layout: two-cols
---

<span class="badge badge-blue">Part 9 · PIP</span>

# ติดตั้ง Library เพิ่มด้วย `pip`

Python มีคลังแพ็กเกจฟรีนับแสนตัวที่ **PyPI** (`pypi.org`) ติดตั้งผ่าน Terminal ได้ในบรรทัดเดียว:

```bash
# ติดตั้ง Library สำหรับสร้าง/อ่านไฟล์ Excel
pip install openpyxl

# ดูรายการแพ็กเกจทั้งหมดที่ติดตั้งไว้
pip list

# ถอนการติดตั้ง
pip uninstall openpyxl
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>Library ยอดฮิตสำหรับต่อยอดงานจริง</b>
    <ul class="mt-1.5 text-xs space-y-1.5 text-gray-700">
      <li><code>openpyxl</code> — อ่าน/เขียนไฟล์ Excel (<code>.xlsx</code>)</li>
      <li><code>requests</code> — ดึงข้อมูลจากเว็บไซต์ / API</li>
      <li><code>pandas</code> — วิเคราะห์และสรุปตารางข้อมูลขนาดใหญ่</li>
      <li><code>python-docx</code> — สร้างไฟล์ Word อัตโนมัติ</li>
    </ul>
  </div>
  <div class="card-amber text-xs">
    💡 <b>Tip:</b> ถ้า AI เขียนโค้ดที่มี <code>import ...</code> แล้วขึ้น <code>ModuleNotFoundError</code> แปลว่าต้อง <code>pip install ชื่อแพ็กเกจ</code> ก่อนครับ
  </div>
</div>

---
layout: two-cols
---

<span class="badge badge-blue">Part 9 · VirtualEnv</span>

# แยกสภาพแวดล้อมโปรเจกต์ด้วย `venv`

**Virtual Environment** คือการสร้าง "ห้องแยก" สำหรับเก็บแพ็กเกจของแต่ละโปรเจกต์ ไม่ให้เวอร์ชันตีกัน

```bash
# 1. สร้างห้องแยกชื่อ .venv ในโฟลเดอร์โปรเจกต์
python -m venv .venv

# 2. เปิดใช้งาน (Windows PowerShell)
.venv\Scripts\Activate.ps1

# 2. เปิดใช้งาน (macOS / Linux)
source .venv/bin/activate

# 3. บันทึกรายชื่อแพ็กเกจไว้ให้คนอื่นลงตามได้
pip freeze > requirements.txt
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card-green">
    <b>เช็กยังไงว่าเข้า <code>.venv</code> แล้ว?</b><br>
    ด้านหน้าบรรทัดใน Terminal จะมีคำว่า <code>(.venv)</code> โผล่ขึ้นมาครับ
  </div>
  <div class="card">
    <b>เอาไฟล์ <code>requirements.txt</code> ไปทำอะไร?</b><br>
    เวลาย้ายเครื่องหรือส่งโปรเจกต์ให้เพื่อน แค่รันคำสั่งเดียว:<br>
    <code class="text-xs">pip install -r requirements.txt</code>
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 9</span>

# ถ้า AI เขียนโค้ดที่มีบรรทัด `import openpyxl` แล้วรันเจอ `ModuleNotFoundError: No module named 'openpyxl'` ต้องแก้ยังไง?

<div class="grid grid-cols-2 gap-2.5 mt-4 text-sm">
  <div class="card"><b>ก.</b> ลบบรรทัด <code>import openpyxl</code> ทิ้ง</div>
  <div class="card"><b>ข.</b> รันคำสั่ง <code>pip install openpyxl</code> ใน Terminal</div>
  <div class="card"><b>ค.</b> รีสตาร์ตเครื่องคอมพิวเตอร์แล้วรันใหม่</div>
  <div class="card"><b>ง.</b> เปลี่ยนชื่อไฟล์เป็น <code>openpyxl.py</code></div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ข!</b> <code>ModuleNotFoundError</code> แปลว่ายังไม่ได้ติดตั้ง Library ภายนอกตัวนั้นลงในเครื่อง/venv แค่รัน <code>pip install openpyxl</code> ก็ใช้งานได้ทันทีครับ
</div>

---
layout: section
---

<span class="badge badge-green">Part 10</span>

# Mini-Project v2: อัปเกรดให้พร้อมใช้จริง!

รวมพลังความรู้รอบที่ 2 (`try/except`, `datetime`, `set`, `pip`) + AI อัปเกรด `expense_tracker.py`

---
layout: default
---

<span class="badge badge-green">Part 10 · Workshop รอบที่ 2</span>

# โจทย์ลงมือทำ: อัปเกรด `expense_tracker.py` → เวอร์ชัน 2

เปิดโปรเจกต์เดิมจากรอบที่ 1 แล้วใช้ความรู้รอบที่ 2 + **ChatGPT / Gemini / Claude** อัปเกรดให้ครบทั้ง 4 จุด:

<div class="grid grid-cols-2 gap-3 mt-3">
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">1. กันโปรแกรมพังด้วย <code>try / except</code></div>
    <p class="text-xs text-gray-600">ถ้าผู้ใช้พิมพ์จำนวนเงินผิดเป็นตัวอักษร ให้แจ้งเตือนแล้วถามใหม่แทนที่จะเด้งปิด</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">2. ลงวันที่อัตโนมัติด้วย <code>datetime</code></div>
    <p class="text-xs text-gray-600">บันทึกรูปแบบ <code>YYYY-MM-DD</code> กำกับทุกรายการและแสดงในหน้าสรุปยอด</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">3. เพิ่มหมวดหมู่ &amp; สรุปด้วย <code>set</code></div>
    <p class="text-xs text-gray-600">ดึงหมวดหมู่ที่ไม่ซ้ำกันด้วย <code>set</code> แล้วสรุปยอดรวมแยกตามแต่ละหมวด</p>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">4. Export เป็นไฟล์ Excel (<code>.xlsx</code>)</div>
    <p class="text-xs text-gray-700">สร้าง <code>.venv</code> → <code>pip install openpyxl</code> แล้วให้ AI ช่วยเพิ่มเมนูส่งออกเป็นไฟล์ Excel!</p>
  </div>
</div>

<div class="prompt-box mt-3 text-xs">
  <b>ตัวอย่าง Prompt:</b> "นี่คือโค้ด <code>expense_tracker.py</code> ของฉัน [วางโค้ด] ช่วยอัปเกรดให้: 1) ดัก <code>ValueError</code> ด้วย <code>try/except</code> 2) บันทึกวันที่อัตโนมัติด้วย <code>datetime</code> 3) เพิ่มเมนู Export เป็น <code>expenses.xlsx</code> ด้วย <code>openpyxl</code> ขอโค้ดอ่านง่ายพร้อมคอมเมนต์ภาษาไทย"
</div>

---
layout: center
class: text-center
---

<span class="badge badge-green">Wrap Up · รอบที่ 2</span>

# ยินดีด้วย! จบรอบที่ 2 แล้ว 🎉

<div class="grid grid-cols-3 gap-4 mt-5 text-left">
  <div class="card">
    <div class="font-bold text-blue-600 mb-1">รอบที่ 1 (พื้นฐานแกนหลัก)</div>
    <p class="text-xs text-gray-600">ตัวแปร, ชนิดข้อมูล, เงื่อนไข, ลูป, List/Dict, ฟังก์ชัน, JSON และการใช้ AI ช่วยเขียน-แก้โค้ด</p>
  </div>
  <div class="card">
    <div class="font-bold text-purple-600 mb-1">รอบที่ 2 (ระดับใช้งานจริง)</div>
    <p class="text-xs text-gray-600">Tuples/Sets/None, String Slicing, match/case, Try/Except, Modules, Dates, RegEx, PIP &amp; venv</p>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">พร้อมลุยต่อรอบที่ 3</div>
    <p class="text-xs text-gray-700">วันต่อไปเราจะเรียนรู้ <b>Python Classes &amp; OOP</b> เพื่อจัดโครงสร้างโปรเจกต์ขนาดใหญ่ให้เป็นระบบมืออาชีพ!</p>
  </div>
</div>

<div class="mt-6 text-sm text-gray-500">
  คำถามเพิ่มเติมของรอบที่ 2? ถามได้เลยครับ · แล้วพบกันใหม่รอบที่ 3!
</div>

---
layout: center
class: text-center
---

<span class="badge badge-amber">⏸️ หน้าคั่นระหว่างรอบ</span>

# สิ้นสุดเนื้อหารอบที่ 2 (3 ชั่วโมง)

<div class="card-amber max-w-xl mx-auto mt-5 text-sm">
  <b>สำหรับผู้สอน / ผู้เรียน:</b> หยุดสไลด์วันนี้ไว้ที่หน้านี้ได้เลยครับ<br>
  เลื่อนสไลด์หน้าถัดไปเมื่อเริ่มเรียน <b>รอบที่ 3 (วันต่อไป · Python Classes &amp; OOP)</b>
</div>

<div class="grid grid-cols-3 gap-3 max-w-2xl mx-auto mt-5 text-xs text-gray-600">
  <div class="card"><b>Part 11</b><br>OOP, Classes, <code>__init__</code>, <code>self</code>, Properties, Methods &amp; Magic Methods</div>
  <div class="card"><b>Part 12</b><br>Inheritance, Polymorphism, Encapsulation &amp; Inner Classes</div>
  <div class="card-green"><b>Part 13</b><br>Mini-Project v3 (OOP + AI)</div>
</div>

---
layout: section
---

<span class="badge badge-purple">รอบที่ 3 · วันต่อไป (3 ชั่วโมง)</span>

# Python Classes & OOP

ออกแบบโค้ดเชิงวัตถุ (Object-Oriented Programming) ให้เป็นระเบียบ ขยายต่อได้ง่าย และอ่านโค้ดระดับโปรออก

---
layout: default
---

<span class="badge badge-purple">รอบที่ 3 · Roadmap (3 ชั่วโมง)</span>

# เส้นทางการเรียนรู้ — รอบที่ 3 (Python Classes)

<div class="grid grid-cols-3 gap-4 mt-5">
  <div class="card">
    <div class="font-bold text-blue-600 mb-1">Part 11 · พื้นฐาน Class (75 นาที)</div>
    <p class="text-xs text-gray-600">OOP, Classes/Objects, <code>__init__</code>, <code>self</code>, Class Properties, Class Methods, Magic Methods + Quiz</p>
  </div>
  <div class="card-blue">
    <div class="font-bold text-blue-700 mb-1">Part 12 · เสาหลัก OOP (65 นาที)</div>
    <p class="text-xs text-gray-700">Inheritance (สืบทอด), Polymorphism (หลายรูป), Encapsulation (ห่อหุ้มข้อมูล), Inner Classes + Quiz</p>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">Part 13 · Mini-Project v3 (40 นาที)</div>
    <p class="text-xs text-gray-700">ให้ AI ช่วย Refactor โปรแกรม <code>expense_tracker.py</code> เป็นโครงสร้าง OOP แบบมืออาชีพ</p>
  </div>
</div>

---
layout: section
---

<span class="badge">Part 11</span>

# พื้นฐาน OOP & การสร้าง Class

เปลี่ยนจาก `dict` กระจัดกระจาย มาสร้าง "พิมพ์เขียว" ที่รวมทั้งข้อมูลและพฤติกรรมไว้ด้วยกัน

---
layout: default
---

<span class="badge">Part 11 · Python OOP</span>

# OOP (Object-Oriented Programming) คืออะไร?

คือแนวคิดการเขียนโปรแกรมโดยมองทุกอย่างเป็น **"วัตถุ (Object)"** ที่มี **ข้อมูล (Attributes)** และ **การกระทำ (Methods)** อยู่ในก้อนเดียวกัน

<div class="grid grid-cols-2 gap-4 mt-4">
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">📐 Class = พิมพ์เขียว (Blueprint)</div>
    <p class="text-sm text-gray-600">แบบแปลนกำหนดว่า "รายการเงิน (<code>Transaction</code>)" ต้องมีชื่อ จำนวนเงิน และทำอะไรได้บ้าง</p>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">📦 Object = ชิ้นงานจริง (Instance)</div>
    <p class="text-sm text-gray-700">รายการที่สร้างจากพิมพ์เขียว เช่น <code>t1 = ค่ากาแฟ 60 บาท</code>, <code>t2 = เงินเดือน 25,000 บาท</code></p>
  </div>
</div>

<div class="card-blue mt-4 text-sm">
  <b>ทำไมต้องเรียน OOP?</b> โค้ดส่วนใหญ่ในโลกจริงและ Library ที่เรา <code>pip install</code> (เช่น <code>openpyxl</code>, <code>pandas</code>) ล้วนสร้างด้วย Class ทั้งหมด — อ่าน OOP ออก = ใช้ Library และคุม AI ได้คล่องขึ้นมาก!
</div>

---
layout: two-cols
---

<span class="badge">Part 11 · Classes / Objects</span>

# สร้าง `Class` และ `Object` แรก

ใช้คำสั่ง `class` ตามด้วยชื่อคลาส (นิยมใช้ตัวใหญ่ขึ้นต้นแบบ **PascalCase** เช่น `Transaction`)

```python
# 1. สร้างพิมพ์เขียว (Class)
class Coffee:
    shop = "POS Cafe"
    price = 60

# 2. สร้างชิ้นงานจริง (Object) จาก Class
cup1 = Coffee()
cup2 = Coffee()

print(cup1.shop)   # POS Cafe
print(cup2.price)  # 60
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>จุดสังเกต</b>
    <ul class="mt-1 space-y-1 text-gray-700">
      <li>สร้าง Object โดยเรียกชื่อคลาสพร้อมวงเล็บ <code>Coffee()</code></li>
      <li>เข้าถึงข้อมูลข้างในด้วยจุด <code>.</code> เช่น <code>cup1.price</code></li>
      <li>สร้างกี่ Object จาก 1 Class ก็ได้</li>
    </ul>
  </div>
  <div class="card-amber text-xs">
    แต่แบบข้างซ้าย <code>cup1</code> กับ <code>cup2</code> มีราคาเท่ากันหมด — ถ้าอยากให้แต่ละแก้วมีชื่อ/ราคาต่างกัน ต้องใช้ <code>__init__</code> ในหน้าถัดไปครับ!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 11 · __init__ Method</span>

# กำหนดค่าเริ่มต้นด้วย `__init__`

`__init__` (ขีดล่าง 2 ตัวหน้า-หลัง) จะทำงาน **อัตโนมัติทันที** ทุกครั้งที่เราสร้าง Object ใหม่

```python
class Transaction:
    def __init__(self, title, amount):
        # เก็บค่าที่รับเข้ามาไว้ในตัว Object เอง
        self.title = title
        self.amount = amount

# สร้าง Object ที่มีข้อมูลเฉพาะตัวได้เลย!
t1 = Transaction("ค่ากาแฟ", 60)
t2 = Transaction("ค่าข้าวกลางวัน", 85)

print(f"{t1.title}: {t1.amount} บาท")
print(f"{t2.title}: {t2.amount} บาท")
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card-blue">
    <b><code>__init__</code> = Constructor</b><br>
    ทำหน้าที่ "ประกอบร่าง" Object พร้อมใส่ข้อมูลเริ่มต้นตั้งแต่ตอนเกิด
  </div>
  <div class="card text-xs">
    <b>เปรียบเทียบกับ <code>dict</code> แบบเดิม:</b><br>
    • <code>dict</code>: อาจพิมพ์ key ผิดเป็น <code>"amout"</code> โดยไม่รู้ตัว<br>
    • <code>class</code>: บังคับโครงสร้างชัดเจน มี autocomplete ใน VS Code!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 11 · self Parameter</span>

# ทำความเข้าใจ `self` Parameter

`self` หมายถึง **"ตัว Object ก้อนนี้เอง"** ต้องใส่ไว้เป็นพารามิเตอร์ตัวแรกของ Method ใน Class เสมอ

```python
class Transaction:
    def __init__(self, title, amount):
        self.title = title
        self.amount = amount

    def show(self):
        # self ทำให้ฟังก์ชันรู้ว่ากำลังอ่านข้อมูลของก้อนไหนอยู่
        print(f"- {self.title}: {self.amount:,.2f} บาท")

t1 = Transaction("กาแฟ", 60)
t2 = Transaction("หนังสือ", 320)

t1.show()  # Python ส่ง t1 เข้าไปเป็น self ให้อัตโนมัติ!
t2.show()  # Python ส่ง t2 เข้าไปเป็น self ให้อัตโนมัติ!
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>ตอนเรียกใช้ ไม่ต้องส่ง <code>self</code> เอง!</b><br>
    เขียนแค่ <code>t1.show()</code> Python จะแปลงเป็น <code>Transaction.show(t1)</code> ให้เบื้องหลังอัตโนมัติ
  </div>
  <div class="card-amber text-xs">
    ⚠️ <b>Error ยอดฮิตของมือใหม่:</b> ลืมใส่ <code>self</code> ในวงเล็บของ Method → จะเจอ <code>TypeError: takes 0 positional arguments but 1 was given</code>!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 11 · Class Properties</span>

# Class Property vs Instance Property

ข้อมูลในคลาสแบ่งเป็น 2 ระดับ: **ข้อมูลที่ใช้ร่วมกันทั้งคลาส** vs **ข้อมูลเฉพาะตัวของแต่ละ Object**

```python
class Transaction:
    # Class Property (ใช้ร่วมกันทุก Object)
    currency = "THB"

    def __init__(self, title, amount):
        # Instance Property (แยกอิสระของใครของมัน)
        self.title = title
        self.amount = amount

t1 = Transaction("กาแฟ", 60)
t2 = Transaction("ค่ารถ", 45)

print(t1.currency, t2.currency)  # THB THB
Transaction.currency = "USD"     # เปลี่ยนที่คลาส -> เปลี่ยนทุกตัว!
print(t1.currency, t2.currency)  # USD USD
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>จำง่ายๆ</b>
    <ul class="mt-1 space-y-1 text-gray-700">
      <li><b>Class Property:</b> ประกาศไว้นอก <code>__init__</code> → ค่ากลางที่ใช้ร่วมกัน เช่น สกุลเงิน, อัตราภาษี</li>
      <li><b>Instance Property:</b> ประกาศด้วย <code>self.xxx</code> → ค่าเฉพาะตัวของ Object นั้นๆ</li>
    </ul>
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 11 · Class Methods</span>

# 3 ประเภทของ Methods ใน Class

```python
class Wallet:
    bank_name = "PyBank"

    def __init__(self, balance):
        self.balance = balance

    # 1. Instance Method (ใช้ self -> ยุ่งกับข้อมูลของ Object)
    def deposit(self, amount):
        self.balance += amount

    # 2. Class Method (ใช้ cls -> ยุ่งกับข้อมูลระดับ Class)
    @classmethod
    def change_bank(cls, new_name):
        cls.bank_name = new_name

    # 3. Static Method (ฟังก์ชันช่วย ไม่ใช้ทั้ง self และ cls)
    @staticmethod
    def is_valid_amount(amount):
        return amount > 0
```

::right::

<div class="pl-6 mt-10 space-y-2.5 text-xs">
  <div class="card">
    <b>1. Instance Method</b> (ใช้บ่อยสุด 90%)<br>
    รับ <code>self</code> เพื่ออ่าน/แก้ค่าใน Object เช่น <code>w.deposit(500)</code>
  </div>
  <div class="card-blue">
    <b>2. <code>@classmethod</code></b><br>
    รับ <code>cls</code> แทน <code>self</code> ไว้แก้ Class Property หรือสร้าง Object แบบพิเศษ เช่น <code>Wallet.change_bank("NewBank")</code>
  </div>
  <div class="card-green">
    <b>3. <code>@staticmethod</code></b><br>
    ฟังก์ชันช่วยคำนวณ/ตรวจสอบที่อยู่ในกลุ่มคลาสเดียวกัน เช่น <code>Wallet.is_valid_amount(100)</code>
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 11 · Magic Methods</span>

# Magic Methods (`__str__`, `__len__`, `__add__`)

Method ที่ขึ้นต้น-ลงท้ายด้วย `__` (Dunder) ช่วยให้ Object ของเราทำงานร่วมกับคำสั่งพื้นฐานของ Python ได้!

```python
class Transaction:
    def __init__(self, title, amount):
        self.title = title
        self.amount = amount

    # กำหนดหน้าตาตอนสั่ง print(t1)
    def __str__(self):
        return f"{self.title} ({self.amount:,.2f} บาท)"

    # กำหนดพฤติกรรมตอนเอา Object มาบวกกัน (t1 + t2)
    def __add__(self, other):
        return self.amount + other.amount

t1 = Transaction("กาแฟ", 60)
t2 = Transaction("ขนม", 40)
print(t1)       # กาแฟ (60.00 บาท)
print(t1 + t2)  # 100
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>Magic Methods ที่เจอบ่อยที่สุด</b>
    <ul class="mt-1 text-xs font-mono space-y-1 text-gray-700">
      <li><code>__init__</code> — ทำงานตอนสร้าง Object</li>
      <li><code>__str__</code> — ทำงานตอนสั่ง <code>print(obj)</code></li>
      <li><code>__len__</code> — ทำงานตอนสั่ง <code>len(obj)</code></li>
      <li><code>__eq__</code> — ทำงานตอนเทียบ <code>obj1 == obj2</code></li>
      <li><code>__add__</code> — ทำงานตอนบวก <code>obj1 + obj2</code></li>
    </ul>
  </div>
  <div class="card-amber text-xs">
    ถ้าไม่เขียน <code>__str__</code> เวลาสั่ง <code>print(t1)</code> จะได้ข้อความแปลกๆ เช่น <code>&lt;Transaction object at 0x01F...&gt;</code>
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 11</span>

# หากต้องการให้คำสั่ง `print(t1)` แสดงข้อความสวยๆ แทน `<Transaction object at 0x...>` ต้องเขียน Magic Method ชื่ออะไรในคลาส?

<div class="grid grid-cols-2 gap-2.5 mt-4 text-sm">
  <div class="card"><b>ก.</b> <code>__init__(self)</code></div>
  <div class="card"><b>ข.</b> <code>__print__(self)</code></div>
  <div class="card"><b>ค.</b> <code>__str__(self)</code></div>
  <div class="card"><b>ง.</b> <code>__show__(self)</code></div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ค (<code>__str__(self)</code>)!</b> Python จะเรียก <code>__str__</code> อัตโนมัติทุกครั้งที่ส่ง Object เข้า <code>print()</code> หรือ <code>str()</code> ครับ
</div>

---
layout: center
class: text-center
---

<span class="badge badge-amber">☕ พักเบรก · รอบที่ 3</span>

# พักเบรก 15 นาที

<div class="card max-w-lg mx-auto mt-5 text-sm text-gray-700">
  พักสมองจาก Class, <code>__init__</code>, <code>self</code> และ Magic Methods กันสักครู่ครับ<br>
  <b>กลับมาเจอกันอีก 15 นาที</b> เพื่อลุยต่อ <b>Part 12–13 (เสาหลัก OOP &amp; Refactor เป็น OOP ด้วย AI)</b>
</div>

---
layout: section
---

<span class="badge badge-blue">Part 12</span>

# เสาหลัก OOP ขั้นต่อยอด

รู้จัก `Inheritance` (สืบทอด), `Polymorphism` (หลายรูปแบบ), `Encapsulation` (ปกป้องข้อมูล) และ `Inner Classes`

---
layout: two-cols
---

<span class="badge badge-blue">Part 12 · Inheritance</span>

# การสืบทอดคลาส (`Inheritance`)

สร้าง **คลาสลูก (Child)** ที่รับคุณสมบัติทั้งหมดมาจาก **คลาสแม่ (Parent)** แล้วเพิ่มเฉพาะส่วนที่ต่างกัน

```python
# คลาสแม่ (Parent)
class Transaction:
    def __init__(self, title, amount):
        self.title = title
        self.amount = amount

# คลาสลูก (Child) สืบทอดจาก Transaction
class Expense(Transaction):
    def __init__(self, title, amount, category):
        super().__init__(title, amount)  # เรียก __init__ ของแม่
        self.category = category         # เพิ่มคุณสมบัติเฉพาะลูก

e1 = Expense("กาแฟ", 60, "อาหาร")
print(f"[{e1.category}] {e1.title}: -{e1.amount} บาท")
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>ประโยชน์ของ Inheritance</b>
    <ul class="mt-1 space-y-1 text-gray-700">
      <li>ไม่ต้องเขียนโค้ดซ้ำ (Reuse โค้ดจากคลาสแม่ได้ทันที)</li>
      <li>ใช้ <code>super()</code> เพื่อเรียกใช้ Method ของคลาสแม่</li>
    </ul>
  </div>
  <div class="card-blue text-xs">
    ตัวอย่างในชีวิตจริง: คลาสแม่ <code>Transaction</code> → แตกเป็นคลาสลูก <code>Income</code> (รายรับ) และ <code>Expense</code> (รายจ่าย)
  </div>
</div>

---
layout: two-cols
---

<span class="badge badge-blue">Part 12 · Polymorphism</span>

# การทำงานหลายรูปแบบ (`Polymorphism`)

Object ต่างคลาสกันสามารถมี **Method ชื่อเดียวกัน** แต่ให้ผลลัพธ์ต่างกันตามชนิดของมัน!

```python
class Income:
    def __init__(self, amount):
        self.amount = amount
    def signed_amount(self):
        return +self.amount

class Expense:
    def __init__(self, amount):
        self.amount = amount
    def signed_amount(self):
        return -self.amount

# วนลูปเรียก .signed_amount() เหมือนกันหมดไม่ต้องเช็ก if!
items = [Income(25000), Expense(60), Expense(120)]
balance = sum(item.signed_amount() for item in items)
print(f"ยอดคงเหลือ: {balance:,.2f} บาท")  # 24,820.00 บาท
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card-green">
    <b>ข้อดีของ Polymorphism</b><br>
    โค้ดคนเรียกใช้งานสั้นและสะอาดมาก แค่เรียก <code>item.signed_amount()</code> เหมือนกันทุกตัว ไม่ต้องเขียน <code>if type == "income" ... elif ...</code> ซ้ำๆ หลายที่!
  </div>
  <div class="card text-xs">
    แม้แต่คำสั่งพื้นฐานอย่าง <code>len()</code> ก็เป็น Polymorphism — ใช้ได้ทั้งกับ <code>str</code>, <code>list</code> และ <code>dict</code>!
  </div>
</div>

---
layout: two-cols
---

<span class="badge badge-blue">Part 12 · Encapsulation</span>

# ปกป้องข้อมูลภายใน (`Encapsulation`)

ซ่อนข้อมูลสำคัญด้วย `__` (Private) แล้วควบคุมการอ่าน/แก้ไขผ่าน Method หรือ `@property` เพื่อกันข้อมูลผิดพลาด

```python
class Wallet:
    def __init__(self, balance):
        self.__balance = balance  # Private: ห้ามแก้ตรงๆ จากข้างนอก

    def get_balance(self):
        return self.__balance

    def withdraw(self, amount):
        if amount <= 0 or amount > self.__balance:
            print("❌ ยอดถอนไม่ถูกต้อง")
            return
        self.__balance -= amount

w = Wallet(1000)
w.withdraw(200)
print(w.get_balance())  # 800
# print(w.__balance)    # Error! เข้าถึงตรงๆ ไม่ได้
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>ระดับการเข้าถึงใน Python</b>
    <ul class="mt-1 text-xs font-mono space-y-1.5 text-gray-700">
      <li><code>name</code> — Public (เข้าถึงได้ทั่วไป)</li>
      <li><code>_name</code> — Protected (เตือนว่าใช้ภายในคลาส/ลูก)</li>
      <li><code>__name</code> — Private (ซ่อนไว้ ห้ามเข้าถึงตรงๆ)</li>
    </ul>
  </div>
  <div class="card-amber text-xs">
    💡 การห่อหุ้มข้อมูลช่วยกันไม่ให้โค้ดส่วนอื่นเผลอแก้ <code>balance = -9999</code> โดยไม่ผ่านการตรวจสอบเงื่อนไข!
  </div>
</div>

---
layout: two-cols
---

<span class="badge badge-blue">Part 12 · Inner Classes</span>

# คลาสซ้อนในคลาส (`Inner Classes`)

สร้างคลาสย่อยไว้ข้างในคลาสหลัก เมื่อคลาสย่อยนั้นมีความหมายเฉพาะตอนอยู่คู่กับคลาสหลักเท่านั้น

```python
class ExpenseApp:
    def __init__(self, owner):
        self.owner = owner
        self.config = self.Settings("THB", "expenses.json")

    # Inner Class: การตั้งค่าเฉพาะของ ExpenseApp
    class Settings:
        def __init__(self, currency, filename):
            self.currency = currency
            self.filename = filename

app = ExpenseApp("สมชาย")
print(app.owner)            # สมชาย
print(app.config.currency)  # THB
print(app.config.filename)  # expenses.json
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>เมื่อไหร่ควรใช้ Inner Class?</b>
    <ul class="mt-1 space-y-1 text-gray-700">
      <li>จัดกลุ่มคลาสย่อยที่ใช้เฉพาะกับคลาสแม่ ไม่ให้ชื่อไปรกข้างนอก</li>
      <li>เช่น <code>Car.Engine</code>, <code>App.Settings</code>, <code>Order.Item</code></li>
    </ul>
  </div>
  <div class="card-blue text-xs">
    ถ้าคลาสย่อยนั้นต้องถูกเรียกใช้จากหลายที่ทั่วโปรเจกต์ แยกออกมาเป็นคลาสปกติจะอ่านง่ายกว่าครับ
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 12</span>

# ในคลาสลูก `class Expense(Transaction):` คำสั่งใดใช้เรียก `__init__` ของคลาสแม่ `Transaction`?

<div class="grid grid-cols-2 gap-2.5 mt-4 text-sm">
  <div class="card"><b>ก.</b> <code>parent.__init__(...)</code></div>
  <div class="card"><b>ข.</b> <code>super().__init__(...)</code></div>
  <div class="card"><b>ค.</b> <code>self.__parent__(...)</code></div>
  <div class="card"><b>ง.</b> <code>base().__init__(...)</code></div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ข (<code>super().__init__(...)</code>)!</b> ในภาษา Python ใช้ฟังก์ชัน <code>super()</code> เพื่ออ้างอิงและเรียก Method ของคลาสแม่ครับ
</div>

---
layout: section
---

<span class="badge badge-green">Part 13</span>

# Mini-Project v3: อัปเกรดเป็น OOP ด้วย AI

เปลี่ยน `expense_tracker.py` จากสไตล์ฟังก์ชัน เป็นโครงสร้าง Class แบบมืออาชีพด้วย ChatGPT / Gemini / Claude

---
layout: default
---

<span class="badge badge-green">Part 13 · Workshop รอบที่ 3</span>

# โจทย์ลงมือทำ: Refactor `expense_tracker.py` เป็น OOP!

ใช้ความรู้ OOP ที่เรียนมาในรอบที่ 3 ออกแบบโครงสร้าง แล้วสั่ง **ChatGPT / Gemini / Claude** ช่วยแปลงโค้ดให้สะอาดขึ้น:

<div class="grid grid-cols-3 gap-3 mt-3">
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">1. <code>class Transaction</code></div>
    <p class="text-xs text-gray-600">เก็บ <code>title</code>, <code>amount</code>, <code>category</code>, <code>date</code> พร้อม <code>__str__</code> แสดงผลสวยๆ และดักยอดติดลบ</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">2. <code>Income</code> / <code>Expense</code></div>
    <p class="text-xs text-gray-600">สืบทอดจาก <code>Transaction</code> พร้อม Method <code>signed_amount()</code> แบบ Polymorphism</p>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">3. <code>class ExpenseTracker</code></div>
    <p class="text-xs text-gray-700">ห่อหุ้มรายการทั้งหมดไว้ใน <code>self.__records</code> มี Method <code>add()</code>, <code>summary()</code>, <code>save()</code>, <code>load()</code></p>
  </div>
</div>

<div class="prompt-box mt-3 text-xs">
  <b>ตัวอย่าง Prompt:</b> "นี่คือโค้ด <code>expense_tracker.py</code> เวอร์ชันเดิมของฉัน [วางโค้ด] ช่วย Refactor เป็นโครงสร้าง OOP โดยมี <code>class Transaction</code> (มี <code>__str__</code>), คลาสลูก <code>Income</code> และ <code>Expense</code> (มี <code>signed_amount()</code>), และ <code>class ExpenseTracker</code> ที่ใช้ Encapsulation (<code>__records</code>) เก็บและเซฟลง JSON พร้อมคอมเมนต์ภาษาไทยอธิบายทุกส่วน"
</div>

---
layout: center
class: text-center
---

<span class="badge badge-green">Wrap Up · รอบที่ 3</span>

# ยินดีด้วย! จบรอบที่ 3 (Python Classes & OOP) แล้ว 🎉

<div class="grid grid-cols-3 gap-3.5 mt-5 text-left">
  <div class="card">
    <div class="font-bold text-blue-600 mb-1">รอบที่ 1 (พื้นฐานแกนหลัก)</div>
    <p class="text-xs text-gray-600">ตัวแปร, ชนิดข้อมูล, เงื่อนไข, ลูป, List/Dict, ฟังก์ชัน, JSON และการใช้ AI ช่วยเขียน-แก้โค้ด</p>
  </div>
  <div class="card">
    <div class="font-bold text-purple-600 mb-1">รอบที่ 2 (ระดับใช้งานจริง)</div>
    <p class="text-xs text-gray-600">Tuples/Sets/None, String Slicing, match/case, Try/Except, Modules, Dates, RegEx, PIP &amp; venv</p>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">รอบที่ 3 (Python Classes &amp; OOP)</div>
    <p class="text-xs text-gray-700">Class/Object, <code>__init__</code>, <code>self</code>, Properties, Methods, Magic Methods, Inheritance, Polymorphism, Encapsulation, Inner Classes</p>
  </div>
</div>

<div class="mt-6 text-sm text-gray-500">
  คำถามเพิ่มเติมของรอบที่ 3? ถามได้เลยครับ · แล้วพบกันใหม่รอบที่ 4 (File Handling)!
</div>

---
layout: center
class: text-center
---

<span class="badge badge-amber">⏸️ หน้าคั่นระหว่างรอบ</span>

# สิ้นสุดเนื้อหารอบที่ 3 (3 ชั่วโมง)

<div class="card-amber max-w-xl mx-auto mt-5 text-sm">
  <b>สำหรับผู้สอน / ผู้เรียน:</b> หยุดสไลด์วันนี้ไว้ที่หน้านี้ได้เลยครับ<br>
  เลื่อนสไลด์หน้าถัดไปเมื่อเริ่มเรียน <b>รอบที่ 4 (วันต่อไป · Python File Handling)</b>
</div>

<div class="grid grid-cols-2 gap-3 max-w-xl mx-auto mt-5 text-xs text-gray-600">
  <div class="card"><b>Part 14 · File Handling</b><br>Open, Read, Write/Create &amp; Delete Files</div>
  <div class="card-green"><b>Part 15 · File Automation + AI</b><br>สร้างสคริปต์จัดการไฟล์อัตโนมัติอย่างปลอดภัย</div>
</div>

---
layout: section
---

<span class="badge badge-purple">รอบที่ 4 · วันต่อไป</span>

# Python File Handling

อ่าน เขียน สร้าง และลบไฟล์ในเครื่องอย่างเป็นระบบและปลอดภัย พร้อมต่อยอดทำระบบจัดการไฟล์อัตโนมัติด้วย AI

---
layout: default
---

<span class="badge badge-purple">รอบที่ 4 · Roadmap</span>

# เส้นทางการเรียนรู้ — รอบที่ 4 (File Handling)

<div class="grid grid-cols-2 gap-4 mt-5">
  <div class="card">
    <div class="font-bold text-blue-600 mb-1">Part 14 · จัดการไฟล์ครบวงจร (4 หัวข้อ + Quiz)</div>
    <p class="text-sm text-gray-600">Python File Handling (โหมดเปิดไฟล์), Read Files, Write/Create Files และ Delete Files อย่างปลอดภัย</p>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">Part 15 · Workshop จัดการไฟล์ด้วย AI</div>
    <p class="text-sm text-gray-700">ใช้ ChatGPT / Gemini / Claude สร้างสคริปต์รวมไฟล์/จัดระเบียบโฟลเดอร์ พร้อมเทคนิค <b>Dry-Run</b> ก่อนลบไฟล์จริง</p>
  </div>
</div>

---
layout: default
---

<span class="badge">Part 14 · Python File Handling</span>

# พื้นฐานการจัดการไฟล์ด้วย `open()`

Python ใช้ฟังก์ชัน `open(ชื่อไฟล์, โหมด)` เป็นประตูหลักในการเปิดไฟล์ โดยมี **4 โหมดสำคัญ**:

| โหมด | ชื่อเต็ม | พฤติกรรม |
| :---: | :--- | :--- |
| `"r"` | **Read** (ค่าเริ่มต้น) | เปิดเพื่ออ่านอย่างเดียว — **Error ถ้าไม่มีไฟล์** |
| `"a"` | **Append** | เปิดเพื่อเขียนต่อท้าย — **สร้างไฟล์ใหม่ให้ถ้ายังไม่มี** |
| `"w"` | **Write** | เปิดเพื่อเขียนทับทั้งหมด — **สร้างใหม่ หรือล้างของเดิมทิ้ง!** |
| `"x"` | **Create** | สร้างไฟล์ใหม่เท่านั้น — **Error ถ้ามีไฟล์ชื่อนี้อยู่แล้ว** |

<div class="card-blue mt-3 text-xs">
  💡 <b>Best Practice:</b> ใช้ <code>with open("data.txt", "r", encoding="utf-8") as f:</code> เสมอ เพื่อให้ Python <b>ปิดไฟล์ให้อัตโนมัติ</b> แม้เกิด Error และรองรับภาษาไทยครบ 100% (โหมดเสริม: <code>"t"</code> ข้อความ / <code>"b"</code> ไฟล์ไบนารี เช่น รูปภาพ)
</div>

---
layout: two-cols
---

<span class="badge">Part 14 · Python Read Files</span>

# การอ่านไฟล์ (`Read Files`)

เลือกวิธีอ่านให้เหมาะกับขนาดไฟล์:

```python
# 1. อ่านทั้งไฟล์รวดเดียว (เหมาะกับไฟล์เล็ก)
with open("notes.txt", "r", encoding="utf-8") as f:
    text = f.read()
    print(text)

# 2. อ่านทีละบรรทัดด้วยลูป for (ประหยัด RAM เหมาะกับไฟล์ใหญ่!)
with open("notes.txt", "r", encoding="utf-8") as f:
    for line_no, line in enumerate(f, 1):
        print(f"บรรทัด {line_no}: {line.strip()}")
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card">
    <b>คำสั่งอ่านไฟล์ที่ใช้บ่อย</b>
    <ul class="mt-1 text-xs font-mono space-y-1.5 text-gray-700">
      <li><code>f.read()</code> — อ่านทั้งหมดเป็นข้อความเดียว</li>
      <li><code>f.read(10)</code> — อ่านแค่ 10 ตัวอักษรแรก</li>
      <li><code>f.readline()</code> — อ่านทีละ 1 บรรทัด</li>
      <li><code>f.readlines()</code> — อ่านทุกบรรทัดเป็น <code>list</code></li>
    </ul>
  </div>
  <div class="card-green text-xs">
    💡 <b>ทริค:</b> ใช้ <code>line.strip()</code> เสมอเวลาวนลูปอ่านไฟล์ เพื่อตัดสัญลักษณ์ขึ้นบรรทัดใหม่ (<code>\n</code>) ที่ติดท้ายบรรทัดออก!
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 14 · Python Write / Create Files</span>

# การเขียนและสร้างไฟล์ (`Write / Create`)

แยกให้ชัดระหว่าง **"เขียนต่อท้าย (`a`)"**, **"เขียนทับ (`w`)"** และ **"สร้างใหม่เท่านั้น (`x`)"**:

```python
# 1. โหมด "w" — เขียนทับใหม่ทั้งหมด (ข้อมูลเก่าหาย!)
with open("log.txt", "w", encoding="utf-8") as f:
    f.write("=== บันทึกการทำงาน ===\n")

# 2. โหมด "a" — เขียนต่อท้ายไฟล์เดิม (ข้อมูลเก่าอยู่ครบ)
with open("log.txt", "a", encoding="utf-8") as f:
    f.write("09:00 เริ่มเปิดโปรแกรม\n")

# 3. โหมด "x" — สร้างไฟล์ใหม่ (กันเผลอเขียนทับไฟล์ที่มีอยู่แล้ว)
try:
    with open("report.txt", "x", encoding="utf-8") as f:
        f.write("รายงานฉบับใหม่\n")
except FileExistsError:
    print("⚠️ มีไฟล์ report.txt อยู่แล้ว ไม่เขียนทับ!")
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card-red">
    <b>⚠️ ระวังโหมด <code>"w"</code>!</b><br>
    ถ้าเปิดไฟล์ที่มีข้อมูลสำคัญอยู่แล้วด้วยโหมด <code>"w"</code> ข้อมูลเดิมจะถูกล้างเป็นไฟล์ว่างทันที!
  </div>
  <div class="card-blue text-xs">
    <b>เลือกใช้อะไรดี?</b><br>
    • เก็บประวัติ/Log เพิ่มเรื่อยๆ → <code>"a"</code><br>
    • บันทึกข้อมูลทั้งก้อนทับใหม่ (เช่น JSON) → <code>"w"</code><br>
    • สร้างรายงานใหม่ห้ามทับของเดิม → <code>"x"</code>
  </div>
</div>

---
layout: two-cols
---

<span class="badge">Part 14 · Python Delete Files</span>

# การลบไฟล์และโฟลเดอร์ (`Delete Files`)

ใช้โมดูลมาตรฐาน `os` และควรเช็กก่อนทุกครั้งว่าไฟล์มีอยู่จริงหรือไม่ เพื่อกัน `FileNotFoundError`:

```python
import os

file_path = "temp_backup.txt"

# 1. เช็กก่อนลบเสมอ
if os.path.exists(file_path):
    os.remove(file_path)
    print(f"🗑️ ลบไฟล์ {file_path} เรียบร้อย")
else:
    print("ไม่พบไฟล์ที่ต้องการลบ")

# 2. ลบโฟลเดอร์ (ลบได้เฉพาะโฟลเดอร์ที่ "ว่างเปล่า" เท่านั้น)
if os.path.exists("empty_folder"):
    os.rmdir("empty_folder")
```

::right::

<div class="pl-6 mt-10 space-y-3 text-sm">
  <div class="card-red">
    <b>🚨 คำเตือนสำคัญมาก!</b><br>
    <code>os.remove()</code> ลบไฟล์ <b>ถาวรทันที</b> — <b>ไม่ลง Recycle Bin / Trash</b> กู้คืนไม่ได้!
  </div>
  <div class="card-amber text-xs">
    <b>กฎปลอดภัยก่อนสั่งลบไฟล์ด้วยโค้ด:</b><br>
    1) ลอง <code>print(file_path)</code> ดูก่อน (Dry-Run) แทน <code>os.remove()</code><br>
    2) ทดสอบในโฟลเดอร์จำลอง (<code>test_folder</code>) เสมอ<br>
    3) อ่านโค้ดที่ AI เขียนให้ละเอียดทุกครั้งก่อนรัน!
  </div>
</div>

---
layout: default
---

<span class="badge badge-amber">Quiz ท้ายบทที่ 14</span>

# ต้องการเพิ่มข้อความบันทึกต่อท้ายไฟล์ `history.txt` โดยไม่ให้ข้อมูลเดิมหาย ควรเปิดไฟล์ด้วยโหมดใด?

<div class="grid grid-cols-2 gap-2.5 mt-4 text-sm">
  <div class="card"><b>ก.</b> <code>"r"</code> (Read)</div>
  <div class="card"><b>ข.</b> <code>"w"</code> (Write)</div>
  <div class="card"><b>ค.</b> <code>"a"</code> (Append)</div>
  <div class="card"><b>ง.</b> <code>"x"</code> (Create)</div>
</div>

<div v-click class="quiz-answer">
  <b>เฉลย: ข้อ ค (<code>"a"</code> — Append)!</b> โหมด <code>"a"</code> จะเขียนข้อมูลต่อท้ายไฟล์เดิมโดยเก็บของเก่าไว้ครบ (ส่วน <code>"w"</code> จะล้างข้อมูลเดิมทิ้งทั้งหมดครับ)
</div>

---
layout: default
---

<span class="badge badge-green">Part 15 · File Automation + AI</span>

# Workshop: ใช้ AI ช่วยสร้างสคริปต์จัดการไฟล์อัตโนมัติ

ลองเลือกโจทย์งานออฟฟิศที่เจอบ่อย แล้วสั่ง **ChatGPT / Gemini / Claude** ช่วยเขียนสคริปต์ Python (เน้น **Dry-Run** ก่อนเสมอ!):

<div class="grid grid-cols-3 gap-3 mt-3">
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">1. รวมไฟล์ข้อความ</div>
    <p class="text-xs text-gray-600">อ่านไฟล์ <code>.txt</code> ทุกไฟล์ในโฟลเดอร์มารวมเป็นไฟล์สรุปไฟล์เดียว (<code>merged.txt</code>) พร้อมคั่นชื่อไฟล์</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">2. จัดระเบียบไฟล์อัตโนมัติ</div>
    <p class="text-xs text-gray-600">แยกไฟล์ในโฟลเดอร์ <code>Downloads</code> ตามนามสกุล เช่น รูปภาพ, PDF, Excel เข้าโฟลเดอร์ย่อย</p>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">3. ล้างไฟล์ชั่วคราวแบบปลอดภัย</div>
    <p class="text-xs text-gray-700">หาไฟล์ <code>.tmp</code> ทั้งหมดแล้วแสดงรายชื่อให้ผู้ใช้ยืนยัน (<code>y/n</code>) ก่อนลบด้วย <code>os.remove()</code></p>
  </div>
</div>

<div class="prompt-box mt-3 text-xs">
  <b>ตัวอย่าง Prompt ปลอดภัย:</b> "ช่วยเขียนสคริปต์ Python ใช้โมดูลมาตรฐาน (<code>os</code>) สำหรับหาไฟล์ <code>.tmp</code> ในโฟลเดอร์ <code>test_files</code> ให้พิมพ์รายชื่อไฟล์ทั้งหมดออกมาดูก่อน และถามยืนยัน <code>y/n</code> จากผู้ใช้ก่อนลบด้วย <code>os.remove()</code> พร้อมคอมเมนต์ภาษาไทย"
</div>

---
layout: center
class: text-center
---

<span class="badge badge-green">Wrap Up · จบครบทั้ง 4 รอบ</span>

# ยินดีด้วย! คุณจบหลักสูตร Python Basic to AI ครบทุกส่วนแล้ว 🎉

<div class="grid grid-cols-4 gap-3 mt-5 text-left">
  <div class="card">
    <div class="font-bold text-blue-600 mb-1">รอบที่ 1</div>
    <p class="text-xs text-gray-600">พื้นฐานแกนหลัก, ตัวแปร, เงื่อนไข, ลูป, List/Dict, ฟังก์ชัน, JSON &amp; AI Prompting</p>
  </div>
  <div class="card">
    <div class="font-bold text-purple-600 mb-1">รอบที่ 2</div>
    <p class="text-xs text-gray-600">Tuples/Sets/None, String Slicing, match/case, Try/Except, Modules, Dates, RegEx, PIP &amp; venv</p>
  </div>
  <div class="card">
    <div class="font-bold text-blue-700 mb-1">รอบที่ 3</div>
    <p class="text-xs text-gray-600">Python Classes &amp; OOP ครบทั้ง 11 หัวข้อ + Refactor โปรเจกต์เป็น OOP</p>
  </div>
  <div class="card-green">
    <div class="font-bold text-green-700 mb-1">รอบที่ 4</div>
    <p class="text-xs text-gray-700">File Handling (Open, Read, Write/Create, Delete) &amp; File Automation อย่างปลอดภัยด้วย AI</p>
  </div>
</div>

<div class="mt-6 text-sm text-gray-500">
  อย่าลืมทำ <b>Post-test</b> เทียบคะแนนกับตอนเริ่มต้น · ขอบคุณทุกคนที่ร่วมเดินทางกันจนจบหลักสูตรครับ!
</div>
