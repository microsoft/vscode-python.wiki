# Activation

All code related to activation of the extension can be found in [extension.ts](https://github.com/Microsoft/vscode-python/blob/master/src/client/extension.ts) file.

## Startup code

* Code that needs to be executed when extension starts.
* E.g. registering command handlers, or the like.


### `initializeServices`  (old way)
* Modifying the `initializeServices` in the [extension.ts](https://github.com/Microsoft/vscode-python/blob/master/src/client/extension.ts) file to register startup code is the old way of doing it.

### [IExtensionActivationService](https://github.com/Microsoft/vscode-python/blob/master/src/client/activation/types.ts)  (new way)
* All classes implementing `IExtensionActivationService` will have their `activate` methods invoked when the extension loads
* This is done in the [ExtensionActivationManager](https://github.com/Microsoft/vscode-python/blob/master/src/client/activation/activationManager.ts) class
* This provides a very simple way of registering startup code, without having to modify [extension.ts](https://github.com/Microsoft/vscode-python/blob/master/src/client/extension.ts) file.

