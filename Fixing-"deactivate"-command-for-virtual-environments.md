"deactivate" not working by default is a limitation of our [new approach to activate terminals](https://aka.ms/vscodePythonTerminalActivation). To fix this add the following script to any of the init scripts for the shell you're using:
<details>

<summary>
Bash</summary>

<p>

------
- Add one of the following to `~/.bashrc` file. Run `code ~/.bashrc` in bash to open the file in VS Code:
  - Download [`deactivate`](https://gist.github.com/karrtikr/963469ba74c9b7632d2c43224ffa2f25) script and add the following:
  
      ```bash
      source <path_to_dir>/deactivate
      ```
  - Or add contents of [`deactivate`](https://gist.github.com/karrtikr/963469ba74c9b7632d2c43224ffa2f25) directly.
------

</p>
</details>
<details>

<summary>Powershell
</summary>

<p>

------
- Add one of the following to your [PowerShell profile](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_profiles?view=powershell-7.2). Run `code $Profile` in pwsh to open the file in VS Code:
  - Download [`deactivate.ps1`](https://gist.github.com/karrtikr/97a7373c6a9e6e3c2df8a57992e2ef0a) script and add the following:
  
      ```pwsh
      & "<path_to_dir>/deactivate.ps1"
      ```
  - Or add contents of [`deactivate.ps1`](https://gist.github.com/karrtikr/97a7373c6a9e6e3c2df8a57992e2ef0a) directly.
------

</p>
</details>

<details>

<summary>
Zsh</summary>

<p>

------
- Add one of the following to `~/.zshrc` file. Run `code ~/.zshrc` in bash to open the file in VS Code:
  - Download [`deactivate`](https://gist.github.com/karrtikr/963469ba74c9b7632d2c43224ffa2f25) script and add the following:
  
      ```bash
      source <path_to_dir>/deactivate
      ```
  - Or add contents of [`deactivate`](https://gist.github.com/karrtikr/963469ba74c9b7632d2c43224ffa2f25) directly.
------

</p>
</details>

<details>
<summary>Fish
</summary>

<p>

------
- Add one of the following to your `config.fish`. Run `code $__fish_config_dir/config.fish` in fish to open the file in VS Code:
  - Download [`deactivate.fish`](https://gist.github.com/karrtikr/e992819a848936596ef3ca549e7b473d) script and add the following:
  
      ```fish
      source <path_to_dir>/deactivate.fish
      ```
  - Or add contents of [`deactivate.fish`](https://gist.github.com/karrtikr/e992819a848936596ef3ca549e7b473d) directly.
------

</p>
</details>
<details>
<summary>Csh</summary>

<p>

------
-Add one of the following to your `~/.cshrc`. Run `code ~/.cshrc` in fish to open the file in VS Code:
  - Download [`deactivate.csh`](https://gist.github.com/karrtikr/36b7f07afd70200620b274f1937fa810) script and add the following:
  
      ```fish
      source <path_to_dir>/deactivate.csh
      ```
  - Or add contents of [`deactivate.csh`](https://gist.github.com/karrtikr/36b7f07afd70200620b274f1937fa810) directly.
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

#### Why it works:

In the new approach, we do not run `<venv>/<bin>/activate` script which traditionally registers [the `deactivate` shell hook](https://github.com/python/cpython/blob/3f5c5649cfefe5b03cebe53b3ae766e2739eee23/Lib/venv/scripts/common/activate#L4-L36). Hence we need to add it manually to shell initialization script (`~/.bashrc` for example) which is executed automatically when a terminal starts.

#### Alternative solutions:

1. Turn off auto-activation: Set `"python.terminal.activateEnvironment": false` and reopen the shells.
2. Reactivate selected environment (for example, using `source <venv>/<bin>/activate`) and then "deactivate" command should work.