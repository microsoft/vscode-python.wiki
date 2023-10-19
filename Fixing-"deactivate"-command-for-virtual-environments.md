"deactivate" not working by default is a limitation of our [new approach to activate terminals](https://aka.ms/vscodePythonTerminalActivation). To fix this the following script needs to be added to any of the init scripts for the shell you're using:

> Tip: Clicking the `"Edit <script>"` button on the notification automatically does this editing for you.

<details>

<summary>
Bash</summary>

<p>

------
- Download [the deactivate script](https://gist.github.com/karrtikr/963469ba74c9b7632d2c43224ffa2f25) into say, `~/.vscode-python` directory.
- Edit your `~/.bashrc` file to add the following, you can run `code ~/.bashrc` in bash to open the file in VS Code:
   ```bash
   # >>> VSCode venv deactivate hook >>>
   source <path_to_dir>/deactivate
   # <<< VSCode venv deactivate hook <<<
   ```
  where `<path_to_dir>` is the directory where you downloaded the deactivate script.
- For example, if path to directory was `~/.vscode-python`:

  ![image](https://github.com/microsoft/vscode-python/assets/13199757/bbd259ba-762c-4573-b42b-6cbc33f401cc)

------

</p>
</details>
<details>

<summary>Powershell
</summary>

<p>

------
- Download [the deactivate.ps1 script](https://gist.github.com/karrtikr/963469ba74c9b7632d2c43224ffa2f25) into say, `~/.vscode-python` directory.
- Edit your your [PowerShell profile](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_profiles?view=powershell-7.2) to add the following, you can run `code $Profile` in pwsh to open (or if need be, create) the file in VS Code:
   ```pwsh
   # >>> VSCode venv deactivate hook >>>
   & "<path_to_dir>/deactivate.ps1"
   # <<< VSCode venv deactivate hook <<<
   ```
   where `<path_to_dir>` is the directory where you downloaded the deactivate script.
- For example, if path to directory was `~/.vscode-python`:

  ![image](https://github.com/microsoft/vscode-python/assets/13199757/0bd352c7-3c3b-4587-b256-977b81e1dfae)
------

</p>
</details>

<details>

<summary>
Zsh</summary>

<p>

------
- Download [the deactivate script](https://gist.github.com/karrtikr/963469ba74c9b7632d2c43224ffa2f25) into say, `~/.vscode-python` directory.
- Edit your `~/.zshrc` file to add the following, you can run `code ~/.zshrc` in zsh to open the file in VS Code:
   ```bash
   # >>> VSCode venv deactivate hook >>>
   source <path_to_dir>/deactivate
   # <<< VSCode venv deactivate hook <<<
   ```
   where `<path_to_dir>` is the directory where you downloaded the deactivate script.
- For example, if path to directory was `~/.vscode-python`:

   ![image](https://github.com/microsoft/vscode-python/assets/13199757/856c0c6c-28aa-45f5-a6f1-ca62f938ec52)

------

</p>
</details>

<details>
<summary>Fish
</summary>

<p>

------
- Download [the deactivate.fish script](https://gist.github.com/karrtikr/e992819a848936596ef3ca549e7b473d) into say, `~/.vscode-python` directory.
- Edit your `config.fish` file to add the following, you can run `code $__fish_config_dir/config.fish` in fish to open the file in VS Code:
   ```bash
   # >>> VSCode venv deactivate hook >>>
   source <path_to_dir>/deactivate.fish
   # <<< VSCode venv deactivate hook <<<
   ```
   where `<path_to_dir>` is the directory where you downloaded the deactivate script.
- For example, if path to directory was `~/.vscode-python`:

   ![image](https://github.com/microsoft/vscode-python/assets/13199757/a2023b91-fc2f-4d6e-b922-9a075e074bb4)

------

</p>
</details>
<details>
<summary>Csh</summary>

<p>

------
- Download [the deactivate.csh script](https://gist.github.com/karrtikr/963469ba74c9b7632d2c43224ffa2f25) into say, `~/.vscode-python` directory.
- Edit your `~/.cshrc` file to add the following, you can run `code ~/.cshrc` in csh to open the file in VS Code:
   ```bash
   # >>> VSCode venv deactivate hook >>>
   source <path_to_dir>/deactivate.csh
   # <<< VSCode venv deactivate hook <<<
   ```
   where `<path_to_dir>` is the directory where you downloaded the deactivate script.
- For example, if path to directory was `~/.vscode-python`:

   ![image](https://github.com/microsoft/vscode-python/assets/13199757/4e2897ea-8f88-44b1-ac80-d59700c1e56f)

------

</p>
</details>

<details>
<summary>Other shells</summary>

<p>

------
- Use default script for the OS:
  - If on Windows, use the script under `Powershell` category.
  - Otherwise, use the script under `Bash` category.
- Add the script at the end of corresponding initialization script for your shell.
------

</p>
</details>

Make sure to **restart the shell** after editing your script, reloading VS Code will not work to apply this change.

#### Why it works:

In the new approach, we do not run `<venv>/<bin>/activate` script which traditionally registers [the `deactivate` shell hook](https://github.com/python/cpython/blob/3f5c5649cfefe5b03cebe53b3ae766e2739eee23/Lib/venv/scripts/common/activate#L4-L36). Hence we need to add it manually to shell initialization script (`~/.bashrc` for example) which is executed automatically when a terminal starts.

#### Alternative solution:

Turn off auto-activation: Set `"python.terminal.activateEnvironment": false` and reopen the shells.