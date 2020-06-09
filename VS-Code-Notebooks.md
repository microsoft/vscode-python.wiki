**Currently only supported in development**
* Download source
* Open source in `VS Code Insiders`
* Modify user `settings.json` to add the following:
```json
	"python.experiments.optInto": [
		"LocalZMQKernel - experiment",
		"NativeNotebook - experiment"
	],
```
* `npm ci`
* `npx gulp compile-renderers`
* Start debugging extension
* You will be prompted to reload VS Code, please do so
	* this is because we modify the package.json
