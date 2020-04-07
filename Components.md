The Python extension for VS Code provides functionality to users through the VS Code UI.  This involves heavy use of [the VS Code API](https://github.com/microsoft/vscode-python/wiki/VSCode-Extension-API).  That API can be divided into [various components](https://code.visualstudio.com/api/language-extensions/programmatic-language-features).  Those components are:

* [language services](https://github.com/Microsoft/vscode-python/wiki/Component:-Language-Services) / Language Server
  * [declarative](https://code.visualstudio.com/api/language-extensions/overview#declarative-language-features):
    * syntax highlighting
    * snippet completion
    * bracket matching
    * bracket autoclosing
    * bracket autosurrounding
    * comment toggling
    * auto indentation
    * folding (by markers)
  * [programatic](https://code.visualstudio.com/api/language-extensions/overview#programmatic-language-features) ([see also ...](https://code.visualstudio.com/api/language-extensions/programmatic-language-features)):
    * hover
    * auto completion
    * jump to definition
    * error checking
    * formatting
    * refactoring
    * folding
    * ...
* [debugging](https://github.com/Microsoft/vscode-python/wiki/Component:-Debugging)
* terminal
* [testing](https://github.com/Microsoft/vscode-python/wiki/Component:-Test-Management)
* [ipywidget support](https://github.com/Microsoft/vscode-python/wiki/Component:-IPyWidgets)


* ...

The functionality of the Python extension can partitioned along those lines.  The extension also has a number of extra components, in part relative to internal functionality.  They are:

* [interpreter environments](https://github.com/Microsoft/vscode-python/wiki/Component:-Interpreter-Environments)
* formatters
* linters
* ...

----

Note: we may, at some point, split out different components of the extension into independent npm packages or even sub-extensions.  They may or may not have their own repositories and issue trackers.

Candidates:

* managing interpreter environments ("python-interpreter"?)
* each of the interpreter environments (conda, virtualenv, venv, pipenv, pyenv, system-installed)
* testing, including the test adapter script
* each of the testing frameworks (unittest, pytest, nose2)
* formatting
* each of the formatters (black, yapf, autopep8)
* linting
* each of the linters (pylint, etc.)
* language server
* terminal support (e.g. run-in-terminal)

Fundamental language config, etc. would stay in the main extension.