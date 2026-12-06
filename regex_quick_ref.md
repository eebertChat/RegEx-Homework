# Python Regular Expressions — Quick Reference

## 1. Common Regex Symbols

### Pattern	Meaning	Example

- ```.```	Any character except newline by default	a.c matches abc
- ```\w```	Word character (letters, digits, underscore)	
- ```\w+``` matches Brand
- ```\d```	Digit	```\d+``` matches ```123```
- ```\s```	Whitespace character	```\s+``` matches spaces or tabs
- ```*```	Zero or more repetitions, for instance	```a*```
- ```+```	One or more repetitions, for instance ```\w+```
- ```?```	Zero or one repetition	```colou?r``` matches ```color``` or ```colour```
- ```.*?```	Match as few characters as possible	Capture text between tags
- ```{n}```	Exactly ```n``` repetitions	```\d{4}``` matches ```2026```
- ```{n,m}```	Between ```n``` and ```m``` repetitions	```\d{2,4}```
- ```[...]```	Match one character from a set	```[abc]``` matches a, b, or c
- ```[^...]```	Match one character not in a set ```[^0-9]``` matches a non-digit
- ```^```	Start of string	```^Brand```
- ```$```	End of string, for instance	```\.txt$```
- ```|```	Literal pipe character	```a|b``` matches a literal pipe

Note: In Python regex, alternation uses | without a backslash: cat|dog matches either cat or dog.

## 2. Groups and Backreferences

### Pattern	Meaning

- ( ... )	Capture a group
- (?: ... )	Non-capturing group
- \1	Refer to the first captured group
- \2	Refer to the second captured group

### Example: Extract text from an XML-style element.

```python
import re

text = "<Brand>Smith &amp; Jones</Brand>"

match = re.search(r"<(\w+)>(.*?)</\1>", text)

if match is not None:
    tag = match.group(1)
    value = match.group(2)

    print(tag)    # Brand
    print(value)  # Smith &amp; Jones
```

- (\w+) captures the tag name.
- (.*?) captures the content using non-greedy matching.
- \1 matches the same tag name again in the closing tag.
- group(0) returns the entire match; group(1) and group(2) return the captured groups.

## 3. Greedy vs. Non-Greedy Matching

### Pattern	Behavior
- .*	Greedy: matches as much as possible
- .*?	Non-greedy: matches as little as possible

#### Example:

```python
text = "<Brand>Acme</Brand><Brand>Fresh Foods</Brand>"

print(re.findall(r"<Brand>(.*)</Brand>", text))
# ['Acme</Brand><Brand>Fresh Foods']

print(re.findall(r"<Brand>(.*?)</Brand>", text))
# ['Acme', 'Fresh Foods']
```


Use .*? when you want to stop at the nearest matching delimiter.

## 4. Common Python re Functions

### Function Purpose

- ```re.search(pattern, text)```	Finds the first match anywhere in the string
- ```re.match(pattern, text)```	Checks for a match at the start of the string
- ```re.fullmatch(pattern, text)```	Checks whether the entire string matches
- ```re.findall(pattern, text)```	Returns all matches
- ```re.sub(pattern, replacement, text)```	Replaces matched text
- ```re.split(pattern, text)```	Splits text at matches

**Checking for a match:**
```python
match = re.search(r"walnut", text)

if match is not None:
    print(match.group())
else:
    print("No match found.")


re.search() returns a match object when successful and None when no match is found.

Extracting all matches
brands = re.findall(r"<Brand>(.*?)</Brand>", text, re.DOTALL)

for brand in brands:
    print(brand.strip())
```


## 5. Raw Strings

*Note 1:* Use an r prefix for regex patterns:

```pattern = r"\d+\.\d+"```

*Note 2:* Raw strings preserve backslashes so Python doesn't interpret them as string escape sequences first.

## 6. Replacing Text

```python
import re

text = "<Brand>Smith &amp; Jones</Brand>"

cleaned = re.sub(r"<.*?>", "", text)
cleaned = cleaned.replace("&amp;", "&")

print(cleaned)  # Smith & Jones
```

- ```re.sub()``` can remove XML-style tags.
- ```str.replace()``` replaces literal text.
- For general XML processing, prefer an XML parser rather than relying on regex alone.

## 7. Practice and Reference Resources

- [Python Regular Expression HOWTO](https://docs.python.org/3/howto/regex.html?utm_source=chatgpt.com)
- [Python re module documentation](https://docs.python.org/3/library/re.html)
- [Regex101](https://regex101.com/) — interactive regex tester (select the Python flavor)

*Tip:* Build a pattern in small steps, test it against sample text, and check the capture groups before using it on an entire dataset.

**Remark:** ChatGPT was used in the production of this document.