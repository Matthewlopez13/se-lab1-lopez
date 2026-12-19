# AI Usage Log

## Entry 1 - Week 1 Lab
- Tool: GitHub Copilot Chat
- What I asked: Write a Python function average(grades) that returns the average of a list of numbers.
- What it gave me: A function using `sum(grades) / len(grades)` without checking if `grades` is empty.
- What was wrong or missing: Passing an empty list `[]` caused a `ZeroDivisionError` instead of returning `0` as required by the lab.
- How I checked it: I wrote `test_grades.py` with `test_normal_list`, `test_single_grade`, and `test_empty_list`, then ran `python -m pytest`.
- What I changed: Added an `if not grades: return 0` check at the start of `average(grades)` and added `test_decimal_grades` to verify floating-point inputs.
