# 🐍 Strings in Python

> **A complete guide to string handling in Python** — declaration, indexing, operators, and built-in functions & methods.

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Strings-yellow?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-green?style=for-the-badge)

---

## 📌 Table of Contents

- [📝 String Declaration](#-string-declaration)
- [🔢 String Indexing](#-string-indexing)
- [➕ String Operators](#-string-operators)
- [🛠️ String Functions & Methods](#️-string-functions--methods)
- [🆚 Quick Reference Cheat Sheet](#-quick-reference-cheat-sheet)
- [📄 License](#-license)

---

## 📝 String Declaration

In Python, strings can be created by enclosing a **single character** or a **sequence of characters** in quotes.

Python allows us to use:
- ✅ Single quotes `'...'`
- ✅ Double quotes `"..."`
- ✅ Triple quotes `'''...'''`

> 💡 In Python, strings are treated as a **sequence of characters**. Python doesn't support the `char` data type — a single character written as `'p'` is treated as a **string of length 1**.

### 🧪 Example

```python
str1 = 'Hello Python'
str2 = "Hello Python"
str3 = '''Hello Python'''
```

---

## 🔢 String Indexing

Like other programming languages, the indexing of Python strings starts from **0**.

For example, the string `"HELLO"` is indexed as:

| Character | `H` | `E` | `L` | `L` | `O` |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **Positive Index** | 0 | 1 | 2 | 3 | 4 |
| **Negative Index** | -5 | -4 | -3 | -2 | -1 |

```python
str = "HELLO"

str[0]   # 'H'
str[1]   # 'E'
str[4]   # 'O'

str[-1]  # 'O'  → last item
str[-2]  # 'L'  → second last item
str[-4]  # 'E'
```

> 💡 Python also supports **negative indexing** — the index `-1` refers to the last item, `-2` to the second last item, and so on.

---

## ➕ String Operators

| Operator | Name | Description |
|:---|:---|:---|
| `+` | **Concatenation** | Joins two or more strings together. |
| `*` | **Repetition** | Concatenates multiple copies of the same string. |
| `[]` | **Slice** | Accesses a character (substring) at a specific index. |
| `[:]` | **Range Slice** | Accesses characters from a specified range. |
| `in` | **Membership** | Returns `True` if a substring is present in the string. |
| `not in` | **Membership** | Returns `True` if a substring is **not** present in the string. |
| `r` / `R` | **Raw String** | Suppresses escape sequences (e.g., `\n` is treated literally). |
| `%` | **Formatting** | Performs string formatting using C-style format specifiers like `%d`, `%f`, `%s`. |

### 🧪 Example — `str_op_demo.py`

```python
str1 = "Hello"
str2 = "World"

print(str1 * 3)                        # HelloHelloHello
print(str1 + str2)                     # HelloWorld
print(str1[4])                         # o
print(str1[2:4])                       # ll
print('w' in str1)                     # False  → 'w' is not present in str1
print('Wo' not in str2)                # False  → 'Wo' IS present in str2
print(r'Hello\n world')                # Hello\n world  → printed as-is (raw string)
print("The string str1: %s" % (str1))  # The string str1: Hello
```

### 📤 Output

```text
HelloHelloHello
HelloWorld
o
ll
False
False
Hello\n world
The string str1: Hello
```

---

## 🛠️ String Functions & Methods

Python provides various **in-built functions & methods** for string handling:

`len()` • `lower()` • `upper()` • `replace()` • `join()` • `split()` • `find()` • `index()` • `isalnum()` • `isdigit()` • `isnumeric()` • `islower()` • `isupper()`

---

### 1️⃣ `len()`

Returns the **length** of the given string.

**Syntax:**
```python
len(string)
```

**Example — `str_len_demo.py`**
```python
str1 = "Python Language"
print(len(str1))
```

**Output:**
```text
15
```

---

### 2️⃣ `lower()`

Returns all characters of the given string in **lowercase**.

**Syntax:**
```python
str.lower()
```

**Example — `str_lower_demo.py`**
```python
str1 = "PyTHOn"
print(str1.lower())
```

**Output:**
```text
python
```

---

### 3️⃣ `upper()`

Returns all characters of the given string in **UPPERCASE**.

**Syntax:**
```python
str.upper()
```

**Example — `str_upper_demo.py`**
```python
str1 = "PyTHOn"
print(str1.upper())
```

**Output:**
```text
PYTHON
```

---

### 4️⃣ `replace()`

Replaces an **old sequence of characters** with a **new sequence**.

**Syntax:**
```python
str.replace(old, new[, count])
```

**Example — `str_replace_demo.py`**
```python
str = "Java is Object-Oriented and Java"
str2 = str.replace("Java", "Python")
print("Old String:\n", str)
print("New String:\n", str2)

str3 = str.replace("Java", "Python", 1)   # replaces only the 1st occurrence
print("\nOld String:\n", str)
print("New String:\n", str3)
```

**Output:**
```text
Old String: Java is Object-Oriented and Java
New String: Python is Object-Oriented and Python

Old String: Java is Object-Oriented and Java
New String: Python is Object-Oriented and Java
```

---

### 5️⃣ `split()`

Splits the string into a **list**. Splits on **spaces** by default, or on a given **separator** if specified.

**Syntax:**
```python
str.split([sep])
```

**Example — `str_split_demo.py`**
```python
str1 = "Python is a programming language"
str2 = str1.split()
print(str1); print(str2)

str1 = "Python,is,a,programming,language"
str2 = str1.split(sep=',')
print(str1); print(str2)
```

**Output:**
```text
Python is a programming language
['Python', 'is', 'a', 'programming', 'language']
Python,is,a,programming,language
['Python', 'is', 'a', 'programming', 'language']
```

---

### 6️⃣ `find()`

Finds a substring and returns the **index of the first match**. Returns **-1** if the substring is not found.

**Syntax:**
```python
str.find(sub[, start[, end]])
```

**Example — `str_find_demo.py`**
```python
str1 = "python is a programming language"
str2 = str1.find("is")
str3 = str1.find("java")
str4 = str1.find("p", 5)
str5 = str1.find("i", 5, 25)
print(str2, str3, str4, str5)
```

**Output:**
```text
7 -1 12 7
```

---

### 7️⃣ `index()`

Same as `find()`, **except it raises an error** on failure. Returns the index of the first occurrence, and a **ValueError** if no match is found.

**Syntax:**
```python
str.index(sub[, start[, end]])
```

**Example — `str_index_demo.py`**
```python
str1 = "python is a programming language"
str2 = str1.index("is")
print(str2)

str3 = str1.index("p", 5)
print(str3)

str4 = str1.index("i", 5, 25)
print(str4)

str5 = str1.index("java")   # ❌ ValueError: substring not found
```

**Output:**
```text
7
12
7
ValueError: substring not found
```

---

### 8️⃣ `isalnum()`

Checks whether **all characters** of the string are **alphanumeric** (letters or numbers only).

> ⚠️ Special characters and even **spaces** are **not allowed**.

**Syntax:**
```python
str.isalnum()
```

**Example — `str_al_demo.py`**
```python
str1 = "python"
str2 = "python123"
str3 = "12345"
str4 = "python@123"
str5 = "python 123"

print(str1.isalnum())   # True
print(str2.isalnum())   # True
print(str3.isalnum())   # True
print(str4.isalnum())   # False  → '@' is special
print(str5.isalnum())   # False  → space not allowed
```

**Output:**
```text
True
True
True
False
False
```

---

### 9️⃣ `isdigit()`

Returns `True` if **all characters** in the string are **digits**, otherwise returns `False`.

**Syntax:**
```python
str.isdigit()
```

**Example — `str_digit_demo.py`**
```python
str1 = "12345"
str2 = "python123"
str3 = "123-45-78"
str4 = "ⅢⅣ"        # Roman numerals
str5 = "\u00B23"   # ²3
str6 = "\u00BD"    # ½

print(str1.isdigit())   # True
print(str2.isdigit())   # False
print(str3.isdigit())   # False
print(str4.isdigit())   # False
print(str5.isdigit())   # True
print(str6.isdigit())   # False
```

**Output:**
```text
True
False
False
False
True
False
```

---

### 🔟 `isnumeric()`

Checks whether **all characters** of the string are **numeric characters**. Returns `True` if all characters are numeric, otherwise `False`.

**Syntax:**
```python
str.isnumeric()
```

**Example — `str_numeric_demo.py`**
```python
str1 = "12345"
str2 = "python123"
str3 = "123-45-78"
str4 = "ⅢⅣ"        # Roman numerals → numeric!
str5 = "\u00B23"   # ²3
str6 = "\u00BD"    # ½ → numeric!

print(str1.isnumeric())   # True
print(str2.isnumeric())   # False
print(str3.isnumeric())   # False
print(str4.isnumeric())   # True
print(str5.isnumeric())   # True
print(str6.isnumeric())   # True
```

**Output:**
```text
True
False
False
False
True
True
```

---

### 1️⃣1️⃣ `islower()`

Returns `True` if **all characters** in the string are in **lowercase**, otherwise returns `False`.

**Syntax:**
```python
str.islower()
```

**Example — `str_islower_demo.py`**
```python
str1 = "python"
str2 = "PytHOn"

print(str1.islower())   # True
print(str2.islower())   # False
```

**Output:**
```text
True
False
```

---

### 1️⃣2️⃣ `isupper()`

Returns `True` if **all characters** in the string are in **UPPERCASE**, otherwise returns `False`.

**Syntax:**
```python
str.isupper()
```

**Example — `str_isupper_demo.py`**
```python
str1 = "PYTHON"
str2 = "PytHOn"

print(str1.isupper())   # True
print(str2.isupper())   # False
```

**Output:**
```text
True
False
```

---

## 🆚 Quick Reference Cheat Sheet

| Method | What it does | Returns |
|:---|:---|:---|
| `len(s)` | Length of string | `int` |
| `s.lower()` | All chars → lowercase | `str` |
| `s.upper()` | All chars → UPPERCASE | `str` |
| `s.replace(o, n[, c])` | Replace old with new | `str` |
| `s.split([sep])` | Split into a list | `list` |
| `s.find(sub)` | Find first match index | `int` or `-1` |
| `s.index(sub)` | Find first match index | `int` or **Error** |
| `s.isalnum()` | Alphanumeric check (no spaces/symbols) | `bool` |
| `s.isdigit()` | All digits check | `bool` |
| `s.isnumeric()` | All numeric chars (incl. fractions, roman) | `bool` |
| `s.islower()` | All lowercase check | `bool` |
| `s.isupper()` | All uppercase check | `bool` |

---

## 📄 License

This document is for **educational purposes**. Feel free to use and share. 🎓

---

<div align="center">

**⭐ If you found this helpful, give it a star! ⭐**

Made with ❤️ for Python learners

</div>
