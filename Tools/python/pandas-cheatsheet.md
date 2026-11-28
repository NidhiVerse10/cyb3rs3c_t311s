# Pandas Cheatsheet for CTFs

Pandas is a Python library used to read, inspect and analyse data.

## 1. Import Pandas

```python
import pandas as pd
```

## 2. Read a CSV file

```python
df = pd.read_csv("file.csv")
```

## 3. View the first few rows

```python
print(df.head())
```

## 4. Check column names

```python
print(df.columns)
```

## 5. Check the number of rows and columns

```python
print(df.shape)
```

## 6. Count different values in a column

```python
print(df["type"].value_counts())
```

Useful when a CSV contains categories such as users, file types or object types.

## 7. Filter rows using a condition

```python
result = df[df["type"] == "pulsar"]
```

## 8. Filter values within a range

```python
result = df[df["ra_deg"].between(82, 86)]
```

## 9. Combine multiple conditions

```python
result = df[
    df["ra_deg"].between(82, 86) &
    df["dec_deg"].between(-7, -3)
]
```

Use `&` for AND and `|` for OR. Put each condition inside parentheses when combining them.

## 10. Sort values

```python
result = df.sort_values("magnitude")
```

By default, this sorts in ascending order.

## 11. Find duplicate rows

```python
print(df[df.duplicated(keep=False)])
```

## 12. Display a particular column

```python
print(df["type"])
```

## What I should remember

- `read_csv()` loads a CSV file.
- `head()` gives a quick preview.
- `columns` shows column names.
- `shape` shows the size of the dataset.
- `value_counts()` counts categories.
- `between()` filters a range.
- `sort_values()` sorts data.
- `duplicated()` helps find repeated rows.

**My learning goal:** Understand what each command does instead of copying it without knowing why.
