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
- The method returns the largest integer in an array, including arrays containing negative numbers. If the array is empty, the method returns Integer.MIN_VALUE.

What was fixed:
- An if statement was added to check whether the array is empty before accessing its first element. This prevented the ArrayIndexOutOfBoundsException and allowed all four JUnit tests to pass.

What you learned:
- I learned that providing AI with specific requirements and identifying edge cases can improve the accuracy and reliability of generated code. I also learned that testing is necessary to verify that the generated code functions as intended.

Commit message:
- Iteration 3: final version passing all tests

---

## Final Reflection

How did AI responses change across prompts?
- The initial prompt was vague, resulting in a method that calculated the sum of the array. The second prompt generated a method that returned the largest integer. The final prompt addressed the empty array condition, allowing the method to meet all requirements.

How did testing affect your changes?
- JUnit testing helped me identify problems with each implementation. The first iteration passed one test, the second iteration passed three tests, and the final iteration passed all four tests.

What did version control help you understand?
- Git helped me understand how individual changes contribute to the development of a working program. Separate commits allowed me to track improvements, compare implementations, and maintain a history of my progress.