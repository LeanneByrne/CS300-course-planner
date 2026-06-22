# CS300-course-planner
Computer Science - Software Analysis and Design

# ABCU Advising Assistance Program
A command line course planner I designed and built in C++ for CS 300: Data
Structures and Algorithms: Analysis and Design. It loads course data, prints a
sorted course list, and looks up any course along with its prerequisites.

## The problem
The advisors at ABC University needed a tool to help them work with students:
load the department's course data, view all courses in alphanumeric order, and
quickly look up a single course and its prerequisites.

## What I built
A self contained C++ command line program with a menu that can:
- Load course data from a file into a data structure
- Print a full, alphanumerically sorted course list
- Look up an individual course and show its title and prerequisites
- Handle invalid input and missing files gracefully

## Choosing the data structure
Before writing code, I evaluated three options and compared their runtime and
trade offs:
- Vector: simple, but sorting and lookups are less efficient
- Hash table: fast lookups, but no natural ordering for a sorted list
- Binary search tree: efficient lookups, and an in order traversal returns the
  courses already sorted

I recommended and implemented the binary search tree, because printing an
alphanumeric list is nearly free with an in order traversal while lookups stay
efficient.

## How it works
- Course data is parsed directly from the file, with no external parser library
- Each course is inserted into a binary search tree keyed on the course number
- An in order traversal prints the sorted list
- A search walks the tree to find a single course and its prerequisites
- Course lookups are case insensitive

## Screenshots
<img width="612" height="555" alt="Screenshot 2026-06-22 001116" src="https://github.com/user-attachments/assets/652b0f3a-d2fa-4d43-9b00-8a69a82d1d6a" />

## What I learned
Working through CS 300 changed how I start a project. Doing the analysis and
pseudocode in Project One before writing any code meant that by the time I built
the program, the structure was already clear and I was mostly translating a
design I trusted. I also saw firsthand how much the choice of data structure
shapes everything downstream: choosing the binary search tree turned sorting into
a nearly free in order traversal and kept the rest of the code simple. The
biggest hands on challenge was making the program fully self contained without a
CSV parser library, which pushed me to write and test my own parsing carefully.
Throughout, I focused on clear naming, in line comments, and breaking the program
into small, single purpose functions so the code stays readable and easy to
extend.

## Skills demonstrated
C++, data structures (binary search tree), algorithms, Big O analysis, file
parsing, command line application design, and documented, maintainable code.
