# Development

Developer installer sets `PYTHONPATH` environment variable pointing to the local git repository, so testing and debugging is easier. If there is a `PYTHONPATH` environment variable already set in the system variables it takes precedence over the maya variables.
Developer installer creates a shelf called **TLC_devel** with debugging/testing/development utilities.

## Interface development

Graphical User Interfaces (GUI) in these tools are based on Qt. Qt is integrated in Maya through PySide2/PySide6 library. We use QtDesigner to develop the main layout of the graphical windows, that are later managed from python code. To ensure that we use a compatible version of QtDesigner, we should install in the development system the same version of python that Maya is using. This is python 3.9 in Maya 2023, or 3.11.4 in Maya 2025. It can be checked inside Maya executing this code:

> `import sys`<br>
> `print(sys.version)`

After installing the appropriate python version, install PySide2 library for Maya 2023/2024 or PySide6 for Maya 2025

> `pip install pyside2`

> `pip install pyside6`

Once PySide2/PySide6 is installed, the QtDesigner executable can be found in a folder similar to these (in Windows):

> C:\Users\<USERNAME>\AppData\Local\Programs\Python\Python39\Lib\site-packages\PySide2\designer.exe
> C:\Users\<USERNAME>\AppData\Local\Programs\Python\Python39\Lib\site-packages\PySide6\designer.exe

It is recommended to create a link to this executable, so we can easily open the Qt Designer. From this program, we will create the .ui files for the Qt interfaces. These .ui files are used from our python code (see an example in `main/maya/python/tlc/modeling/meshcheck_ui.py`).

## Development tools

Recommended editor is VS Code ([https://code.visualstudio.com/](https://code.visualstudio.com/)). Recommended extensions for VS Code are:

* EditorConfig for VS Code
* autoDocstring - Python Docstring Generator
* MayaPy

## Development documentation

To generate the software documentation from Python **DocString** ([https://peps.python.org/pep-0257/](https://peps.python.org/pep-0257/)) present in the source code, we use sphinx. The sphinx configuration is present in `docs/sphinx` directory in the repository.

> `cd docs/sphinx`<br>
> `pip install -U sphinx`<br>
> `make html`

## Code style

Suggested style conventions:

* Class names: **CamelCase** starting with uppercase
* Method, attribute, function names: **camelCase** starting with lowercase
* Local variables: **snake_case**, lowercase separated by underscore (_)

About text formatting, we follow the rules defined in the `.editorconfig` file present in our repository.

For other considerations, not stated above, we propose to follow the **PEP 8 – Style Guide for Python Code** ([https://peps.python.org/pep-0008/](https://peps.python.org/pep-0008/)).
