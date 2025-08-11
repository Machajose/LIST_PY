# Python Lists – Example Project

## 📌 Overview
This project demonstrates how to create, access, and manipulate **lists** in Python.  
A list is a **data structure** in Python used to store multiple items in a single variable. Lists are **ordered, mutable, and allow duplicate values**.

---

## 📝 Example Code
```python
# Creating a list of fruits
fruits = ["apple", "banana", "cherry", "mango"]

# Accessing an item
print(fruits[0])  # Output: apple

# Adding an item
fruits.append("orange")

# Removing an item
fruits.remove("banana")

# Finding the index of an item
position = fruits.index("cherry")
print(position)  # Output: 2

# Displaying all items
for fruit in fruits:
    print(fruit)
