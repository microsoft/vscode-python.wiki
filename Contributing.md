# Releasing

Overall steps for releasing are covered in the
[release plan](https://github.com/Microsoft/vscode-python/labels/release%20plan)
([template](https://github.com/Microsoft/vscode-python/blob/main/.github/release_plan.md)).

## Versioning

Starting in 2018, the extension switched to
[calendar versioning](http://calver.org/) since the extension
auto-updates and thus there is no need to track its version
number for backwards-compatibility. In 2020, the extension switched to
having the the major version be the year of release, the minor version the
release count for that year, and the build number is a number that increments
for every build.
For example the first release made in 2020 is `2020.1.<build number>`.

## Building

To create a release _build_, follow the steps outlined in the [release plan](https://github.com/Microsoft/vscode-python/labels/release%20plan) (which has a [template](https://github.com/Microsoft/vscode-python/blob/main/.github/release_plan.md)).

### Local Build

Look at the appropriate GitHub Actions workflow for the steps to do a build manually.

⚠️ If you made changes to `package.json`, run `npm install` (instead of `npm ci`) to update `package-lock.json` and install dependencies all at once.

## Development Build

If you would like to use the latest version of the extension as committed to `main` that has passed our test suite, then you may set the `"python.insidersChannel"` setting to `"daily"` or `"weekly"` based on how often you would like the extension to check for updates.

You may also download and install the extension manually from the latest successful run of the ["Insiders Build" workflow](https://github.com/microsoft/vscode-python/actions?query=workflow%3A%22Insiders+Build%22).



***


# To be updated

# Contributing to the Python extension for Visual Studio Code

---

-   [![codecov](https://codecov.io/gh/microsoft/vscode-python/branch/main/graph/badge.svg)](https://codecov.io/gh/microsoft/vscode-python)
-   [Development build](https://pvsc.blob.core.windows.net/extension-builds/ms-python-insiders.vsix)

---

The following projects have their own repositories:

-   [Pylance](https://github.com/microsoft/pylance-release)
-   [debugpy](https://github.com/microsoft/debugpy)
-   [Jupyter](https://github.com/microsoft/vscode-jupyter)
-   [Microsoft Python Language Server](https://github.com/Microsoft/python-language-server)

***

## Coding guidelines for TypeScript

-   The following standards are inspired from [Coding guidelines for TypeScript](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines) (which you should follow when something is not specified in this document, although any pre-existing practices in a file being edited trump either style guide).

### Names

-   Use `PascalCase` for type names.
-   Use `I` as a prefix for interface names only when an interface is implemented by a class.
-   Use `PascalCase` for enum values.
-   Use `camelCase` for function names.
-   Use `camelCase` for property names and local variables.
-   Do not use `_` as a prefix for private properties (unless used as backing properties).
-   Use whole words in names when possible.

### Types

-   Do not export types/functions unless you need to share it across multiple components.
-   Do not introduce new types/values to the global namespace.
-   Shared types should be defined in `types.ts`.
    Within a file, type definitions should come first.

### null and undefined

Use undefined. Do not use null.

### Comments

-   Comments must end with a period.
-   Use JSDoc style comments for functions, interfaces, enums, and classes.

### Strings

Use single quotes for strings.

### Imports

-   Use ES6 module imports.
-   Do not use bare `import *`; all imports should either explicitly pull in an object or import an entire module, otherwise you're implicitly polluting the global namespace and making it difficult to figure out from code examination where a name originates from.

### Style

-   Use `prettier` to format `TypeScript` and `JavaScript` code.
-   Use arrow functions over anonymous function expressions.
-   Always surround loop and conditional bodies with curly braces. Statements on the same line are allowed to omit braces.
-   Open curly braces always go on the same line as whatever necessitates them.
-   Parenthesized constructs should have no surrounding whitespace.
-   A single space follows commas, colons, and semicolons in those constructs. For example:

    -   `for (var i = 0, n = str.length; i < 10; i++) { }`
    -   `if (x < 10) { }`
    -   `function f(x: number, y: string): void { }`

-   `else` goes on the same line from the closing curly brace.
-   Use 4 spaces per indentation.
-   All files must end with an empty line.