- use `Path()` for current directory
- use `exists()` to check the existing of the directory
- use `mkdir()` to create the directory
- use `rmdir()` to remove the directory
- use `glob()` to list the files and directory in the currently Path()
```python
from pathlib import Path

path = Path("emails")
print(path.exists()) #output true or false
#print(path.mkdir())
print(path.rmdir())
```
- `*.*` for all files
```python
from pathlib import Path

path = Path()
for file in path.glob('*.py'):
    print(file)
```