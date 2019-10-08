The Python extension for VS Code provides functionality to users through the VS Code UI.  This involves heavy use of [the VS Code API](https://github.com/microsoft/vscode-python/wiki/VSCode-Extension-API).  That API can be divided into various components (as implied by the various registered handlers in the API).  Those components are:

* [language services](https://github.com/Microsoft/vscode-python/wiki/Component:-Language-Services) / Language Server
    * formatting
    * auto-indent
    * ...
* [debugging](https://github.com/Microsoft/vscode-python/wiki/Component:-Debugging)
* terminal
* [testing](https://github.com/Microsoft/vscode-python/wiki/Component:-Test-Management)
* ...

The functionality of the Python extension can partitioned along those lines.  The extension also has a number of extra components, in part relative to internal functionality.  They are:

* [interpreter environments](https://github.com/Microsoft/vscode-python/wiki/Component:-Interpreter-Environments)
* formatters
* linters
* ...

Note: we may, at some point, split out different components of the extension into independent npm packages or even sub-extensions.