# Kehadiran: attendance checker

A C exercise from February 2022, written while I was studying at Institut Teknologi Bandung. *Kehadiran* means attendance. The program is meant to read a class list and print the students whose attendance is 80% or lower, using an array of structs.

**Status: unfinished.** It compiles, but it crashes at the student-number prompt because two `scanf` calls are missing `&`. The input loop also advances its counter twice.

## Build

```bash
gcc KEHADIRAN/main.c -o kehadiran
```
