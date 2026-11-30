# 🐍 Python Complete Notes

> **String Manipulation + Sets** — A clean, exam-ready study guide with examples, tables, and practice programs.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Topic](https://img.shields.io/badge/Topics-Strings%20%26%20Sets-green)
![Level](https://img.shields.io/badge/Level-Beginner-orange)

---

## 📑 Table of Contents

**Part 1 — String Manipulation**
- [🔁 Traversing a String](#1-traversing-a-string)
- [⏪ Printing in Reverse Order](#2-printing-in-reverse-order)
- [✂️ String Slicing](#3-string-slicing)
- [➕ String Operators](#4-string-operators)
- [🔍 Membership Operators](#5-membership-operators)
- [⚖️ Comparison Operators](#6-comparison-operators)
- [🔢 ord() & chr()](#7-ord--chr-functions)
- [🛠️ String Methods](#8-string-functions--methods)
- [💻 Practice Programs](#9-practice-programs)
- [🧠 Output-Based Questions](#10-output-based-questions)

**Part 2 — Python Sets**
- [📦 Creating Sets](#11-creating-sets)
- [✏️ Add & Update Items](#12-add--update-set-items)
- [🗑️ Removing Elements](#13-removing-elements)
- [🧮 Set Operations](#14-set-operations)
- [📚 Built-in Set Methods](#15-other-set-methods)

---

# 🅰️ PART 1 — STRING MANIPULATION

## 1. 🔁 Traversing a String

**Traversing** means accessing individual characters of a string — from the first character to the last. Every character sits at a unique **index** position, from `0` to `size-1`.

A `for` loop makes traversal easy:

```python
name = "lovely"

for ch in name:
    print(ch, "-", end="")

# Output: l - o - v - e - l - y -
```

---

## 2. ⏪ Printing in Reverse Order

```python
string1 = input("Enter any string: ")
print("The Reverse of", string1, "is:")
length = len(string1)

for ch in range(-1, (-length - 1), -1):
    print(string1[ch])

# Enter any string: karan
# a
# r
# a
# k
```

> 💡 **Shortcut:** `print(string1[::-1])` also reverses a string!

---

## 3. ✂️ String Slicing

**Slice** means a *part* of something — so slicing extracts a portion of a string. Each character has two index positions:

| Index type | Example: `"WELCOME"` |
|------------|----------------------|
| **Forward**  | `W(0) E(1) L(2) C(3) O(4) M(5) E(6)` |
| **Backward** | `W(-7) E(-6) L(-5) C(-4) O(-3) M(-2) E(-1)` |

**Syntax:** `string[start : stop : step]`

```python
str1 = "wonderful"

print(str1[0:6])     # 'wonder'
print(str1[0:3])     # 'won'
print(str1[3:6])     # 'der'
print(str1[-1:-3])   # ''        (start must come before stop)
print(str1[-3:-1])   # 'fu'
print(str1[-3:0])    # ''
print(str1[0::2])    # 'Wnefl'   (step = 2, skip characters)
print(str1[3:3])     # ''
print(str1[3:4])     # 'd'
print(str1[-5:-2])   # 'erf'
print(str1[:-2])     # 'wonderf'
print(str1[:4])      # 'wond'
print(str1[-3:])     # 'ful'
print(str1[::-1])    # 'lufrednow'  (full reverse!)
```

### ✨ Interesting Slicing Facts

- For any index position `n`: `str1[:n] + str1[n:]` returns the **original string**
- Slicing **never raises an error** with out-of-range indices:
  - `str1[10]` ❌ → `IndexError`
  - `str1[10:15]` ✅ → returns an empty string `''`

---

## 4. ➕ String Operators

Two basic operators are allowed with strings:

| Operator | Name | Purpose |
|----------|------|---------|
| `+` | Concatenation | Joins two strings |
| `*` | Replication | Repeats a string |

```python
# Concatenation
A = "Tom"
B = "Jerry"
C = A + "&" + B
print(C)          # Tom&Jerry

# Replication
Line = "go"
print(Line * 3, "Govinda")   # gogogo Govinda
```

> ⚠️ **Notes:**
> - You **cannot add** a number and a string using `+`
> - You **cannot multiply** string by string using `*` — only `number * number` or `string * number`

---

## 5. 🔍 Membership Operators

Membership operators (`in` and `not in`) check for the presence of character(s) in a string.

| Expression | Output |
|------------|--------|
| `'a' in 'python'` | `False` |
| `'a' in 'java'` | `True` |
| `'per' in 'operators'` | `True` |
| `'men' in 'membership'` | `False` |
| `'Man' in 'manipulation'` | `False` (case-sensitive!) |
| `'Pre' not in 'presence'` | `True` |

---

## 6. ⚖️ Comparison Operators

Comparison operators (`==`, `!=`, `>`, `<`, `>=`, `<=`) work on strings — comparison happens **character by character**, based on **ASCII codes**.

```python
str1 = "program"
str2 = "python"
str3 = "Python"

print(str1 == str2)      # False
print(str1 != str2)      # True
print(str2 == 'python')  # True
print(str2 > str3)       # True  ('p' = 112 > 'P' = 80)
```

### 📊 ASCII Reference Table

| Characters | ASCII Code |
|------------|------------|
| `A–Z` | 65 – 90 |
| `a–z` | 97 – 122 |
| `0–9` | 48 – 57 |

---

## 7. 🔢 ord() & chr() Functions

Python lets you find the **ordinal (ASCII/Unicode)** value of a character, and vice versa:

```python
>>> ord('A')
65

>>> chr(66)
'B'
```

---

## 8. 🛠️ String Functions / Methods

**Syntax:** `string.functionName(arguments)`

### 📝 Case Methods

| Method | Purpose | Example | Result |
|--------|---------|---------|--------|
| `capitalize()` | First letter of sentence → capital | `"i love india".capitalize()` | `I love india` |
| `title()` | First letter of **every word** → capital | `"hello how are you".title()` | `Hello How Are You` |
| `upper()` | Entire string → capital | `"i love teaching".upper()` | `I LOVE TEACHING` |
| `lower()` | Entire string → small | `"HELLO".lower()` | `hello` |

### 🔎 Search & Count Methods

| Method | Purpose | Notes |
|--------|---------|-------|
| `len(string)` | Returns number of characters | Includes spaces |
| `count(sub, [start, [end]])` | Number of occurrences of substring | Returns `0` if not found |
| `find(sub, [start, [end]])` | Index position of substring | Returns `-1` if not found |
| `index(sub)` | Index position of substring | **Raises error** if not found |

```python
str1 = "i love india. india is best"

print(str1.find('india'))       # 7
print(str1.find('india', 10))   # 14
print(str1.count('india'))      # 2
```

### ✅ Testing Methods (return `True` / `False`)

| Method | Returns True when... |
|--------|---------------------|
| `isalnum()` | All characters are alphanumeric (a–z, A–Z, 0–9) |
| `isalpha()` | All characters are alphabets |
| `isdigit()` | All characters are digits |
| `islower()` | All letters are lowercase |
| `isupper()` | All letters are uppercase |
| `isspace()` | String contains **only** whitespace |

```python
print("Test123".isalnum())    # True
print("Test@123".isalnum())   # False
print("indian".islower())     # True
print("waTer".islower())      # False
print("INDIAN".isupper())     # True
print("INDI@".isupper())      # True  (symbols are ignored)
print("computer".isalpha())   # True
print("#trending".isalpha())  # False
print("2468".isdigit())       # True
print("123go".isdigit())      # False
print(" ".isspace())          # True
```

### ✂️ Splitting & Stripping Methods

| Method | Purpose |
|--------|---------|
| `split([delimiter])` | Splits string into a **list** (default delimiter: space) |
| `partition(sep)` | Divides string into a **tuple** of 3: `(head, sep, tail)` |
| `strip([chars])` | Removes leading **and** trailing characters |
| `lstrip([chars])` | Removes leading characters only |
| `rstrip([chars])` | Removes trailing characters only |
| `replace(old, new)` | Replaces old text with new text |

```python
msg = "INDIA IS MY COUNTRY"
print(msg.split())
# ['INDIA', 'IS', 'MY', 'COUNTRY']

msg = "1,Mohit,Sales,9000"
print(msg.split(','))
# ['1', 'Mohit', 'Sales', '9000']

msg = "the quick brown fox jumps over the lazy dog"
print(msg.partition('jumps'))
# ('the quick brown fox', 'jumps', 'over the lazy dog')

print(msg.partition('hello'))
# ('the quick brown fox jumps over the lazy dog', '', '')
```

```python
str1 = "|NOTICE|"
print(len(str1.strip()))      # 6  → '|' removed from both ends
print(len(str1.lstrip()))     # 8
print(len(str1.rstrip()))     # 7
```

> 💡 **Note:** If `chars` is passed to any `strip()` function, *all possible combinations* of those characters are checked. E.g. passing `"mco"` strips `m`, `c`, `o` in any combination:

```python
str1 = "python4csip.com"
str1 = str1.strip("mco")
print(str1)                   # 'python4csip.'
```

```python
msg = "you sea i sea everyone sea"
print(msg.replace('sea', 'see'))
# you see i see everyone see
```

---

## 9. 💻 Practice Programs

### 🅰️ Print the short form of a name (AAMIR → A.)

```python
string = input("Enter any string: ")
print(string[0], ".", sep="", end="")

for ch in range(1, len(string)):
    if string[ch] == ' ':
        print(string[ch + 1], ".", sep="", end="")
```

### 🔊 Count vowels in a string

```python
str1 = input("Enter any String: ")
count = 0

for s in str1:
    if s in 'aeiouAEIOU':
        count += 1

print("Total Vowels occurs are:", count)
```

### 🪜 Print a growing pattern (AAMIR)

```python
name = input("Enter any name: ")
for i in range(0, len(name) + 1):
    print(name[0:i])

# A
# AA
# AAM
# AAMI
# AAMIR
```

### 🔺 Print a # triangle pattern

```python
string = '#'
pattern = ''

for i in range(5):
    pattern += string
    print(pattern)

# #
# ##
# ###
# ####
# #####
```

### 🔤🆎🔢 Count uppercase, lowercase, digits & words

```python
line = input("Enter any line: ")
u = l = d = 0
w = 1

for ch in line:
    if ch.isupper():
        u += 1
    elif ch.islower():
        l += 1
    elif ch.isdigit():
        d += 1
    elif ch == ' ':
        w += 1

print("Total Upper case alphabets are:", u)
print("Total Lower case alphabets are:", l)
print("Total Digits are:", d)
print("Total Words are:", w)
```

---

## 10. 🧠 Output-Based Questions

### Q1 — Just a minute! What's the output?

```python
s1 = 'try'
s2 = 'again'
n1 = 8
n2 = 5

print(s1 + s2)   # tryagain      ✅ concatenation
print(s2 * n2)   # againagainagainagainagain ✅ replication
print(s1 + n1)   # ❌ TypeError — cannot add string + number
print(s2 * s1)   # ❌ TypeError — cannot multiply string * string
```

### Q2 — Trace the code for inputs: (i) `aabbcc` (ii) `aaccbb` (iii) `abcc`

```python
string = input("Enter a string: ")
count = 3

while True:
    if string[0] == 'a':
        string = string[2:]
    elif string[-1] == 'b':
        string = string[:2]
    else:
        count += 1
        break

print(string)
print(count)
```

| Input | Output `string` | Output `count` |
|-------|----------------|----------------|
| `aabbcc` | `bbcc` | `4` |
| `aaccbb` | `cc` | `4` |
| `abcc` | `cc` | `4` |

**Explanation for `aabbcc`:**
1. `string[0] == 'a'` → slice off first 2 chars → string = `bbcc`
2. `'b'` ≠ condition on `string[-1]` (`c`), so `else` → `count = 4`, `break`

### Q3 — What do these expressions return?

```python
a) "Hello World".upper().lower()      # 'hello world'
b) "Hello World".lower().upper()      # 'HELLO WORLD'
c) "Hello World".find("Wor", 1, 6)    # -1  ('Wor' not fully in index 1–5)
d) "Hello World".find("Wor")          # 6
e) "Hello World".find("wor")          # -1  (case-sensitive)
f) "Hello World".isalpha()            # False (space is not alpha)
g) "Hello World".isalnum()            # False (space is not alnum)
h) "1234".isdigit()                   # True
```

### Q4 — Predict the output

```python
s = "0123456789"
print(s[3], ',', s[0:3], '-', s[2:5])
# 3 , 012 - 234

print(s[:3], ',', s[3:], '-', s[3:100])
# 012 , 3456789 - 3456789

print(s[20:], ',', s[2:1], '-', s[1:1])
#  ,  -        (all empty strings!)
```

```python
y = str(123)
x = "hello" * 3
print(x, y)
# hellohellohello 123

x = "hello" + "world"
y = len(x)
print(y, x)
# 10 helloworld
```

---

# 🅱️ PART 2 — PYTHON SETS

## 11. 📦 Creating Sets

A **set** is a collection of **unique data** — elements cannot be duplicated. Great for storing things like student IDs.

Sets can hold any number of items of different types (int, float, tuple, string), **but not** mutable elements like lists, sets, or dictionaries.

```python
# Set of integers
student_id = {112, 114, 116, 118, 115}
print(student_id)      # {112, 114, 115, 116, 118}

# Set of strings
vowel_letters = {'a', 'e', 'i', 'o', 'u'}
print(vowel_letters)   # {'a', 'e', 'i', 'o', 'u'}

# Mixed data types
mixed_set = {'Hello', 101, -2, 'Bye'}
print(mixed_set)       # {'Hello', 'Bye', 101, -2}
```

> ⚠️ Set elements may print in a **different order** each time — sets are unordered!

### Empty Set — the tricky part!

Empty curly braces `{}` create an **empty dictionary**, not a set:

```python
empty_set = set()
empty_dictionary = {}

print(type(empty_set))        # <class 'set'>
print(type(empty_dictionary)) # <class 'dict'>
```

### Duplicates? Not allowed!

```python
numbers = {2, 4, 6, 6, 2, 8}
print(numbers)   # {8, 2, 4, 6}  (duplicates removed!)
```

---

## 12. ✏️ Add & Update Set Items

Sets are **mutable**, but since they are **unordered**, ❌ **indexing and slicing are NOT supported**.

### `add()` — add a single item

```python
numbers = {21, 34, 54, 12}
numbers.add(32)
print(numbers)   # {32, 34, 12, 21, 54}
```

### `update()` — add items from any collection (list, tuple, set...)

```python
companies = {'Lacoste', 'Ralph Lauren'}
tech_companies = ['apple', 'google', 'apple']

companies.update(tech_companies)
print(companies)
# {'google', 'apple', 'Lacoste', 'Ralph Lauren'}
```

---

## 13. 🗑️ Removing Elements

### `discard()` — removes element (silent if not found)

```python
languages = {'Swift', 'Java', 'Python'}
languages.discard('Java')
print(languages)   # {'Python', 'Swift'}
```

| Method | If element NOT present |
|--------|------------------------|
| `discard(x)` | Does nothing ❌ no error |
| `remove(x)` | Raises `KeyError` ⚠️ |
| `pop()` | Removes & returns arbitrary element (raises `KeyError` if empty) |
| `clear()` | Removes **all** elements |

### Built-in Functions with Sets

| Function | Description |
|----------|-------------|
| `all()` | `True` if all elements are true (or set is empty) |
| `any()` | `True` if any element is true (empty → `False`) |
| `enumerate()` | Returns (index, value) pairs |
| `len()` | Number of items in the set |
| `max()` / `min()` | Largest / smallest item |
| `sorted()` | Returns a **new sorted list** (doesn't sort the set itself) |
| `sum()` | Sum of all elements |

### Iterate over a Set

```python
fruits = {"Apple", "Peach", "Mango"}
for fruit in fruits:
    print(fruit)
```

---

## 14. 🧮 Set Operations

### ➕ Union — `|` or `union()` → all elements of A and B

```python
A = {1, 3, 5}
B = {0, 2, 4}

print(A | B)            # {0, 1, 2, 3, 4, 5}
print(A.union(B))       # {0, 1, 2, 3, 4, 5}
```

### 🔀 Intersection — `&` or `intersection()` → common elements

```python
A = {1, 3, 5}
B = {1, 2, 3}

print(A & B)                 # {1, 3}
print(A.intersection(B))     # {1, 3}
```

### ➖ Difference — `-` or `difference()` → in A but NOT in B

```python
A = {2, 3, 5}
B = {1, 2, 6}

print(A - B)               # {3, 5}
print(A.difference(B))     # {3, 5}
```

### 💠 Symmetric Difference — `^` or `symmetric_difference()` → all except common

```python
A = {2, 3, 5}
B = {1, 2, 6}

print(A ^ B)                         # {1, 3, 5, 6}
print(A.symmetric_difference(B))     # {1, 3, 5, 6}
```

### ⚖️ Check if two sets are equal — `==`

```python
A = {1, 3, 5}
B = {3, 5, 1}

if A == B:
    print('Set A and Set B are equal')

# Set A and Set B are equal  (order doesn't matter!)
```

---

## 15. 📚 Other Set Methods

| Method | Description |
|--------|-------------|
| `add()` | Adds an element to the set |
| `clear()` | Removes all elements from the set |
| `copy()` | Returns a copy of the set |
| `difference()` | Difference of two or more sets as a new set |
| `difference_update()` | Removes elements of another set from this set |
| `discard()` | Removes an element (no error if not present) |
| `intersection()` | Intersection as a new set |
| `intersection_update()` | Updates set with intersection of itself and another |
| `isdisjoint()` | `True` if two sets have a null intersection |
| `issubset()` | `True` if another set contains this set |
| `issuperset()` | `True` if this set contains another set |
| `pop()` | Removes and returns an arbitrary element (raises `KeyError` if empty) |
| `remove()` | Removes an element (raises `KeyError` if not a member) |
| `symmetric_difference()` | Symmetric difference as a new set |
| `symmetric_difference_update()` | Updates set with symmetric difference |
| `union()` | Union as a new set |
| `update()` | Updates set with the union of itself and others |

---

## 🎯 Quick Revision Cheat Sheet

| Concept | Key Point |
|---------|-----------|
| String indexing | `0` to `len-1` (forward), `-1` to `-len` (backward) |
| Reverse string | `s[::-1]` |
| Slicing out-of-range | Returns `''`, never an error |
| `+` on strings | Concatenation only (never string + number) |
| `*` on strings | Replication only (never string * string) |
| String comparison | Character-by-character via **ASCII** |
| `find()` vs `index()` | `-1` vs `error` when not found |
| Sets | Unordered, unique, mutable, **no indexing** |
| Empty set | `set()` — NOT `{}` (that's a dict!) |
| Set ops | `\|` union, `&` intersection, `-` difference, `^` symmetric diff |

---

> 📘 *Compiled from class notes & tutorials — for learning and exam preparation.*
> ⭐ If these notes helped you, consider giving the repo a star!
