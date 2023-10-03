"deactivate" not working by default is a limitation of our [new approach to activate terminals](https://github.com/microsoft/vscode-python/wiki/Activate-Environments-in-Terminal-Using-Environment-Variables). To fix this add the following script for the shell you're using:
<details>

<summary>
For bash, add at end of <code>~/.bashrc</code></summary>

<p>

```
XXX
```

</p>
</details>


#### Why it works:

In the new approach, we do not run `<venv>/<bin>/activate` script which contains the following block to register [the `deactivate` shell hook](https://github.com/python/cpython/blob/3f5c5649cfefe5b03cebe53b3ae766e2739eee23/Lib/venv/scripts/common/activate#L4-L36). Hence by manually adding it to the very end of shell init file (`~/.bashrc` for example), we can solve the issue.