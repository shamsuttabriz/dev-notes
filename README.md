# 🚀 TypeScript Exercises — Solutions & Notes

A clean and structured collection of TypeScript exercise solutions with concise explanations. Ideal for practice, revision, and interview preparation.

---

## 📁 Project Files

### 🔹 `solutions.ts`
Contains implementations of small utility functions and core TypeScript concepts.

📌 Topics covered:
- Array methods
- String manipulation
- Type narrowing
- Generics
- Basic OOP

👉 [View solutions.ts](solutions.ts#L1-L200)

---

### 🔹 `blog-1.md`
Explains important type safety concepts:

- `any` vs `unknown`
- কেন `any` dangerous
- Type narrowing (with examples)

👉 [View blog-1.md](blog-1.md#L1-L120)

---

### 🔹 `blog-2.md`
Focuses on Generics:

- Why Generics matter
- Writing reusable functions
- Example: `getValue<T>()`

👉 [View blog-2.md](blog-2.md#L1-L80)

---

## 🧠 Summary of `solutions.ts`

### ✅ Utility Functions

- **`filterEvenNumbers(numbers: number[]): number[]`**  
  Returns all even numbers using `.filter()`.

- **`reverseString(str: string): string`**  
  Reverses a string using split → reverse → join.

- **`getIntersection(arr1, arr2): number[]`**  
  Finds common values between two arrays.

---

### 🔍 Type Narrowing

- **`StringOrNumber(value: string | number): string`**  
  Detects type and returns `"String"` or `"Number"`.

---

### 🧩 Generics

- **`getProperty<T, K extends keyof T>(obj: T, key: K): T[K]`**  
  Safely accesses object properties with proper typing.

---

### 📚 Object Handling

- **`toggleReadStatus(book: Book)`**  
  Returns a new book object with `isRead: true`.

---

### 🏗️ OOP Concepts

- **`Person`** → Base class  
- **`Student`** → Derived class  

Includes:
- Inheritance  
- Method (`getDetails()`)

