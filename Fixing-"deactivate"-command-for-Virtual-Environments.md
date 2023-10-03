
"deactivate" not working by default is a limitation of our [new approach to activate terminals](https://aka.ms/vscodePythonTerminalActivation). To fix this add the following script to any of the init scripts for the shell you're using:
<details>

<summary>
Bash/Zsh</summary>

<p>

Add at end of `~/.bashrc` or `~/.zshrc`

```
XXX
```

</p>
</details>
<details>

<summary>Powershell
</summary>

<p>

Add at end of any of the profile init scripts:

```
XXX
```

</p>
</details>
<details>

<summary>Fish
</summary>

<p>

Add at end of `~/.config/fish/config.fish`

```
XXX
```

</p>
</details>
<details>
<summary>Csh</summary>

<p>

Add at end of <code>~/.cshrc</code>

```
XXX
```

</p>
</details>

<details>
<summary>Other shells</summary>

<p>

Use default script for the OS:

- If on Unix, use the script under `Bash/Zsh` category.
- If Windows, use the script under `Powershell` category.

Add the following script at the end of corresponding init script for your shell.

</p>
</details>

#### Why it works:

In the new approach, we do not run `<venv>/<bin>/activate` script which traditionally registers [the `deactivate` shell hook](https://github.com/python/cpython/blob/3f5c5649cfefe5b03cebe53b3ae766e2739eee23/Lib/venv/scripts/common/activate#L4-L36). Hence we need to add it manually to the very end of shell init file (`~/.bashrc` for example) which is executed automatically when a terminal starts.