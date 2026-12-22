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

This repository contains my Linux assignments for the **Operating System** subject. It covers basic Linux commands (Assignments 1 and 2) and shell scripting programs (Assignments 3 to 14). The complete write-up with screenshots is in `Linux_Assignments.pdf`. The web page (`index.html`) shows the code and output of the 12 shell scripts, where they are numbered Assignment-1 to Assignment-12 (`assi3` to `assi14` here).

## Project Structure

```
.
├── README.md
├── Linux-Assignments.pdf   # Full assignment report with screenshots
├── index.html              # Web page with script code and output
├── assi3.txt              # Sample outputs
├── assi4.txt
├── assi5.txt
├── assi6.txt
├── assi7.txt
├── assi8.txt
├── assi9.txt
├── assi10.txt
├── assi11.txt
├── assi12.txt
├── assi13.txt
└── assi14.txt
```

## Assignments Overview

### Assignment 1 - Basic File and Directory Commands
Covers `pwd`, `mkdir`, `ls`, `cd`, `touch`, `cat`, `cp`, `mv`, `rm`, `clear`, hidden files and directories (`ls -a`).

### Assignment 2 - Text Processing and Utility Commands
Covers `cat -n`, `sort` / `sort -r`, output redirection, `alias`, `wc`, `grep`, `head`, `tail`, `cal`, `date` formatting, `gzip`, `expr`, `factor`.

### Assignments 3 to 14 - Shell Scripts

| Script | Program | Concepts Used |
|------|---------|---------------|
| `assi3` | Sum of digits of a three digit number | `while` loop, `%` and `/` |
| `assi4` | Total and percentage of marks in 3 subjects | Arithmetic expansion |
| `assi5` | Largest of two numbers | `if-else` |
| `assi6` | Difference between eldest and youngest age of 3 students | `if-elif`, `&&` |
| `assi7` | Simple calculator (`+`, `-`, `/`, `*`) | `case` statement |
| `assi8` | Factorial of a number | `while` loop |
| `assi9` | Reverse of a number | `while` loop |
| `assi10` | Sort 10 numbers in ascending order | Arrays, bubble sort |
| `assi11` | Count prime numbers among 10 numbers | Arrays, nested loops |
| `assi12` | Concatenate two strings | `read`, string handling |
| `assi13` | Convert string to upper and lower case | `${s^^}` and `${s,,}` |
| `assi14` | Check whether a number is an Armstrong number | `${#num}`, `**` operator |

## How to Run

1. Open a Bash terminal (Linux, macOS, or Git Bash on Windows).
2. Copy a script's code from the web page or the PDF into a file such as `assi3.sh`, then go to that folder:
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

- In `assi7.sh`, type `*` for multiplication. An invalid operator still prints a `Result for` line.
- `assi7.sh` does not handle division by zero.
- `assi4.sh` uses integer arithmetic, so the percentage is rounded down.
- `assi6.sh` gives a wrong result when two students share the eldest or youngest age.
- Scripts are written for **Bash**. `assi13.sh` needs Bash 4+ (the default Bash on macOS is older).

## Author

**Sahil Mohammad**, BCA 1st Semester, Dezyne École College
