
# Homework: Regular Expressions

**Total: 5 points**

## Instructions

Use the file named `regex_homework.md` and complete the five tasks below.


# Sample Solution: Regular Expressions

This document demonstrates how to answer a regular expression question and explain your solution.

### Example Question

Write a regular expression that matches a string containing exactly three lowercase letters.

**Solution:**

```regex
^[a-z]{3}$
```

**Explanation**

Let's break down the regular expression into its individual parts:

| Component | Meaning |
|---|---|
| `^` | Marks the beginning of the string. |
| `[a-z]` | Matches any lowercase letter from a to z. |
| `{3}` | Requires exactly three occurrences of the preceding pattern. |
| `$` | Marks the end of the string. |

Together, these components ensure that the entire string contains exactly three lowercase letters.

## Testing the Expression

- You can use [regex101](https://regex101.com/) to test your regular expressions.

The following examples demonstrate how the expression works.

| Test string | Expected result | Explanation |
|---|---|---|
| `cat` | Match | Contains exactly three lowercase letters. |
| `dog` | Match | Contains exactly three lowercase letters. |
| `ab` | No match | Contains only two letters. |
| `cats` | No match | Contains four letters. |
| `Cat` | No match | Contains an uppercase letter. |
| `a12` | No match | Contains numbers instead of three lowercase letters. |

### What Your Homework Should Include

For each regular expression question:

1. Write the regular expression.
2. Explain what the individual symbols mean.
3. Describe how the expression satisfies the question.

For questions asking you to explain a concept or provide a real-world example, write a short explanation in your own words.

**Remember:** The goal is not just to write a regular expression. You should demonstrate that you understand how it works and why it produces the expected result.


### Tasks

**1. Match digits (1 point)**

Write a regular expression that matches a string containing only digits.

**2. Match a capitalized word (1 point)**

Write a regular expression that matches a word beginning with a capital letter.

**3. Match a US ZIP code (1 point)**

Write a regular expression that matches a five-digit US ZIP code.

**4. Understand repetition (1 point)**

Explain the difference between the `*` and `+` symbols in regular expressions.

**5. Real-world applications (1 point)**

Give one example of how regular expressions are useful in a real-world application.

## Submission Requirements

- Submit your answers in ```homework.md```
- Number your answers to correspond with the tasks.
- Format regular expressions using Markdown code formatting.
- Make sure your explanations are written in your own words.

## Grading

Each task is worth 1 point, for a total of 5 points.
