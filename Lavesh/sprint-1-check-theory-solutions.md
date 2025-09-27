# Solutions

1. Early computers were mechanical or used vacuum tubes,  
   like ENIAC, which was huge and consumed a lot of power.

   The invention of the transistor in 1947 replaced vacuum tubes, making computers much smaller and faster.

   This breakthrough led to the development of modern computers and eventually microprocessors.

---

2. CLI is much faster than GUI and by CLI we can give direct
commands to computer.

   Ex - when we want to open a file by using CLI you can open it cd command but if you use you have to search for the file on the interface and then have to click on it

---

3. step_1 - type vim hello.txt

   step_2 - press i for typing (type whatever you like)

   step_3 - press Esc for exiting from inserting mode

   step_4 - type :wq for saving and exiting vim

---

4. ls – Lists the files and folders in the current directory.

   cd– Changes the current directory (e.g., cd Documents).

   pwd – Shows the full path of the directory you are currently in

   rm – Deletes files (use rm -r to delete folders)

---

5. A version control system (VCS) helps you track changes to your code over time, so you can go back to previous versions if something breaks or compare what changed.

   Real-world example:
   Imagine you’re building a personal portfolio website — with VCS (like Git), you can safely experiment with a new design on a separate branch, and if you mess things up, you can instantly roll back to your last working version without losing your progress.

---

6. git commit saves your changes locally in your Git
   repository, creating a snapshot of your project’s state.
   git push sends those committed changes to a remote repository (like GitHub) so they’re backed up and shareable.

---

7. step_1 - Sign in to GitHub.

   step_2 - Click “+ → New repository”, name it, and create it.

   step_3-Open the repo, click “Add file → Upload files”, select your file.

   step_4-Add a commit message and click “Commit changes”.
   Your file is now on GitHub.

---

8. Python – Easy to read and write because it looks like plain  English.

   JavaScript – Lets you quickly see results in a web browser, so it’s fun and simple to learn.

   They’re easier because you don’t need to worry about how the computer actually works inside.

---

9. Compiler – Translates the whole program into machine code before running it. Example: C.

   Interpreter – Translates and runs the program line by line, executing as it goes. Example: Python.

---

10. Traditional compiler: Converts the whole program to machine  code before running.

   JIT compiler: Converts code to machine code while the program runs, making it faster than interpretation.
---
11.A transpiler (source-to-source compiler) converts code into another version or language without changing its behavior.

     Why useful?

     Makes modern features run on old environments.

     Helps in cross-platform compatibility.

     Keeps code readable (unlike compilers).

     Babel (JavaScript transpiler):

     Converts ES6+ → ES5.

     Supports plugins/presets for new JS features.

     Widely used in React, Node.js projects.
---

12. Efficiency – Uses minimal time and resources.

    User-friendly – Easy to learn and operate.

    Reliability – Works correctly and consistently without errors.

13. Execution time – Measure how long each program takes to run (using timers, profilers).

    Memory usage – Track how much RAM each program consumes during execution

---

```c
   14. START

     READ n

     FOR i = 2 TO n-1

     IF n MOD i = 0 THEN

     PRINT "Not Prime"

     STOP

     END FOR

     PRINT "Prime"

     END 
  ```
---
```c
15.
   CPU
  +-----+
  |     |  <-- asks for data
  +-----+
     |
     v
   RAM
  +-----+
  |     |  <-- sends data back
  +-----+
```
---
16.Strictly Typed vs Loosely Typed Languages:

   Strictly typed languages enforce type checking at compile time or

   runtime, meaning you must declare variables with a specific type and

   cannot assign incompatible types to them. Loosely typed languages
  
  allow variables to change type dynamically and perform implicit type conversions.

Example:

* Java (Strictly Typed):

```java
int num = 10;   // Must be int
num = "Hello";  //  Compile-time error, cannot assign String to int
```

* Python (Loosely Typed):

```python
num = 10        // Initially an integer
num = "Hello"   // Allowed, now it's a string
```
---
17.Variable Declarations (Pseudocode)

Integer num = 10

Float pi = 3.14

Char grade = 'A'

String name = "Lavesh"

Boolean isActive = true

---

18.Definitions

* Kernel: Core part of an operating system managing resources and communication.
* Process: A running program instance with its own memory and resources.
* Thread: Smallest unit of execution within a process.
* Core: A physical CPU unit that executes instructions.

---

19.Thread States

* New

* Runnable

* Waiting/Blocked

* Terminated

---

20.Concurrency vs Parallelism

* Concurrency: Multiple tasks progress in overlapping time (like cooking dishes one after another by multitasking).
* Parallelism: Multiple tasks run at the same time (like a team cooking dishes simultaneously).

---

21.Why 1 Character = 1 Byte

ASCII requires 7 bits to store characters, but 1 byte (8 bits) was used to align with computer architecture and allow an extra bit for control/extension.

---

 22.ASCII Example

ASCII: A standard encoding system for characters.
Example: 'A' = 65 in decimal = 01000001 in binary.

---

23.Why 1 Byte = 8 Bits

Early computers adopted 8 bits for efficiency since CPUs processed powers of 2, giving enough combinations (256) for extended characters and control codes.

---

24.Functions Usefulness

Functions improve reusability, readability, and modularity.
Example: Addition logic in a function avoids rewriting code multiple times.

---

25.Pseudocode (Sum Function)

```
Function sum(a, b):
    return a + b

Start
    result = sum(5, 7)
    Print result
End
```

---

26.Actual vs Formal Parameters

* Actual: Real values passed in function call (e.g., greet("Lavesh")).
* Formal: Variables in function definition (e.g., function greet(name)).

---

27.Memory Speed Ranking

Register > Cache > RAM > Storage.

---

28.Stack vs Heap

* Stack memory is fixed-size and automatically managed (e.g., int x = 5).
* Heap is dynamic and manually allocated (e.g., pointer = malloc(100 bytes)).

---

 29.Pointer Example

A pointer stores the address of a variable.
Example: int x = 10; int *p = &x.

---

 30.Grading System (Pseudocode)

```
Start
    Input marks
    If marks >= 90 then
        Print "Grade A"
    Else if marks >= 75 then
        Print "Grade B"
    Else
        Print "Grade C"
End
```

---

31.Switch Case Example

Use switch for fixed menu choices instead of long if-else.
Example: Menu selection (1=Add, 2=Subtract, 3=Exit).

---

32.Logical Operators (Eligibility)

```
If age >= 18 && age <= 60 then
    Print "Eligible"
Else if age < 18 || age > 60 then
    Print "Not Eligible"
```

---

33.Compare Two Numbers

```
If a > b then
    Print "a is greater"
Else if a < b then
    Print "b is greater"
Else
    Print "Equal"
```

---

34.3x3 Grid

```
For i = 1 to 3
    For j = 1 to 3
        Print "[ ]"
    EndFor
    Print new line
EndFor
```

---

35.Sum 1 to 10

```
Sum = 0
Num = 1
While Num <= 10
    Sum = Sum + Num
    Num = Num + 1
EndWhile
Print Sum
```

---

36.Skip Even Numbers

```
For i = 1 to 10
    If i % 2 == 0 then
        Continue
    EndIf
    Print i
EndFor
```

---

37.Array vs Variable

* Simple Variable: Stores a single value (int x = 5).
* Array: Stores multiple values of same type (int arr[5] = {1,2,3,4,5}).

---

38.Amortized Analysis

Resizing arrays occasionally is costly, but since it doesn’t happen every operation, average (amortized) cost per operation stays low.

---

39.Big O O(n)

O(n) means runtime grows linearly with input size.
Example: Looping through a list of n items.

---

40.Big O Examples

* O(1): Accessing an array element.
* O(n): Iterating over a list.
* O(n²): Nested loops (e.g., bubble sort).
* O(√n): Checking divisors up to √n for primality.
