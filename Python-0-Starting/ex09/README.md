
# ft_package

A simple Python package to count the occurrences of an item in a list.

## Installation

```bash
pip install ./dist/ft_package-0.0.1.tar.gz
```

## Usage

```python
from ft_package import count_in_list

items = ["toto", "tata", "toto"]

print(count_in_list(items, "toto"))
# Output: 2

print(count_in_list(items, "tutu"))
# Output: 0
```

## Function

`count_in_list(lst, item)`

Counts how many times `item` appears in `lst`.

## Author

seungyel
