# Dictionary in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that **merges two dictionaries** into a single dictionary using built-in dictionary methods/operators.

## 🧠 Algorithm
1. **Initialize dictionaries**: Create two dictionaries (`dict1` and `dict2`) with key-value pairs.
2. **Merge the dictionaries**: Combine both dictionaries into a new dictionary using the dictionary unpacking operator (`{**dict1, **dict2}`) or the merge operator (`dict1 | dict2`).
3. **Display the result**: Print both original dictionaries and the resulting merged dictionary.

## 🧾 Program

```python
dict1 = {'a': 1, 'b': 2}
dict2 = {'c': 3, 'd': 4}

merged_dict = dict1 | dict2

print("First Dictionary:", dict1)
print("Second Dictionary:", dict2)
print("Merged Dictionary:", merged_dict)
```

## Output

```text
First Dictionary: {'a': 1, 'b': 2}
Second Dictionary: {'c': 3, 'd': 4}
Merged Dictionary: {'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

## Result
Thus, the Python program to merge two dictionaries was written, executed, and verified successfully.
