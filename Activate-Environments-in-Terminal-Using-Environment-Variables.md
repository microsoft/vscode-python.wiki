Python extension now activates selected environment in terminal without sending any activation commands ([#11039](https://github.com/microsoft/vscode-python/issues/11039)). Traditionally, terminal prompts are generally used to indicate whether a Python env is currently activated in terminal:

![image](https://github.com/microsoft/vscode-python/assets/13199757/0c96d87c-7e06-4e2e-bb32-d3834b45b1c2)

However now, in some cases, the indicator might not be present at all, or you may continue seeing an existing indicator such as `(base)`. Nonetheless, please be assured that the environment is still activated.

Pro tips:

- You can hover over the terminal tab to see which environment is currently activated in terminal:

    <img src="https://github.com/microsoft/vscode-python/assets/13199757/b8e43b02-0794-49b5-9353-050714ca2bf5" width=500 />

- Click "Show environment contributions" if you're interested in which specific environment variables were applied to activate this terminal:

    ![image](https://github.com/microsoft/vscode-python/assets/13199757/ac24828b-50f3-4635-b696-f7bfefa3a3ea)

### Limitations:

Such implicit activation will not work in the following case:

- Fish is selected as the shell or shell integration is turned off: `"terminal.integrated.shellIntegration.enabled": false`
- And your shell init script (`.bashrc`, `profile.ps1` etc.) activates another environment (say `myshellenv`) for your shell. For eg. this can happen if `"base"` conda environment is activated by default: [#20885](https://github.com/microsoft/vscode-python/issues/20885).

In this case `myshellenv` will override the selected environment and terminal is activated using `myshellenv` instead. This can be solved for conda base case by running the following command and restarting your shell:
```
conda config --set auto_activate_base False
```
In other cases feel free to let us know via `Python: Report Issue` command and we can help exploring workarounds for you.

### Known issues:

Please upvote if you run into any of these:

* [Env set in my fish config prevails over selected environment #184009](https://github.com/microsoft/vscode/issues/184009); workaround stated above in limitations section could help.
* [Error when zsh shell is opened #188875](https://github.com/microsoft/vscode/issues/188875); this can be safely ignored.