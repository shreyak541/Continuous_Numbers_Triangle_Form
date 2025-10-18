# Continuous Numbers (1, 2, 3, …) in Triangle Form

This Python script prints a **triangle of continuous numbers**, starting from 1 and increasing row by row.

## What Is a Continuous Number Triangle?

A **continuous number triangle** is a numeric pattern where each row displays consecutive integers, forming a right-angled triangle.

**Example for n = 5:**
```
1
2 3
4 5 6
7 8 9 10
11 12 13 14 15
```

## How It Works

1. Prompts the user to enter the number of rows (`n`)
2. Initializes a counter `num = 1`
3. Uses nested loops:
   - Outer loop controls the number of rows
   - Inner loop prints increasing numbers, updating `num` each time
4. After each row, moves to a new line

**Core Logic:**
```python
num = 1
for i in range(1, n + 1):
    for j in range(1, i + 1):
        print(num, end=" ")
        num += 1
    print()
```

## Features

- Prints continuous numbers in a triangular structure
- Demonstrates nested loops and incremental counting
- Ideal for beginners practicing number patterns

## How to Run

Save the file as `continuous_number_triangle.py` and execute:

```bash
python continuous_number_triangle.py
```
