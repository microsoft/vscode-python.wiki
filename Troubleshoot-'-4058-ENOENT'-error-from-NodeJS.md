There're a few known causes for such an error when launching process using NodeJS:
```node
  Error: spawn <configured shell> ENOENT
	at ChildProcess._handle.onexit (node:internal/child_process:283:19)
	at onErrorNT (node:internal/child_process:478:16)
	at process.processTicksAndRejections (node:internal/process/task_queues:83:21)] {
  errno: -4058,
  code: 'ENOENT',
```
It could be due to one of environment variables being misconfigured. Here's how you can fix it.

# Comspec variable

Make sure `ComSpec` points to the correct value. Usually it is `ComSpec=C:\WINDOWS\system32\cmd.exe`.

![image](https://user-images.githubusercontent.com/13199757/207317911-8a7bea7e-6edf-42a4-be16-66c48cdd9ff7.png)

You can fix it using the environment variable UI. In the start menu type 'environment`, you should get this option
![image](https://user-images.githubusercontent.com/3840081/125742612-8b0f3852-063e-4fae-9656-522fc8c2a2c5.png)

Click on the following button:
![image](https://user-images.githubusercontent.com/3840081/125742891-1bc1205a-5a46-4034-9d59-c40f577c2061.png)

You should see `ComSpec` in the System Environment variable section:
![image](https://user-images.githubusercontent.com/3840081/125742992-93bb0758-0219-4c38-9230-9fea90af2657.png)

Make sure to then close and re-open all instances of VS Code ⚠️ DO NOT RESTART YOUR COMPUTER ⚠️ as you may not be able to log again if `ComSpec` is set to an incorrect value.

# Path variable

Your `Path` variable might be missing certain directories such as `C:\WINDOWS\system32`, this can break a lot of things on Windows:

![image](https://user-images.githubusercontent.com/60888380/145476569-fb07009e-21ef-4c3c-a312-0887006ce4b2.png)

This is what it typically looks like:

![image](https://user-images.githubusercontent.com/3840081/145476876-3bbbfb7d-4b82-4277-a5d6-99275e14a5bc.png)

Notice that `C:\Windows\System32` is the first entry.

You can use the environments variable editor to restore the `PATH` env variable, make sure that system32 is at the top of the list:
![image](https://user-images.githubusercontent.com/3840081/145479076-fc29b9c5-4e84-46e0-ab5a-7145c911ba39.png)

Fix that, then close and re-open all instances of VS Code.

# Previously reported issues on this

- Due to incorrect `ComSpec`: [issue](https://github.com/microsoft/vscode-python/issues/20339#issuecomment-1348448547)
- Due to incorrect `Path`: [issue](https://github.com/microsoft/vscode-python/issues/18138#issuecomment-990265961)