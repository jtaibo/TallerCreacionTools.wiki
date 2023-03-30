# Development

Developer installer sets `PYTHONPATH` environment variable pointing to the local git repository, so testing and debugging is easier. If there is a `PYTHONPATH` environment variable already set in the system variables it takes precedence over the maya variables.
Developer installer creates a shelf called **TLC_devel** with debugging/testing/development utilities.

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
