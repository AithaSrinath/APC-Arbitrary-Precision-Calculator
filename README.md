# Arbitrary-Precision-Calculator(APC)
## 📌 Project Overview

Arbitrary Precision Calculator (APC) is a C programming project designed to perform arithmetic operations on large numbers that exceed the limits of standard C data types.

The project uses Doubly Linked Lists to store and process individual digits, allowing calculations on large numbers without data overflow.

## 🚀 Features

- **Addition:** Performs addition of two large numbers.
- **Subtraction:** Performs subtraction of two large numbers.
- **Multiplication:** Performs multiplication of large numbers.
- **Division:** Performs division of large numbers.
- **Large Number Support:** Handles numbers beyond standard integer data type limits.
- **Command-Line Arguments:** Accepts operands and operators through command-line inputs.

## 🛠️ Technologies Used

- C Programming
- Data Structures
- Doubly Linked Lists
- Pointers
- Dynamic Memory Allocation
- File Handling
- Command-Line Arguments

## 📂 Project Structure

```text
APC-Project/
│
├── main.c
├── apc.h
├── create_list.c
├── addition.c
├── subtraction.c
├── multiplication.c
├── division.c
├── validation.c
```

## ⚙️ Compilation

Compile the project using GCC:

```bash
gcc *.c
```

## ▶️ Execution

Run the program by providing two numbers and an operator as command-line arguments.

**Addition:**
```bash
./a.out 123456789 + 987654321
```

**Subtraction:**
```bash
./a.out 987654321 - 123456789
```

**Multiplication:**
```bash
./a.out 12345 x 67890
```

**Division:**
```bash
./a.out 100 / 5
```

## 📋 Sample Output

```text
$ ./a.out 123456789 + 987654321

Addition Result: 1111111110
```

## 📚 Concepts Learned

- Implementation of Doubly Linked Lists.
- Performing arithmetic operations on large numbers.
- Carry and borrow handling.
- Dynamic memory allocation.
- Pointer manipulation.
- Command-line argument handling.
- Modular programming in C.

## 👨‍💻 Author

**Aitha Srinath**
