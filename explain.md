## 1️⃣ Variables & Data Types (01-variables.js)

📌 แนวคิดที่เรียนรู้

การประกาศตัวแปรด้วย const และ let

ชนิดข้อมูลพื้นฐานของ JavaScript

การใช้งาน Object และ Array

Truthy / Falsy และ Type Coercion

💻 ตัวอย่างโค้ด
const MAX_USERS = 100;
const PI = 3.14159;

let count = 1;
count++;

const person = {
  name: "John",
  age: 25,
  isStudent: true,
  hobbies: ["reading", "gaming", "coding"]
};

console.log(person.name);
console.log(person.hobbies.join(", "));

ℹ️ สิ่งที่ควรรู้

const ป้องกันการเปลี่ยนค่า reference

typeof null จะได้ค่าเป็น "object" (พฤติกรรมพิเศษของ JavaScript)

Array และ Object เป็น truthy

## 2️⃣ Functions & Arrow Functions (02-functions.js)

📌 แนวคิดที่เรียนรู้

รูปแบบการเขียนฟังก์ชันหลายแบบ

Default / Rest Parameters

Destructuring

Callback Function

💻 ตัวอย่างโค้ด
function greet(name = "Guest") {
  return `Hello, ${name}!`;
}

const add = (a, b) => a + b;

const sum = (...numbers) =>
  numbers.reduce((total, n) => total + n, 0);

console.log(greet("John"));
console.log(add(5, 3));
console.log(sum(1, 2, 3, 4));

⭐ แนวคิดสำคัญ

Arrow Function เขียนสั้นและอ่านง่าย

Rest Parameter ใช้รับค่าจำนวนไม่จำกัด

Callback ทำให้โค้ดมีความยืดหยุ่นสูง

## 3️⃣ Control Flow & Logic (03-control-flow.js)

📌 แนวคิดที่เรียนรู้

if / else และ switch

Logical Operators

Ternary Operator

Short-circuit และ Optional Chaining

💻 ตัวอย่างโค้ด
function checkAge(age) {
  if (age < 13) return "Child";
  if (age < 20) return "Teenager";
  if (age < 60) return "Adult";
  return "Senior";
}

const role = "admin";
const access = role === "admin" ? "Full Access" : "Limited Access";

console.log(checkAge(25));
console.log(access);

✅ Best Practice

ใช้ early return เพื่อลด nested condition

ใช้ ?. เพื่อป้องกัน runtime error

## 4️⃣ Loops & Array Methods (04-loops.js)

📌 แนวคิดที่เรียนรู้

การวนลูปหลายรูปแบบ

Array Methods ที่ใช้บ่อยในงานจริง

Method Chaining

💻 ตัวอย่างโค้ด
const numbers = [1, 2, 3, 4, 5];

const result = numbers
  .filter(n => n % 2 === 0)
  .map(n => n * n)
  .reduce((sum, n) => sum + n, 0);

console.log(result);

🧠 สรุป Array Methods
Method	ใช้ทำอะไร
map	แปลงข้อมูล
filter	คัดเลือกข้อมูล
reduce	รวมข้อมูล

## 5️⃣ Integration Project – Quiz App (05-integration.js)

🎯 ภาพรวม

Mini Project ที่รวมทุกแนวคิด:

Array of Objects

Loop & Condition

Function & Logic

Data Analysis

🗂️ โครงสร้างข้อมูล
const questions = [
  {
    question: "What is 5 + 3?",
    choices: [6, 7, 8, 9],
    answer: 8
  },
  {
    question: "What is the capital of Thailand?",
    choices: ["Bangkok", "Chiang Mai", "Phuket"],
    answer: "Bangkok"
  }
];

⚙️ Logic หลัก
let score = 0;

questions.forEach(q => {
  const userAnswer =
    q.choices[Math.floor(Math.random() * q.choices.length)];

  if (userAnswer === q.answer) {
    score++;
  }
});

const percentage = (score / questions.length) * 100;