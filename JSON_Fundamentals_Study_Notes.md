# JSON Fundamentals — Study Notes

These notes cover the structure and syntax of JSON, including objects, key-value pairs, arrays, value types, common errors, and a set of interview questions. The material is intended as a reference for understanding how JSON is used to exchange data between client and server applications.

## Contents

1. [Introduction to JSON](#1-introduction-to-json)
2. [JSON Objects](#2-json-objects)
3. [Key-Value Pairs](#3-key-value-pairs)
4. [JSON Arrays](#4-json-arrays)
5. [Combined Structures](#5-combined-structures)
6. [Syntax Rules](#6-syntax-rules)
7. [Common Errors](#7-common-errors)
8. [Summary Reference](#8-summary-reference)
9. [Interview Questions](#9-interview-questions)

---

## 1. Introduction to JSON

### 1.1 Definition

JSON (JavaScript Object Notation) is a lightweight, text-based format used to represent and exchange structured data between systems. Despite the name, JSON is language-independent and is supported by Java, Python, JavaScript, C#, Go, and most other modern programming languages.

> JSON is a standard text format for representing structured data so that different applications can exchange information easily.

### 1.2 Purpose

Client and server applications require a common format for exchanging data over a network. JSON is commonly used for this purpose in HTTP-based communication.

Example request sent from a client:

```json
{
  "name": "Rahul",
  "age": 25
}
```

Corresponding response from the server:

```json
{
  "message": "Employee created successfully"
}
```

### 1.3 Common Applications

- REST APIs
- Web and mobile applications
- Microservice communication
- Configuration files
- General data exchange between applications

### 1.4 Characteristics

| Characteristic | Description |
|---|---|
| Lightweight | Minimal structural overhead |
| Text-based | Data is represented as plain text |
| Human-readable | Straightforward for developers to read and edit |
| Machine-readable | Can be parsed programmatically by applications |
| Language-independent | Supported across most programming languages |
| Structured | Organized using objects and arrays |
| Widely supported | Native or library support in modern frameworks |

---

## 2. JSON Objects

### 2.1 Definition

A JSON object is a collection of key-value pairs enclosed in curly braces.

```json
{
  "key": value
}
```

Example:

```json
{
  "name": "Rahul",
  "age": 25,
  "city": "Bengaluru"
}
```

### 2.2 Rules

- An object begins with `{` and ends with `}`.
- Keys must be strings enclosed in double quotes.
- A colon separates each key from its value.
- Multiple key-value pairs are separated by commas.
- A value may be a string, number, boolean, null, object, or array.

### 2.3 Nested Objects

An object can contain another object as a value. This is referred to as a nested object.

```json
{
  "name": "Rahul",
  "address": {
    "city": "Bengaluru",
    "pincode": 560001
  }
}
```

---

## 3. Key-Value Pairs

### 3.1 Definition

A key-value pair associates a property name (the key) with a corresponding value, using the syntax shown below.

```json
"key": value
```

### 3.2 Key

A key identifies a piece of information and must be a string enclosed in double quotes.

| Form | Example | Valid |
|---|---|---|
| Quoted key | `"name": "Rahul"` | Yes |
| Unquoted key | `name: "Rahul"` | No |

### 3.3 Value Types

A JSON value can be one of the following types:

| Type | Example |
|---|---|
| String | `"name": "Rahul"` |
| Number | `"age": 25` |
| Boolean | `"isActive": true` |
| Null | `"middleName": null` |
| Object | `"address": { "city": "Bengaluru" }` |
| Array | `"skills": ["Java", "Spring Boot"]` |

### 3.4 Multiple Key-Value Pairs

A JSON object commonly contains several properties of different types:

```json
{
  "id": 101,
  "name": "Rahul",
  "department": "IT",
  "isActive": true
}
```

---

## 4. JSON Arrays

### 4.1 Definition

A JSON array represents an ordered collection of values, enclosed in square brackets.

```json
[
  value1,
  value2,
  value3
]
```

Example:

```json
[
  "Java",
  "Spring Boot",
  "Kafka"
]
```

### 4.2 Order and Indexing

Element order in an array is significant. When parsed by a programming language, elements are typically accessed using zero-based indexing.

| Position | Value |
|---|---|
| 0 | `"Java"` |
| 1 | `"Spring Boot"` |
| 2 | `"Kafka"` |

### 4.3 Rules

- An array begins with `[` and ends with `]`.
- Values are separated by commas.
- Order of elements is preserved.
- An array may contain primitive values, objects, or other arrays.
- An array may contain mixed value types.

### 4.4 Array of Objects

This pattern is common in REST API responses that return a list of records.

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

### 4.5 Array of Arrays

An array can contain other arrays as elements.

```json
[
  ["Java", "Spring"],
  ["React", "JavaScript"]
]
```

---

## 5. Combined Structures

Objects, key-value pairs, and arrays are typically combined together. Consider the following example:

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

Reading this structure from the outside in:

| Key | Value type | Description |
|---|---|---|
| id | Number | A single numeric value |
| name | String | A single text value |
| skills | Array | An ordered list of strings |
| address | Object | A nested object containing its own key-value pairs |

---

## 6. Syntax Rules

### 6.1 Objects

```json
{
  "key": value,
  "key": value
}
```

- `{ }` denotes an object.
- `:` separates a key from its value.
- `,` separates multiple properties.

### 6.2 Arrays

```json
[
  value,
  value,
  value
]
```

- `[ ]` denotes an array.
- `,` separates array elements.

### 6.3 Strings

JSON strings must use double quotes, not single quotes.

| Form | Example | Valid |
|---|---|---|
| Double quotes | `"name": "Rahul"` | Yes |
| Single quotes | `"name": 'Rahul'` | No |

### 6.4 Numbers

Numeric values are written without quotes. Enclosing a number in quotes changes its type to a string, which affects how applications validate and process the data.

| Written as | Resulting type |
|---|---|
| `"age": 25` | Number |
| `"age": "25"` | String |

### 6.5 Boolean Values

JSON uses the unquoted literals `true` and `false`. The quoted forms `"true"` and `"false"` are strings, not booleans.

### 6.6 Null

The literal `null` represents the intentional absence of a value.

```json
"middleName": null
```

---

## 7. Common Errors

### 7.1 Single Quotes Instead of Double Quotes

| Incorrect | Correct |
|---|---|
| `{ 'name': 'Rahul' }` | `{ "name": "Rahul" }` |

### 7.2 Missing Comma Between Properties

| Incorrect | Correct |
|---|---|
| `{ "name": "Rahul" "age": 25 }` | `{ "name": "Rahul", "age": 25 }` |

### 7.3 Using `=` Instead of `:`

| Incorrect | Correct |
|---|---|
| `{ "name" = "Rahul" }` | `{ "name": "Rahul" }` |

### 7.4 Unquoted Key

| Incorrect | Correct |
|---|---|
| `{ name: "Rahul" }` | `{ "name": "Rahul" }` |

### 7.5 Trailing Comma

| Incorrect | Correct |
|---|---|
| `{ "name": "Rahul", "age": 25, }` | `{ "name": "Rahul", "age": 25 }` |

### 7.6 Confusing Objects and Arrays

| Structure | Syntax | Contains |
|---|---|---|
| Object | `{ }` | Key-value pairs |
| Array | `[ ]` | An ordered collection of values |

---

## 8. Summary Reference

### 8.1 Structural Elements

| Element | Syntax | Description |
|---|---|---|
| Object | `{ }` | Collection of key-value pairs |
| Array | `[ ]` | Ordered collection of values |
| Key-value pair | `"key": value` | Property name and its associated data |

### 8.2 Value Types

- String
- Number
- Boolean
- Object
- Array
- null

### 8.3 Key Points

**Object**
- Uses `{ }`
- Contains key-value pairs
- Keys are strings
- Properties are separated by commas

**Array**
- Uses `[ ]`
- Represents an ordered collection
- Values are separated by commas
- Can contain objects and nested arrays

---

## 9. Interview Questions

**Q1. What is JSON?**

JSON, or JavaScript Object Notation, is a lightweight, text-based, language-independent format used to represent and exchange structured data between applications. It is widely used in REST APIs.

**Q2. What is a JSON object?**

A JSON object is a collection of key-value pairs enclosed within curly braces. Each key is a string followed by a colon and its corresponding value.

```json
{
  "name": "Rahul",
  "age": 25
}
```

**Q3. What is a JSON key-value pair?**

A key-value pair associates a property name with a value using the syntax `"key": value`.

```json
"name": "Rahul"
```

**Q4. What is a JSON array?**

A JSON array is an ordered collection of values enclosed within square brackets, with elements separated by commas.

```json
[
  "Java",
  "Spring Boot",
  "Kafka"
]
```

**Q5. Can a JSON object contain an array?**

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

**Q6. Can a JSON array contain objects?**

Yes. This is common when an API returns a list of records.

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
