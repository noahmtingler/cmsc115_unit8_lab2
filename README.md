# Reflection – AI Number Program Lab

##  Student Name:
- Noah Tingler
##  GitHub Repository Link:
https://github.com/noahmtingler/cmsc115_unit8_lab2

## Iteration 1

What the AI code does:
- The AI-generated method uses an enhanced for loop to calculate and return the sum of all integers in the array.

Tests passed/failed:
- The testBasicArray(), testNegativeNumbers(), and testEmptyArray() tests failed. The remaining tests passed.

What surprised you:
- I was surprised that the AI assumed the method was supposed to calculate the sum of the array. Although the code compiled successfully, it did not produce the expected results because the original prompt did not specify what the method should calculate.

Commit message:
- Iteration 1: AI-generated implementation

---

## Iteration 2

What changed:
- The AI-generated method now initializes a variable named largest using the first element of the array. It then compares each remaining element and returns the largest integer instead of calculating the sum.

What improved:
- The method now correctly identifies the largest integer in an array, including arrays containing negative numbers. All tests passed except testEmptyArray().

What still failed and why:
- The testEmptyArray() test failed with an ArrayIndexOutOfBoundsException because the method attempts to access values[0] when the array is empty.

Commit message:
-  Iteration 2: largest value implementation

---

## Iteration 3

Final behavior:
-

What was fixed:
-

What you learned:
-

Commit message:
-

---

## Final Reflection

- How did AI responses change across prompts?
- How did testing affect your changes?
- What did version control help you understand?