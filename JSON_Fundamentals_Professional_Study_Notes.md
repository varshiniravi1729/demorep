# JSON Fundamentals — Complete Study Notes

> **Purpose:** These notes are designed as a practical reference for learning JSON from the basics and understanding how JSON is structured and used in API communication.

---

## 📚 Topics Covered

1. [JSON Basics — Introduction](#1-json-basics--introduction)
2. [JSON Structure — Objects](#2-json-structure--objects)
3. [JSON Structure — Key-Value Pairs](#3-json-structure--key-value-pairs)
4. [JSON Structure — Arrays](#4-json-structure--arrays)
5. [Putting Everything Together](#5-putting-everything-together)
6. [JSON Syntax Rules](#6-json-syntax-rules)
7. [Common Mistakes](#7-common-json-mistakes)
8. [Quick Revision](#8-quick-revision)
9. [Interview Questions](#9-interview-questions)

---

# 1. JSON Basics — Introduction

## 1.1 What is JSON?

**JSON (JavaScript Object Notation)** is a lightweight, text-based format used to **represent and exchange structured data** between different systems.

Although its name contains "JavaScript", JSON is **language-independent**. It can be used with Java, Python, JavaScript, C#, Go, and many other programming languages.

### Simple definition

> **JSON is a standard text format for representing structured data so that different applications can exchange information easily.**

---

## 1.2 Why Do We Need JSON?

Consider a typical application:

```text
┌───────────────┐
│    Client     │
│               │
│ Browser / App │
└───────┬───────┘
        │
        │  HTTP Request
        │  Data
        ▼
┌───────────────┐
│    Server     │
│               │
│ Spring Boot   │
└───────────────┘
```

The client and server need a **common format** to exchange data.

JSON is commonly used for this purpose:

```text
┌───────────────┐
│    CLIENT     │
│  Browser/App  │
└───────┬───────┘
        │
        │ HTTP Request
        │
        │ JSON
        ▼
┌───────────────┐
│    SERVER     │
│ Spring Boot   │
└───────┬───────┘
        │
        │ HTTP Response
        │
        │ JSON
        ▼
┌───────────────┐
│    CLIENT     │
└───────────────┘
```

### Example

A client may send:

```json
{
  "name": "Rahul",
  "age": 25
}
```

The server can process this information and send a response such as:

```json
{
  "message": "Employee created successfully"
}
```

---

## 1.3 Where is JSON Used?

JSON is widely used in:

- REST APIs
- Web applications
- Mobile applications
- Microservices communication
- Configuration files
- Data exchange between applications
- JavaScript applications

A common REST API flow looks like this:

```text
Client
  │
  │ HTTP Request
  │
  │ JSON
  ▼
REST API
  │
  │ Process Data
  ▼
Backend Application
  │
  │ JSON Response
  ▼
Client
```

---

## 1.4 Characteristics of JSON

| Characteristic | Meaning |
|---|---|
| Lightweight | Contains relatively little structural overhead |
| Text-based | Data is represented as text |
| Human-readable | Easy for developers to read |
| Machine-readable | Applications can parse it |
| Language-independent | Supported by many programming languages |
| Structured | Data can be organized using objects and arrays |
| Widely supported | Commonly supported by modern frameworks and tools |

---

# 2. JSON Structure — Objects

## 2.1 What is a JSON Object?

A **JSON object** is a collection of **key-value pairs** enclosed within **curly braces `{ }`**.

### Basic syntax

```json
{
  "key": value
}
```

### Example

```json
{
  "name": "Rahul",
  "age": 25,
  "city": "Bengaluru"
}
```

The entire structure is one JSON object.

---

## 2.2 Understanding the Object Step by Step

Start with an empty object:

```json
{}
```

Add one property:

```json
{
  "name": "Rahul"
}
```

Add another property:

```json
{
  "name": "Rahul",
  "age": 25
}
```

Add another:

```json
{
  "name": "Rahul",
  "age": 25,
  "city": "Bengaluru"
}
```

### Flow

```text
Empty Object
     │
     ▼
    { }
     │
     │ Add property
     ▼
{ "name": "Rahul" }
     │
     │ Add property
     ▼
{ "name": "Rahul", "age": 25 }
     │
     │ Add property
     ▼
{ "name": "Rahul", "age": 25, "city": "Bengaluru" }
```

---

## 2.3 Anatomy of a JSON Object

Consider:

```json
{
  "name": "Rahul",
  "age": 25
}
```

Break it down:

```text
        {                         }
        │                         │
        ▼                         ▼
   Object starts             Object ends

      "name": "Rahul"
          │       │
          │       └── Value
          └────────── Key

       "age": 25
          │     │
          │     └── Value
          └──────── Key
```

So:

```text
JSON Object
     │
     └── Contains Key-Value Pairs
                    │
                    ├── Key → Value
                    ├── Key → Value
                    └── Key → Value
```

---

## 2.4 Rules of a JSON Object

### Rule 1 — Use curly braces

Objects start with `{` and end with `}`.

```json
{
  "name": "Rahul"
}
```

### Rule 2 — Keys must be strings

Keys must be enclosed in **double quotes**.

```json
{
  "name": "Rahul"
}
```

### Rule 3 — Use a colon between key and value

```json
"name": "Rahul"
```

The colon `:` separates the key from its value.

### Rule 4 — Separate multiple properties using commas

```json
{
  "name": "Rahul",
  "age": 25,
  "city": "Bengaluru"
}
```

### Rule 5 — The value can have different JSON types

```json
{
  "name": "Rahul",
  "age": 25,
  "isActive": true,
  "middleName": null
}
```

A value can also be another object or an array.

---

## 2.5 Nested JSON Object

An object can contain another object as its value.

```json
{
  "name": "Rahul",
  "address": {
    "city": "Bengaluru",
    "pincode": 560001
  }
}
```

### Visual representation

```text
                 Employee Object
                       │
          ┌────────────┴────────────┐
          │                         │
        name                     address
          │                         │
          ▼                         ▼
      "Rahul"                Address Object
                                  │
                         ┌────────┴────────┐
                         │                 │
                        city             pincode
                         │                 │
                         ▼                 ▼
                   "Bengaluru"          560001
```

This is called a **nested object** because one object is contained inside another object.

---

# 3. JSON Structure — Key-Value Pairs

## 3.1 What is a Key-Value Pair?

A **key-value pair** represents a relationship between a property name and its corresponding value.

### Syntax

```text
"key": value
```

### Example

```json
"name": "Rahul"
```

Here:

```text
"name" : "Rahul"
  │        │
  │        └──────── Value
  └───────────────── Key
```

The `:` is the **separator** between the key and the value.

---

## 3.2 Key

A **key** identifies a piece of information.

Example:

```json
"name": "Rahul"
```

Here:

```text
"name"
  │
  └── Key / Property Name
```

A JSON key must be a **string enclosed in double quotes**.

### Correct

```json
"name"
```

### Incorrect

```json
name
```

---

## 3.3 Value

The value contains the actual data associated with the key.

```json
"name": "Rahul"
```

Here:

```text
"Rahul"
   │
   └── Value
```

The value can be:

```text
                 JSON Value
                     │
       ┌─────────────┼─────────────┐
       │             │             │
       ▼             ▼             ▼
    Primitive      Object        Array
       │
 ┌─────┼─────┐
 ▼     ▼     ▼
String Number Boolean
             │
             ▼
            null
```

More precisely, JSON values can be:

- String
- Number
- Object
- Array
- Boolean
- `null`

---

## 3.4 Examples of Different Value Types

### String

```json
{
  "name": "Rahul"
}
```

### Number

```json
{
  "age": 25
}
```

### Boolean

```json
{
  "isActive": true
}
```

### Null

```json
{
  "middleName": null
}
```

### Object

```json
{
  "address": {
    "city": "Bengaluru"
  }
}
```

### Array

```json
{
  "skills": [
    "Java",
    "Spring Boot"
  ]
}
```

---

## 3.5 Multiple Key-Value Pairs

A JSON object commonly contains multiple properties:

```json
{
  "id": 101,
  "name": "Rahul",
  "department": "IT",
  "isActive": true
}
```

### Visual breakdown

```text
                         JSON Object
                              │
       ┌──────────────────────┼──────────────────────┐
       │                      │                      │
       ▼                      ▼                      ▼
   "id": 101              "name": "Rahul"       "department": "IT"
       │                      │                      │
     Number                 String                 String

                         + "isActive": true
                                  │
                                Boolean
```

---

# 4. JSON Structure — Arrays

## 4.1 What is a JSON Array?

A **JSON array** represents an **ordered collection of values**.

Arrays are enclosed within **square brackets `[ ]`**.

### Syntax

```json
[
  value1,
  value2,
  value3
]
```

### Example

```json
[
  "Java",
  "Spring Boot",
  "Kafka"
]
```

---

## 4.2 Understanding an Array Step by Step

Start with an empty array:

```json
[]
```

Add the first value:

```json
[
  "Java"
]
```

Add another:

```json
[
  "Java",
  "Spring Boot"
]
```

Add another:

```json
[
  "Java",
  "Spring Boot",
  "Kafka"
]
```

### Flow

```text
Empty Array
    │
    ▼
   [ ]
    │
    │ Add value
    ▼
[ "Java" ]
    │
    │ Add value
    ▼
[ "Java", "Spring Boot" ]
    │
    │ Add value
    ▼
[ "Java", "Spring Boot", "Kafka" ]
```

---

## 4.3 Array and Order

The order of elements in an array is significant.

```json
[
  "Java",
  "Spring Boot",
  "Kafka"
]
```

Conceptually:

```text
┌──────────┬────────────────┐
│ Position │     Value      │
├──────────┼────────────────┤
│    0     │ "Java"         │
│    1     │ "Spring Boot"  │
│    2     │ "Kafka"        │
└──────────┴────────────────┘
```

When JSON is parsed by a programming language, array elements are typically accessed using zero-based indexing.

> **Remember:** JSON defines the array as an ordered sequence; the exact syntax used to access an element depends on the programming language.

---

## 4.4 Rules of a JSON Array

1. Starts with `[`.
2. Ends with `]`.
3. Values are separated by commas.
4. Order is preserved.
5. An array can contain primitive values.
6. An array can contain objects.
7. An array can contain other arrays.
8. An array can contain mixed JSON value types.

---

## 4.5 Array of Strings

```json
[
  "Java",
  "Python",
  "Go"
]
```

Visual:

```text
Array
 │
 ├── "Java"
 ├── "Python"
 └── "Go"
```

---

## 4.6 Array of Numbers

```json
[
  10,
  20,
  30,
  40
]
```

Visual:

```text
Array
 │
 ├── 10
 ├── 20
 ├── 30
 └── 40
```

---

## 4.7 Array of Objects

This is especially common in REST API responses.

```json
[
  {
    "id": 101,
    "name": "Rahul"
  },
  {
    "id": 102,
    "name": "Priya"
  }
]
```

### Visual representation

```text
                       Employee Array
                             │
              ┌──────────────┴──────────────┐
              │                             │
              ▼                             ▼
       ┌───────────────┐             ┌───────────────┐
       │   Object 1    │             │   Object 2    │
       │               │             │               │
       │ id   → 101    │             │ id   → 102    │
       │ name → Rahul   │             │ name → Priya  │
       └───────────────┘             └───────────────┘
```

This structure can represent a **list of employees**.

---

## 4.8 Array of Arrays

An array can contain other arrays.

```json
[
  ["Java", "Spring"],
  ["React", "JavaScript"]
]
```

Visual:

```text
                    Outer Array
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
        ┌────────────┐        ┌───────────────┐
        │ Inner Array│        │  Inner Array  │
        │            │        │               │
        │ "Java"     │        │ "React"       │
        │ "Spring"   │        │ "JavaScript"  │
        └────────────┘        └───────────────┘
```

---

# 5. Putting Everything Together

The real power of JSON comes from combining **objects, key-value pairs, and arrays**.

Consider:

```json
{
  "id": 101,
  "name": "Rahul",
  "skills": [
    "Java",
    "Spring Boot",
    "Kafka"
  ],
  "address": {
    "city": "Bengaluru",
    "pincode": 560001
  }
}
```

Let's understand it from the **outside → inside**.

---

## Step 1 — Identify the Root

The JSON starts with `{` and ends with `}`.

```json
{
  ...
}
```

Therefore, the root is a **JSON object**.

```text
Root
 │
 ▼
OBJECT
```

---

## Step 2 — Identify Key-Value Pairs

Inside the root object:

```text
"id"       : 101
"name"     : "Rahul"
"skills"   : [...]
"address"  : {...}
```

So the root object contains four key-value pairs.

---

## Step 3 — Identify the Value Types

```text
"id"       → 101
             Number

"name"     → "Rahul"
             String

"skills"   → [...]
             Array

"address"  → {...}
             Object
```

---

## Step 4 — Understand the Array

The `skills` key contains an array:

```json
"skills": [
  "Java",
  "Spring Boot",
  "Kafka"
]
```

Therefore:

```text
skills
  │
  ▼
Array
  │
  ├── "Java"
  ├── "Spring Boot"
  └── "Kafka"
```

---

## Step 5 — Understand the Nested Object

The `address` key contains another object:

```json
"address": {
  "city": "Bengaluru",
  "pincode": 560001
}
```

Therefore:

```text
address
   │
   ▼
Object
   │
   ├── city
   │    └── "Bengaluru"
   │
   └── pincode
        └── 560001
```

---

## Complete Structure Map

```text
                         ROOT OBJECT
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
    "id": 101           "name": "Rahul"        "skills": [...]
        │                     │                     │
      Number                String                Array
                                                    │
                                             ┌──────┼──────┐
                                             ▼      ▼      ▼
                                          "Java" "Spring" "Kafka"

                              ┌───────────────────────────┐
                              │                           │
                              ▼                           │
                     "address": { ... }                  │
                              │                           │
                            Object                        │
                              │                           │
                         ┌────┴────┐                      │
                         ▼         ▼                      │
                       city     pincode                   │
                         │         │                      │
                         ▼         ▼                      │
                   "Bengaluru"  560001                   │
```

### Mental model

```text
JSON
 │
 └── Object
      │
      ├── Key → Value
      │
      ├── Key → Value
      │
      ├── Key → Array
      │             │
      │             ├── Value
      │             ├── Value
      │             └── Value
      │
      └── Key → Object
                    │
                    ├── Key → Value
                    └── Key → Value
```

---

# 6. JSON Syntax Rules

## 6.1 Object Syntax

```json
{
  "key": value,
  "key": value
}
```

### Remember

```text
{ }  → Object
:    → Separates key and value
,    → Separates multiple properties
```

---

## 6.2 Array Syntax

```json
[
  value,
  value,
  value
]
```

### Remember

```text
[ ]  → Array
,    → Separates array elements
```

---

## 6.3 Strings

JSON strings use **double quotes**.

Correct:

```json
"name": "Rahul"
```

Incorrect:

```json
"name": 'Rahul'
```

---

## 6.4 Numbers

Numbers do not use quotes.

Correct:

```json
{
  "age": 25
}
```

If written as:

```json
{
  "age": "25"
}
```

the value is a **string**, not a JSON number.

This distinction matters when applications validate or process the data.

---

## 6.5 Boolean Values

JSON uses:

```json
true
false
```

Correct:

```json
{
  "isActive": true
}
```

Do not use:

```json
"true"
```

if the intended value is a Boolean, because `"true"` is a string.

---

## 6.6 Null

JSON uses:

```json
null
```

Example:

```json
{
  "middleName": null
}
```

`null` represents the absence of a value.

---

# 7. Common JSON Mistakes

## Mistake 1 — Using Single Quotes

❌ Incorrect:

```json
{
  'name': 'Rahul'
}
```

✅ Correct:

```json
{
  "name": "Rahul"
}
```

---

## Mistake 2 — Missing Comma

❌ Incorrect:

```json
{
  "name": "Rahul"
  "age": 25
}
```

✅ Correct:

```json
{
  "name": "Rahul",
  "age": 25
}
```

---

## Mistake 3 — Using `=` Instead of `:`

❌ Incorrect:

```json
{
  "name" = "Rahul"
}
```

✅ Correct:

```json
{
  "name": "Rahul"
}
```

---

## Mistake 4 — Unquoted Key

❌ Incorrect:

```json
{
  name: "Rahul"
}
```

✅ Correct:

```json
{
  "name": "Rahul"
}
```

---

## Mistake 5 — Trailing Comma

❌ Avoid:

```json
{
  "name": "Rahul",
  "age": 25,
}
```

✅ Correct:

```json
{
  "name": "Rahul",
  "age": 25
}
```

---

## Mistake 6 — Confusing Object and Array

### Object

```json
{
  "name": "Rahul"
}
```

Uses:

```text
{ }
```

and contains **key-value pairs**.

### Array

```json
[
  "Java",
  "Spring Boot"
]
```

Uses:

```text
[ ]
```

and contains an **ordered collection of values**.

### Easy way to remember

```text
{ }  → "Properties of something"
[ ]  → "List of something"
```

---

# 8. Quick Revision

## JSON

```text
JSON
 │
 ├── Object
 │     └── { key-value pairs }
 │
 ├── Array
 │     └── [ ordered values ]
 │
 └── Value
       ├── String
       ├── Number
       ├── Boolean
       ├── Object
       ├── Array
       └── null
```

---

## Object

```json
{
  "name": "Rahul",
  "age": 25
}
```

**Key points:**

- Uses `{ }`
- Contains key-value pairs
- Keys are strings
- Properties are separated by commas

---

## Key-Value Pair

```json
"name": "Rahul"
```

```text
Key       Separator       Value
 │            │             │
 ▼            ▼             ▼
"name"       ":"         "Rahul"
```

---

## Array

```json
[
  "Java",
  "Spring Boot",
  "Kafka"
]
```

**Key points:**

- Uses `[ ]`
- Represents an ordered collection
- Values are separated by commas
- Can contain objects and nested arrays

---

# 9. Interview Questions

## Q1. What is JSON?

**Answer:**

JSON, or JavaScript Object Notation, is a lightweight, text-based, language-independent format used to represent and exchange structured data between applications. It is widely used in REST APIs.

---

## Q2. What is a JSON Object?

**Answer:**

A JSON object is a collection of key-value pairs enclosed within curly braces `{ }`. Each key is a string followed by a colon and its corresponding value.

Example:

```json
{
  "name": "Rahul",
  "age": 25
}
```

---

## Q3. What is a JSON key-value pair?

**Answer:**

A key-value pair associates a property name with a value using the syntax `"key": value`.

Example:

```json
"name": "Rahul"
```

Here `"name"` is the key and `"Rahul"` is the value.

---

## Q4. What is a JSON array?

**Answer:**

A JSON array is an ordered collection of values enclosed within square brackets `[ ]`. Its elements are separated by commas.

Example:

```json
[
  "Java",
  "Spring Boot",
  "Kafka"
]
```

---

## Q5. Can a JSON object contain an array?

**Answer:**

Yes. An array can be used as the value of a key.

```json
{
  "skills": [
    "Java",
    "Spring Boot",
    "Kafka"
  ]
}
```

---

## Q6. Can a JSON array contain objects?

**Answer:**

Yes. This is very common when an API returns a list of records.

```json
[
  {
    "id": 101,
    "name": "Rahul"
  },
  {
    "id": 102,
    "name": "Priya"
  }
]
```

---

# 10. Final Cheat Sheet

```text
┌────────────────────────────────────────────────────────────┐
│                    JSON CHEAT SHEET                        │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  JSON                                                       │
│  → Lightweight text-based data format                     │
│  → Used for data exchange                                  │
│  → Common in REST APIs                                     │
│                                                            │
│  OBJECT                                                     │
│  → { }                                                     │
│  → Collection of key-value pairs                           │
│                                                            │
│  KEY-VALUE                                                  │
│  → "key": value                                             │
│  → : separates key and value                               │
│  → , separates multiple properties                         │
│                                                            │
│  ARRAY                                                      │
│  → [ ]                                                     │
│  → Ordered collection of values                            │
│  → , separates elements                                    │
│                                                            │
│  VALUE TYPES                                                │
│  → String | Number | Boolean | Object | Array | null       │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

## ⭐ The Three Most Important Things to Remember

```text
        ┌─────────────────────────────────┐
        │           JSON OBJECT            │
        │              { }                │
        │                                 │
        │       "key": value              │
        │                                 │
        │   → Represents properties       │
        └─────────────────────────────────┘

                    +

        ┌─────────────────────────────────┐
        │            ARRAY                │
        │             [ ]                 │
        │                                 │
        │      value1, value2             │
        │                                 │
        │   → Represents a list           │
        └─────────────────────────────────┘

                    +

        ┌─────────────────────────────────┐
        │          KEY-VALUE              │
        │                                 │
        │       "name": "Rahul"           │
        │          │        │             │
        │         Key     Value           │
        └─────────────────────────────────┘
```

> **Memory trick:**  
> **`{ }` = Object → properties**  
> **`"key": value` = Key-Value Pair → property and its data**  
> **`[ ]` = Array → ordered list of values**
