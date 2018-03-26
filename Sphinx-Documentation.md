# GENERATE API DOCUMENTATION WITH SPHINX

## USAGE

First step create the `docs` folder in the `root` directory of the project.  
Then initialize the sphinx project:

```bash
sphinx-quickstart
```

Answer some questions like `Author` or `Project` name.  
On Windows, answer `yes` (y) at the last question.

It will generate a `make.bat` file:

```bash
> Create Windows command file? (y/n) [y]:
```

To use `autodoc` to generate documentation with the `docstrings` of the project, edit the `config.py` file and uncomment the first lines relative to path:

```python
# If extensions (or modules to document with autodoc) are in another directory,
# add these directories to sys.path here. If the directory is relative to the
# documentation root, use os.path.abspath to make it absolute, like shown here.
#
import os
import sys
sys.path.insert(0, os.path.abspath('../..'))
```

Second step, generate the `source` of the documentation with `sphinx-apidoc` binary.

```bash
sphinx-apidoc -f -o source\ ..\pynairus
```

Finally build the documentation.  
Example on Windows:

```bash
make.bat html
```

## SOURCES

* [Official documentation](http://www.sphinx-doc.org/en/stable/invocation.html#invocation-apidoc)
* [A tutorial of using sphinx](https://gisellezeno.com/tutorials/sphinx-for-python-documentation.html)
* [An example of pypi project](https://pythonhosted.org/an_example_pypi_project/sphinx.html)