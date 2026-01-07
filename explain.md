# JavaScript Fundamentals – Explain (Activity 1–5)

เอกสารนี้อธิบาย **ผลลัพธ์ (Console Output)** และ **กระบวนการทำงานของโค้ด**
ตั้งแต่พื้นฐานจนถึงการบูรณาการเป็น Mini Application (Quiz)

---

# Activity 1: Variables & Data Types

## สิ่งที่โค้ดทำ
- แสดงการใช้งาน `const`, `let`
- อธิบาย Primitive / Object data types
- แสดง `typeof`, type coercion
- ใช้ object และ method
- แยก truthy / falsy

## ตัวอย่างผลลัพธ์
MAX_USERS: 100
count after increment: 2
Strings: John Doe
typeof []: object
'5' + 2: 52
Full name: Alice Smith
Falsy values: false
Truthy values: true

markdown
Copy code

## อธิบายการทำงาน
- `const` ใช้กับค่าคงที่, `let` ใช้กับค่าที่เปลี่ยนได้
- JavaScript มี primitive type เช่น number, string, boolean
- Array และ Object จัดเป็น `object`
- `+` ต่อ string แต่ `- * /` แปลงเป็นตัวเลข
- Method ใน object ใช้ `this` อ้างถึง object ปัจจุบัน
- ค่า falsy มีจำกัด (0, "", null, undefined, false, NaN)

---

# Activity 2: Functions & Arrow Functions

## สิ่งที่โค้ดทำ
- เปรียบเทียบ Function Declaration / Expression
- ใช้ Arrow Function
- Default / Rest / Destructuring parameters
- Callback function
- Object ที่ return function ได้

## ตัวอย่างผลลัพธ์
Hello, John!
add(5, 3): 8
square(5): 25
sum(1,2,3): 6
Alice, 22 years old, from Chiang Mai
Email is valid
Doubled: [2,4,6,8,10]

markdown
Copy code

## อธิบายการทำงาน
- Function Declaration ถูก hoist
- Function Expression เก็บ function ในตัวแปร
- Arrow function ทำให้โค้ดสั้นลง
- Rest parameter รวม argument เป็น array
- Callback คือการส่ง function เข้าไปเป็น parameter
- ใช้ `this` ใน object method

---

# Activity 3: Control Flow & Logic

## สิ่งที่โค้ดทำ
- ใช้ if / else, switch
- ternary operator
- logical operators
- short-circuit evaluation
- form validation
- decision logic (traffic light)

## ตัวอย่างผลลัพธ์
Age 25: Adult
Day 7: Sunday
Saturday: Weekend
Can drive: true
Score 85: Grade B
Valid user: isValid true
red: 🛑🛑 STOP

markdown
Copy code

## อธิบายการทำงาน
- if/else ตรวจเงื่อนไขจากบนลงล่าง
- switch เหมาะกับการเปรียบเทียบค่าเดียว
- ternary คือ if/else แบบย่อ
- `&&` ต้องจริงทั้งหมด, `||` จริงอย่างน้อยหนึ่ง
- JavaScript หยุดประเมินทันทีเมื่อรู้ผล (short-circuit)
- Validation เก็บ error เป็น array

---

# Activity 4: Loops & Array Methods

## สิ่งที่โค้ดทำ
- for, while, for...of, for...in
- forEach, map, filter, reduce
- method chaining
- วิเคราะห์ข้อมูลนักเรียน

## ตัวอย่างผลลัพธ์
i = 0 ... i = 4
Blastoff! 🚀🚀
Doubled: [2,4,6,8,10]
Even numbers: [2,4]
Sum: 15
Even numbers squared: 2²=4, 4²=16, ...
Class average: 87.00
Top scorer: Alice (95)

markdown
Copy code

## อธิบายการทำงาน
- loop แบบดั้งเดิมใช้ควบคุม index
- for...of วนค่าใน array
- for...in วน key ของ object
- map แปลง array → array ใหม่
- filter คัดเลือก element
- reduce รวมข้อมูลเป็นค่าเดียว
- chaining ทำงานเป็น pipeline

---

# Activity 5: Integration – Quiz Application

## สิ่งที่โค้ดทำ
- รวมทุกแนวคิดเป็น Quiz Application
- ใช้ array of objects เก็บคำถาม
- จำลองการตอบด้วย `Math.random`
- คำนวณคะแนน, เกรด, feedback
- แสดงสถิติด้วย reduce

## ตัวอย่างผลลัพธ์
Q1: What is 5 + 3?
Your answer: 8
✅ CORRECT

FINAL SCORE: 3/5 (60.0%)
GRADE: C

STATISTICS:
Correct: 3
Incorrect: 2

markdown
Copy code

## อธิบายการทำงาน
- `quizzes` เก็บคำถามทั้งหมด
- `forEach` ประมวลผลทีละข้อ
- เปรียบเทียบคำตอบกับ index ที่ถูกต้อง
- `filter` ใช้นับจำนวนข้อที่ถูก
- if/else ใช้กำหนดเกรด
- `reduce` สรุปจำนวนถูก/ผิด
- แยกขั้นตอนชัดเจน: ข้อมูล → ประมวลผล → แสดงผล

---

# สรุปภาพรวม Activity 1–5

สิ่งที่ได้เรียนรู้ทั้งหมด:
- ตัวแปรและชนิดข้อมูล
- การเขียน function หลายรูปแบบ
- การควบคุมทิศทางโปรแกรม
- การวนซ้ำและจัดการ array
- การนำทุกอย่างมาสร้าง Application จริง