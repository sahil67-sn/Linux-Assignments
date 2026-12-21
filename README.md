# Linux Assignment - Operating System

**Submitted By:** Sahil Mohammad
**Department:** BCA
**Semester:** 1st
**Session:** 2026 - 2029
**College:** Dezyne École College

---

## Live 

🔗 [Sahil Mohammad | Linux Assignments](https://sahil67-sn.github.io/Linux-Assignments/)

## About

This repository contains my Linux assignments for the **Operating System** subject. It covers basic Linux commands (Assignments 1 and 2) and shell scripting programs (Assignments 3 to 14). The complete write-up with screenshots is in `Sahil_Mohammad.pdf`.

## Project Structure

```
.
├── README.md
├── Sahil_Mohammad.pdf   # Full assignment report with output screenshots
├── index.html
├── assi3.sh
├── assi4.sh
├── assi5.sh
├── assi6.sh
├── assi7.sh
├── assi8.sh
├── assi9.sh
├── assi10.sh
├── assi11.sh
├── assi12.sh
├── assi13.sh
└── assi14.sh
```

## Assignments Overview

### Assignment 1 - Basic File and Directory Commands
Covers `pwd`, `mkdir`, `ls`, `cd`, `touch`, `cat`, `cp`, `mv`, `rm`, `clear`, hidden files and directories (`ls -a`).

### Assignment 2 - Text Processing and Utility Commands
Covers `cat -n`, `sort` / `sort -r`, output redirection, `alias`, `wc`, `grep`, `head`, `tail`, `cal`, `date` formatting, `gzip`, `expr`, `factor`.

### Assignments 3 to 14 - Shell Scripts

| File | Program | Concepts Used |
|------|---------|---------------|
| `assi3.sh` | Sum of digits of a three digit number | `while` loop, `%` and `/` |
| `assi4.sh` | Total and percentage of marks in 3 subjects | Arithmetic expansion |
| `assi5.sh` | Largest of two numbers | `if-else` |
| `assi6.sh` | Difference between eldest and youngest age of 3 students | `if-elif`, `&&` |
| `assi7.sh` | Simple calculator (`+`, `-`, `/`, `*`) | `case` statement |
| `assi8.sh` | Factorial of a number | `while` loop |
| `assi9.sh` | Reverse of a number | `while` loop |
| `assi10.sh` | Sort 10 numbers in ascending order | Arrays, bubble sort |
| `assi11.sh` | Count prime numbers among 10 numbers | Arrays, nested loops |
| `assi12.sh` | Concatenate two strings | `read`, string handling |
| `assi13.sh` | Convert string to upper and lower case | `${s^^}` and `${s,,}` |
| `assi14.sh` | Check whether a number is an Armstrong number | `${#num}`, `**` operator |

## How to Run

1. Open a Bash terminal (Linux, macOS, or Git Bash on Windows).
2. Go to the folder containing the scripts:
   ```bash
   cd path/to/folder
   ```
3. Give execute permission:
   ```bash
   chmod +x assi3.sh
   ```
4. Run the script:
   ```bash
   ./assi3.sh
   ```

You can also run a script without changing permissions:
```bash
bash assi3.sh
```

## Sample Outputs

| Script | Input | Output |
|--------|-------|--------|
| `assi3.sh` | 676 | Sum of Three Digit Number is 19 |
| `assi5.sh` | 67, 65 | Largest Number is - 67 |
| `assi8.sh` | 5 | Factorial of 5 is 120 |
| `assi9.sh` | 12345 | Reverse of 12345 is 54321 |
| `assi13.sh` | Example | UpperCase = EXAMPLE, LowerCase = example |
| `assi14.sh` | 153 | 153 Is Armstrong Number |

## Notes

- In `assi7.sh`, when using multiplication, type the operator as `\*` so the shell does not expand it.
- `assi7.sh` does not handle division by zero.
- `assi4.sh` uses integer arithmetic, so the percentage is rounded down.
- Scripts are written for **Bash** (array and `${s^^}` features need Bash 4+).

## Author

**Sahil Mohammad**, BCA 1st Semester, Dezyne École College
