# Tandemloop Screening Test – Arun Kumar

## Candidate Information
**Name:** Arun Kumar  
**Role Applied:** Full Stack Developer  
**Language Used:** Python 3.10  
**Submission Date:** 31 October 2025  

---

## About This Repository
This repository contains my solutions for the **Stage-1: Screening Test** conducted by **Tandemloop**.  
All programs are written in **Python** and follow the required format:
- 4 separate files named `Problem-1.py`, `Problem-2.py`, `Problem-3.py`, and `Problem-4.py`
- A `README.md` file describing the problems, logic, and execution instructions.

Each program is self-contained and can be executed independently.

---

## Problem 1: Calculator Using Class

### Problem Statement
Create a small calculator that performs operations such as **Addition**, **Subtraction**, **Multiplication**, and **Division** using a class.

**Inputs:**
- `a` → double
- `b` → double
- `type of operation` → string

---

### Logic
- A `Calculator` class is defined with four methods: `add`, `subtract`, `multiply`, and `divide`.
- The user inputs two numbers and an operation type.
- The program executes the corresponding method and prints the result.

---

### Code File
`Problem-1.py`

### How to Run
```bash
python Problem-1.py
```


## Problem 2: Generate Odd Number Series

### Problem Statement
With a single integer `a` as input, generate a series of odd numbers until `a = x`.

---

### Logic
- Generate a sequence of odd numbers using the formula `2*i + 1` for `i` in range(`a`).
- Print all numbers separated by commas.

---

### Code File
`Problem-2.py`

### How to Run
```bash
python Problem-2.py
```


## Problem 3: Conditional Odd Number Series

### Problem Statement
With a single integer as input, generate the following until `a = x`

---

### Logic
- If the input number is even, reduce it by 1 (to follow the same pattern as the previous odd number).
- Then generate the odd number series using `(2*i + 1)` for `(a + 1)//2` terms.

---

### Code File
`Problem-3.py`

###  How to Run
```bash
python Problem-3.py
```


## Problem 4: Count Multiples of 1–9 in a List

### Problem Statement
Get the total count of numbers in a given list that are multiples of each number from 1 to 9.


### Logic
- Loop through numbers 1 to 9.
- For each number, count how many elements in the list are divisible by it (`n % i == 0`).
- Store results in a dictionary `{divisor: count}`.

---

### Code File
`Problem-4.py`

### How to Run
```bash
python Problem-4.py
```

---

## How to Run All Programs

Make sure **Python 3.x** is installed.  
Then open a terminal in the project folder and run each file:

```bash
python Problem-1.py
python Problem-2.py
python Problem-3.py
python Problem-4.py
```

Each file will prompt for inputs or display output directly.

---
