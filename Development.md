# Development

Developer installer sets `PYTHONPATH` environment variable pointing to the local git repository, so testing and debugging is easier.
Developer installer creates a shelf called **TLC_devel** with debugging/testing/development utilities.

## Development tools

Recommended editor is VS Code ([https://code.visualstudio.com/](https://code.visualstudio.com/)). Recommended extensions for VS Code are:

* EditorConfig for VS Code
* autoDocstring - Python Docstring Generator
* MayaPy

## Development documentation

To generate the software documentation from Python **DocString** ([https://peps.python.org/pep-0257/](https://peps.python.org/pep-0257/)) present in the source code, we use sphinx. The sphinx configuration is present in `docs/sphinx` directory in the repository.

> `cd docs/sphinx`<br>
> `pip -U install sphinx`<br>
> `make html`

## Code style

We propose to follow the **PEP 8 – Style Guide for Python Code** ([https://peps.python.org/pep-0008/](https://peps.python.org/pep-0008/))
