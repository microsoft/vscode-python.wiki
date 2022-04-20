This is a design document for the refactoring needed in order to not require a reload when updating the `python.languageServer` setting (issue: [#18509](https://github.com/microsoft/vscode-python/issues/18509), PR: [#18884](https://github.com/microsoft/vscode-python/pull/18884)).

# Table of contents

- [Previous design](#previous-design)
  - [Jupyter support](#jupyter-support)
  - [Existing classes and interfaces](#existing-classes-and-interfaces)
    - [Pylance classes](#pylance-classes)
    - [Jedi classes](#jedi-classes)
    - [Other classes](#other-classes)
- [Proposed design](#proposed-design)
  - [General architecture](#general-architecture)
  - [Considerations](#considerations)

# Previous design

Language server-specific code was registered on extension activation depending on the value of the `python.languageServer` setting: For example, if `python.languageServer` was set to `Jedi`, only the Jedi-specific classes would be available in the extension. This meant that whenever `python.languageServer` was updated, we needed to reload the extension (and VS Code) in order to register the classes needed by the new language server.

Language server checks (if the setting is set to the default value, if the interpreter is Python 2.7, if the workspace is untrusted) were also done during activation on language server start.

## Jupyter support

Notebook support in the Language Server Protocol is still in a [proposed](https://github.com/microsoft/vscode-languageserver-node/blob/78ee13a4bafdd831411dd3fb66c8083d3c8ca9b1/protocol/src/common/proposed.notebooks.md) state, meaning that it isn't included in LSP v3.16, only in the pre-release 3.17 version. 

Until notebook support lands in the stable API, we have a custom-made middleware in the Python extension that will intercept LSP calls and send them to the [Jupyter LSP package](https://github.com/microsoft/vscode-jupyter-lsp-middleware). Since this middleware isn't tied to how we launch language servers, it shouldn't be impacted by this work. 

As part of the Python extension API for the Jupyter extension, we provide a way to get a reference to the language server, via the `ILanguageServerCache` interface, which will be refactored as part of this work.

## Existing classes and interfaces

### Pylance classes

   - _NodeLanguageServerAnalysisOptions_: Class that implements `ILanguageServerAnalysisOptions`, provides an analysis options object that will be used by `NodeLanguageServerProxy` to start the language server
   - _NodeLanguageServerActivator_: Higher-level class that makes sure Pylance is installed and displays an error message otherwise, and inherits from `LanguageServerActivatorBase`, which provides common behaviour to call the server manager to create and start the language server;
   - _NodeLanguageServerManager_: Will dispose of everything, connect/disconnect to/from the middleware, register the command to restart the language server, and will call `NodeLanguageServerProxy.start()` to start it
   - _NodeLanguageClientFactory_: Creates a language client, used in `NodeLanguageServerProxy.start()`
   - _NodeLanguageServerProxy_: Communicates directly with the language server
   - _NodeLanguageServerFolderService_: MPLS (language server that predates Pylance) remnants, currently only provides a helper function to retrieve the Pylance extension directory, which was necessary back when the MPLS had to be downloaded by the Python extension, instead of being a standalone extension
   - _LanguageServerChangeHandler_: Registers a handler for when extensions change, and displays a prompt to reload VS Code if Pylance just finished installing.

### Jedi classes

JediLanguageServerAnalysisOptions, JediLanguageClientFactory, JediLanguageServerManager and JediLanguageServerProxy have the same functionality as their Pylance counterparts. 

Since the Jedi language server is shipped with the Python extension, we don't need to listen for extension changes, or check if any extension is installed, so JediLanguageServerActivator doesn't have add any extra behaviour outside of its parent class `LanguageServerActivatorBase`.

### Other classes

Activation classes, and classes that are not directly Jedi or Pylance-related.

- _LanguageServerExtensionActivationService_: Called on extension activation since it implements `IExtensionActivationService`. Instantiates the LanguageServerChangeHandler, adds watchers to `workspaceService.onDidChangeConfiguration`, `workspaceService.onDidChangeWorkspaceFolders`, and `interpreterService.onDidChangeInterpreter` and is the outermost class that will start the language server creation and startup process. It also implements the `ILanguageServerCache` interface, which provides a `get` method to be injected in `JupyterExtensionIntegration`;
- _RefCountedLanguageServer_: Implements `ILanguageServerActivator` like the LS-specific activators, but is only a wrapper around implemented activators (Jedi, Pylance and None). It is used in `LanguageServerExtensionActivationService` to keep track of language servers, so that we don't dispose of the servers too soon. Why would we dispose of them too soon? I don't know, probably because of some old manual tracking of the language server and/or something MPLS-related, since this part of the code has literally not been touched in 2 years;
- _ILanguageServerActivator_: Interface implemented by all the `*Activator` classes, defines 3 methods: `start` (start the language server), `activate` (connect the language server manager to the middleware) and `deactivate` (disconnect);
- _LanguageServerActivatorBase_: Abstract class that implements the `ILanguageServerActivator`, and that the Jedi and Pylance `*Activator` classes inherit from since it provides common behaviour;
- _LanguageClientMiddlewareBase_: Implements the `Middleware` interface from `vscode-languageclient`, does middleware stuff (inserting telemetry calls), and is used when running Pylance in the browser;
- _LanguageClientMiddleware_: Extends `LanguageClientMiddlewareBase`, and is used in the language server proxy classes;

# Proposed design

The general idea of this refactoring is to not rely on dependency injection to register language server classes anymore, and instead enable the extension to start and stop language servers on the fly.

We can also simplify the reference counting part of the code, since it seems like remnants of old MPLS days, along with removing the `NodeLanguageServerFolderService` class, which functionality can be achieved using VS Code APIs.

While we're at it, deprecated MPLS telemetry events and settings should also be removed.

## General architecture

This is the current dependency chain to start the language server:

`LanguageServerExtensionActivationService` -> `[Node|Jedi]LanguageServerActivator` -> `[Node|Jedi]LanguageServerManager` -> `[Node|Jedi]LanguageServerProxy` -> `[Node|Jedi]LanguageClientFactory`

All these classes are registered on extension load, and the server returned by the language server activator is wrapped in a `RefCountedLanguageServer` instance.

The general architecture following this refactoring would be:

`LanguageServerExtensionActivationService` -> `LanguageServerWatcher` -> `[Node|Jedi]LanguageServerExtensionManager`

This would introduce 2 new interfaces:
-   ILanguageServerWatcher
-   ILanguageServerExtensionManager (still needs a better name)

The `ILanguageServerWatcher` interface would be implemented by a `LanguageServerWatcher` singleton, which would have the following responsibilities:

-   Holds a reference to an `ILanguageServerManager` implementation
-   Implements the ILanguageServerCache interface for Jupyter support
-   On extension activation:
    -   Checks LS settings, and instantiates the correct `ILanguageServerExtensionManager`
    -   Asks the LS extension manager if the language server can be started (basically, if the relevant LS extension is installed), and if yes, start the language server via the LS extension manager
-   Watches for `python.languageServer` and interpreter changes:
    -   If the setting or the interpreter changed, asks the LS extension manager to stop the current language server and dispose of it
    -   Instantiates a new LS extension manager, asks if the LS can be started, and starts it


The `ILanguageServerExtensionManager` interface would be implemented by all possible language server options (that would be Jedi, Node/Pylance and None), and would have the following responsibilities:

-   Exposes public methods that will be called by the `ILanguageServerWatcher` implementation:
    -   startLanguageServer(): Promise<void> 
    -   stopLanguageServer(): void
    -   canStartLanguageServer(): boolean
    -   languageServerNotAvailable(): Promise<void>, called by the watcher if `canStartLanguageServer` returns false
    -   dispose(): void
-   Instantiates all language server dependencies: Analysis options, proxy, server manager and client factory.

All in all, this would mean the following for existing classes:

-   LanguageServerActivationService gets trimmed down a lot, RefCountedLanguageServer disappears
-   Language server activator classes get refactored in LanguageServerWatcher
-   NodeLanguageServerManager, NodeLanguageServerProxy and NodeLanguageClientFactory would not be registered with the dependency injection system anymore, and would instead be instantiated inside the PylanceLanguageServerManager
-   NodeLanguageServerFolderService gets removed

## Considerations

- Multiroot workspaces: Pylance has multi-root workspace awareness, while Jedi doesn't. As such, similar to the current behaviour, one language server will be instantiated per workspace folder when using Jedi, but not Pylance or nothing. Besides, it is not currently possible to have different language server types per workspace folder;
- The original design extracted the Jedi language server in its own extension because it seemed that it would make things easier, hence the LanguageServerExtensionManager class named. However, it turned out to be possible to decouple the language server code from the dependency injection infrastructure, however the name stuck 😅 
- Make sure the language servers still work on the web (vscode.dev, github.dev), and that we didn't break the integration with the Jupyter  
 extension;
- The `[Node|Jedi]LanguageServerAnalysisOptions` classes are not mentioned above because they are a dependency of the LanguageServerProxy classes, and even though they are needed to instantiate the language server, they are not explicitly called when starting it.
