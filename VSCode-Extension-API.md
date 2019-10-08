The VS Code extension API is divided into two distinct parts (conceptually):

* registration of handlers by which VS Code requests actions or data from an extension
* functions (and types, constants, etc.) by which an extension requests actions or data from VS Code

In addition to that concrete API, VS Code defines several other ways that extensions may interact with it or provide it resources:

* the `package.json` file (a superset of the npm package.json) defines static data about the extension.  This includes commands, settings, language configuration, and debugger definitions.  (Note that a number of items from that static data can be extended or overridden via the API.)
* debug adapters (via "DAP") interact with VS Code (which acts as the debug client) to support debugging operations.  They help make debuggers more independent from VS Code and its extensions.
* Language Servers (via "LSP") consolidate much of the language-specific functionality provided by registered handlers in the VS Code API, effectively replacing those handlers.  As with debug adapters, this allows such language services to be more independent from VS Code and its extensions.

The Python extension for VS Code takes adavantage of all of the above.