<div align="center">

# 🐍 Python Sets — Study Notes

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Data%20Types-blueviolet?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=for-the-badge)
![Notes](https://img.shields.io/badge/Format-Cheat%20Sheet-orange?style=for-the-badge)

*A quick, clean reference for everything you need to know about sets in Python.*

</div>

---

## 📑 Table of Contents

1. [What is a Set?](#-what-is-a-set)
2. [Creating a Set](#-creating-a-set)
3. [Empty Set Gotcha](#-empty-set-gotcha)
4. [Duplicate Items](#-duplicate-items)
5. [Adding & Updating Items](#-adding--updating-items)
6. [Removing Items](#-removing-items)
7. [Built-in Functions](#-built-in-functions-with-sets)
8. [Iterating & Length](#-iterating-over-a-set--finding-length)
9. [Set Operations](#-set-operations)
10. [Checking Equality](#-checking-equality)
11. [All Set Methods](#-all-set-methods-at-a-glance)
12. [Quick Summary](#-quick-summary)

---

## 📌 What is a Set?

A **set** is a collection of **unique** data — no element can appear twice.

> 💡 **Example use case:** storing student IDs. Every ID is unique, so a set is a perfect fit.

| Property | Sets |
|----------|:----:|
| Unique elements only | ✅ |
| Ordered | ❌ |
| Indexing / slicing | ❌ |
| Mutable (can add/remove) | ✅ |
| Can hold mixed types | ✅ |
| Can hold mutable items (list, set, dict) | ❌ |

---

## 🛠️ Creating a Set

Place elements inside **curly braces `{}`**, separated by commas.

```python
# set of integers
student_id = {112, 114, 116, 118, 115}
print('Student ID:', student_id)

# set of strings
vowel_letters = {'a', 'e', 'i', 'o', 'u'}
print('Vowel Letters:', vowel_letters)

# set of mixed data types
mixed_set = {'Hello', 101, -2, 'Bye'}
print('Set of mixed data types:', mixed_set)
```

**Output**
```text
Student ID: {112, 114, 115, 116, 118}
Vowel Letters: {'u', 'a', 'e', 'i', 'o'}
Set of mixed data types: {'Hello', 'Bye', 101, -2}
```

> 📝 **Note:** Output order may differ every time you run the code, because sets have **no particular order**.

> ⚠️ A set **cannot** contain mutable elements such as lists, sets or dictionaries. Tuples, strings and numbers are fine.

---

## ⚠️ Empty Set Gotcha

Empty curly braces `{}` create an **empty dictionary**, not a set!
To create an empty set, use the **`set()`** function.

```python
empty_set = set()          # ✅ empty set
empty_dictionary = {}      # ❌ this is a dict

print('Data type of empty_set:', type(empty_set))
print('Data type of empty_dictionary:', type(empty_dictionary))
```

**Output**
```text
Data type of empty_set: <class 'set'>
Data type of empty_dictionary: <class 'dict'>
```

---

## 🔁 Duplicate Items

Duplicates are automatically removed.

```python
numbers = {2, 4, 6, 6, 2, 8}
print(numbers)   # {8, 2, 4, 6}
```

> 🧹 **Pro tip:** Convert a list to a set to quickly remove duplicates: `set([1, 1, 2, 3])` → `{1, 2, 3}`

---

## ➕ Adding & Updating Items

Sets are **mutable**, but since they're **unordered**, you **cannot** access or change elements using indexing or slicing.

### `add()` — add a single item

```python
numbers = {21, 34, 54, 12}
print('Initial Set:', numbers)

numbers.add(32)
print('Updated Set:', numbers)
```

**Output**
```text
Initial Set: {34, 12, 21, 54}
Updated Set: {32, 34, 12, 21, 54}
```

### `update()` — add many items from another collection

Works with lists, tuples, sets, etc. Only unique items are added.

```python
companies = {'Lacoste', 'Ralph Lauren'}
tech_companies = ['apple', 'google', 'apple']

companies.update(tech_companies)
print(companies)
# {'google', 'apple', 'Lacoste', 'Ralph Lauren'}
```

| Method | Adds | Argument |
|--------|------|----------|
| `add()` | one element | a single item |
| `update()` | many elements | an iterable (list, tuple, set…) |

---

## ➖ Removing Items

Use **`discard()`** to remove a specified element.

```python
languages = {'Swift', 'Java', 'Python'}
print('Initial Set:', languages)

languages.discard('Java')
print('Set after discard():', languages)
```

**Output**
```text
Initial Set: {'Python', 'Swift', 'Java'}
Set after discard(): {'Python', 'Swift'}
```

> 💡 `discard()` returns `None` and does **nothing** if the element is missing, while `remove()` raises a `KeyError`.

| Method | If element is missing |
|--------|----------------------|
| `discard(x)` | Does nothing ✅ |
| `remove(x)` | Raises `KeyError` ❌ |
| `pop()` | Removes an arbitrary item; `KeyError` if set is empty |
| `clear()` | Empties the whole set |

---

## 🧰 Built-in Functions with Sets

| Function | Description |
|----------|-------------|
| `all()` | `True` if all elements are true (or the set is empty) |
| `any()` | `True` if any element is true; `False` if the set is empty |
| `enumerate()` | Returns an enumerate object with index and value pairs |
| `len()` | Number of items in the set |
| `max()` | Largest item |
| `min()` | Smallest item |
| `sorted()` | New **sorted list** from the set (the set itself is not sorted) |
| `sum()` | Sum of all elements |

---

## 🔄 Iterating Over a Set & Finding Length

### Iterate with a `for` loop

```python
fruits = {"Apple", "Peach", "Mango"}

for fruit in fruits:
    print(fruit)
```

**Output** *(order may vary)*
```text
Mango
Peach
Apple
```

### Find number of elements with `len()`

```python
even_numbers = {2, 4, 6, 8}
print('Set:', even_numbers)
print('Total Elements:', len(even_numbers))
```

**Output**
```text
Set: {8, 2, 4, 6}
Total Elements: 4
```

---

## 🧮 Set Operations

Python sets support mathematical operations: **union, intersection, difference, symmetric difference**.

| Operation | Operator | Method | Math Symbol |
|-----------|:--------:|--------|:-----------:|
| Union | `A \| B` | `A.union(B)` | A ∪ B |
| Intersection | `A & B` | `A.intersection(B)` | A ∩ B |
| Difference | `A - B` | `A.difference(B)` | A − B |
| Symmetric Difference | `A ^ B` | `A.symmetric_difference(B)` | A △ B |

### 🔗 Union — all elements from both sets

```python
A = {1, 3, 5}
B = {0, 2, 4}

print('Union using |:', A | B)
print('Union using union():', A.union(B))
```
```text
Union using |: {0, 1, 2, 3, 4, 5}
Union using union(): {0, 1, 2, 3, 4, 5}
```

### 🎯 Intersection — only common elements

```python
A = {1, 3, 5}
B = {1, 2, 3}

print('Intersection using &:', A & B)
print('Intersection using intersection():', A.intersection(B))
```
```text
Intersection using &: {1, 3}
Intersection using intersection(): {1, 3}
```

### ✂️ Difference — in A but not in B

```python
A = {2, 3, 5}
B = {1, 2, 6}

print('Difference using -:', A - B)
print('Difference using difference():', A.difference(B))
```
```text
Difference using -: {3, 5}
Difference using difference(): {3, 5}
```

### ⚡ Symmetric Difference — everything except the common elements

```python
A = {2, 3, 5}
B = {1, 2, 6}

print('using ^:', A ^ B)
print('using symmetric_difference():', A.symmetric_difference(B))
```
```text
using ^: {1, 3, 5, 6}
using symmetric_difference(): {1, 3, 5, 6}
```

### 🧠 Visual Memory Aid

```text
 A = {2, 3, 5}      B = {1, 2, 6}

 Union (A | B)            → {1, 2, 3, 5, 6}   everything
 Intersection (A & B)     → {2}               shared
 Difference (A - B)       → {3, 5}            only in A
 Symmetric Diff (A ^ B)   → {1, 3, 5, 6}      not shared
```

---

## ⚖️ Checking Equality

Use `==` to check whether two sets contain the same elements (order doesn't matter).

```python
A = {1, 3, 5}
B = {3, 5, 1}

if A == B:
    print('Set A and Set B are equal')
else:
    print('Set A and Set B are not equal')
```
```text
Set A and Set B are equal
```

---

## 📚 All Set Methods at a Glance

| Method | Description |
|--------|-------------|
| `add()` | Adds an element to the set |
| `clear()` | Removes all elements from the set |
| `copy()` | Returns a copy of the set |
| `difference()` | Returns the difference of two or more sets as a new set |
| `difference_update()` | Removes all elements of another set from this set |
| `discard()` | Removes an element if present (does nothing if absent) |
| `intersection()` | Returns the intersection of two sets as a new set |
| `intersection_update()` | Updates the set with the intersection of itself and another |
| `isdisjoint()` | `True` if two sets have no elements in common |
| `issubset()` | `True` if another set contains this set |
| `issuperset()` | `True` if this set contains another set |
| `pop()` | Removes and returns an arbitrary element; `KeyError` if empty |
| `remove()` | Removes an element; `KeyError` if not a member |
| `symmetric_difference()` | Returns the symmetric difference as a new set |
| `symmetric_difference_update()` | Updates the set with the symmetric difference of itself and another |
| `union()` | Returns the union of sets as a new set |
| `update()` | Updates the set with the union of itself and others |

---

## ✅ Quick Summary

- 🔹 A set stores **unique, unordered** elements.
- 🔹 Create with `{}` — but use **`set()`** for an *empty* set.
- 🔹 **No indexing or slicing**; elements must be immutable.
- 🔹 Add with `add()` / `update()`; remove with `discard()` / `remove()` / `pop()`.
- 🔹 Operators: `|` union, `&` intersection, `-` difference, `^` symmetric difference.
- 🔹 Two sets are equal if they have the same elements, regardless of order.

---

<div align="center">

⭐ *If these notes helped you, give the repo a star!* ⭐

**Happy Coding! 🚀**

</div>
