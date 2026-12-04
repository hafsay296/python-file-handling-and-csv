# Python File Handling and CSV



## Assignment Overview
This assignment covers Python file handling, reading and writing files, using context managers, and working with CSV files.

## Questions and Answers

### Question 1: What happens when a file is opened using `"w"` mode?

**Answer:** The file is erased first, leaving only 1 line.

**Explanation:** Write mode (`"w"`) clears the existing file contents before writing new data.

### Question 2: Why use `with open(...)` instead of plain `open(...)`?

**Answer:** It closes the file automatically, even if an error happens.

**Explanation:** The `with` statement automatically closes the file when the block finishes, helping manage resources safely.

### Question 3: Why does printing each line create a blank line between every line?

**Answer:** Each line already ends with `\n`, and `print()` adds another.

**Explanation:** The extra newline from `print()` creates a blank line between the lines.

### Question 4: What does `row["score"] + 10` do when the CSV row contains `{'name': 'Amina', 'score': '82'}`?

**Answer:** Raises a `TypeError`.

**Explanation:** CSV values read using `DictReader` are strings. Python cannot directly add a string and an integer.

To get the correct numerical result, use:

```python
int(row["score"]) + 10
```

The result is `92`.

## Key Concepts Learned
- Opening files in read and write modes.
- Understanding file overwrite behavior.
- Using `with open()` to close files automatically.
- Understanding newline characters (`\n`).
- Reading CSV files with `DictReader`.
- Converting strings into integers using `int()`.

## Conclusion
This assignment helped me understand Python file handling and CSV operations. I also learned how to read, write, and manage files safely and how to convert CSV string values into numbers.

---
**Author:** Hafsa Wadhir Issa
