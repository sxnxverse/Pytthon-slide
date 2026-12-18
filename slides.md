---
theme: apple-basic
title: Python Basic to AI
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

# Python Basic to AI

จากไม่เคยเขียนโค้ดเลย สู่การเขียน Python และใช้ AI ช่วยสร้างโปรแกรมจริง

<div class="pt-8 text-sm text-gray-500">
  เวิร์กชอปครึ่งวัน (3 ชั่วโมง) · สำหรับมือใหม่สนิท<br>
  ผู้สอน: [ระบุชื่อผู้สอน] · วันที่: [ระบุวันที่]
</div>

---
layout: default
---

<span class="badge">Roadmap · 3 ชั่วโมง</span>

# เส้นทางการเรียนรู้วันนี้

<div class="grid grid-cols-2 gap-4 mt-5">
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
    <div class="font-bold text-green-700">Part 6 · Mini-Project (35 นาที)</div>
    <div class="text-sm text-gray-700 mt-1">สร้างโปรแกรมบันทึกรายรับ-รายจ่าย แล้วใช้ AI ช่วยต่อยอดฟีเจอร์จริง</div>
  </div>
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

<span class="badge badge-green">Wrap Up</span>

# ยินดีด้วย! วันนี้คุณก้าวข้ามศูนย์แล้ว 🎉

<div class="grid grid-cols-3 gap-4 mt-6 text-left">
  <div class="card">
    <div class="font-bold text-blue-600 mb-1">สิ่งที่คุณทำได้วันนี้</div>
    <p class="text-xs text-gray-600">ติดตั้ง Python + VS Code, เขียนตัวแปร เงื่อนไข ลูป ลิสต์ ดิกชันนารี ฟังก์ชัน และเซฟไฟล์ JSON</p>
  </div>
  <div class="card">
    <div class="font-bold text-purple-600 mb-1">พลังเสริมจาก AI</div>
    <p class="text-xs text-gray-600">รู้วิธีสั่ง ChatGPT / Gemini / Claude ให้ช่วยเขียน อธิบาย และแก้บั๊กโค้ด Python อย่างปลอดภัย</p>
  </div>
  <div class="card">
    <div class="font-bold text-green-600 mb-1">ก้าวต่อไปที่แนะนำ</div>
    <p class="text-xs text-gray-600">ลองคิดโจทย์เล็กๆ ในงานประจำวัน (เช่น จัดไฟล์, รวม Excel) แล้วใช้ Python + AI ช่วยทำจริง!</p>
  </div>
</div>

<div class="mt-8 text-sm text-gray-500">
  คำถามเพิ่มเติม? ถามได้เลยครับ · ขอบคุณที่ร่วมเวิร์กชอปวันนี้!
</div>
