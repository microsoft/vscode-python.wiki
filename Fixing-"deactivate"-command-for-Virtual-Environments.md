"deactivate" not working by default is a limitation of our [new approach to activate terminals](https://github.com/microsoft/vscode-python/wiki/Activate-Environments-in-Terminal-Using-Environment-Variables), because we do not run `<venv>/<bin>/activate` script which traditionally sets up the deactivate command. To fix this do the following for your shell:



Activate script contains the following block which registers [the `deactivate` shell hook](https://github.com/python/cpython/blob/3f5c5649cfefe5b03cebe53b3ae766e2739eee23/Lib/venv/scripts/common/activate#L4-L36). If you wish to not activate or deactivate the env you can either:
- Turn off auto-activation: `"python.terminal.activateEnvironment": false`, and reload the window & reopen the shells.
- Or add [the `deactivate` shell hook](https://github.com/python/cpython/blob/3f5c5649cfefe5b03cebe53b3ae766e2739eee23/Lib/venv/scripts/common/activate#L4-L36) to the very end of `~/.bashrc` file and restart the shell. Make sure to also initialize the variables that deactivate shell hook relies on: [#22037 (comment)](https://github.com/microsoft/vscode-python/issues/22037#issuecomment-1736387032).