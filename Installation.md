<a name="readme-top"></a>
<!-- GETTING STARTED -->
# Installation

Install via pip:

```bash
pip install filtertext
```

<p align="right">(<a href="#wiki-content">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
# Usage

## Command line script

### Installation Directory

pip will install a command line script that you can use.
To find the installation directory of that script, you can run this code:

```bash
python -m site --user-base
```
Inside of that folder, you will find a folder structure similar to `Python312\Scripts` or `Python312\bin`.
In this folder, there is a script file `filter_text.py`.

You can add this folder (`../Scripts` or `../bin`) to your **environment variables**,
so you can run the script without navigating to the folder again.

<p align="right">(<a href="#wiki-content">back to top</a>)</p>

### Run the command line script

You can run the script **filter_text.py** with some command line arguments:

```bash
filter_text.py [-h] [-w] [-d] [-l LIST_FILE] [-D OUTPUT_PATH] [-o OUTPUT_FILE] FILE [FILE ...]

Filter
  -w    Remove lines that only contain whitespace
  -d    Remove duplicate lines

Input
  FILE: files to filter
  -f    LIST_FILE: Input file with list of files to filter, one file per line

Output
  -D    OUTPUT_PATH: Output directory (if it exists, it will be deleted first)
  -o    OUTPUT_FILE: Output file path (if it exists, it will be deleted first)
```
<br>

<p align="right">(<a href="#wiki-content">back to top</a>)</p>

## Python Library

```python
from filtertext import *

file_path = "example.txt"
remove_whitespace = RemoveWhitespaceLinesTextFilter.from_file(file_path)
remove_whitespace.filter()

print(remove_filter.text)
```

_For more examples, please refer to the [Documentation][doc-url]_

<p align="right">(<a href="#wiki-content">back to top</a>)</p>
