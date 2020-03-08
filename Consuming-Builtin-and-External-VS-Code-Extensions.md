## Description

The project has made substantial efforts in improving **VS Code extension support**.
For this reason, language-specific extensions in Theia are deprecated and are instead replaced by **builtin** VS Code extensions. The main reasons for using pre-existing extensions are the following:
- Increased functionality (including new commands, preferences, features).
- Better support (VS Code are the contributors for the builtins and the extensions are well tested and feature-rich).
- Less overall maintenance for the project.

## Migration Steps

The following are migration steps for any applications who wish to use **builtin** extensions:

1. Remove any deprecated extensions (extensions listed in the following [pull-request](https://github.com/eclipse-theia/theia/pull/6933) should be removed unless maintained by external sources.
2. Include the necessary `plugin` dependencies:

```json
"@theia/plugin-dev": "latest",
"@theia/plugin-ext": "latest",
"@theia/plugin-ext-vscode": "latest",
```
3. In your application's `package.json`, you can add the location of where you want plugins to be located
(the default value is `plugins`):

```json
"theiaPluginsDir": "plugins",
```
4. In your application's `package.json`, you can list the plugins you want to be downloaded by providing a unique quantifier and a URL location (for example, the project uses `.vsix` files published under a repo's GitHub releases tab)

```json
"theiaPlugins": {
    "vscode-builtin-bat": "https://github.com/theia-ide/vscode-builtin-extensions/releases/download/v1.39.1-prel/bat-1.39.1-prel.vsix",
    "vscode-builtin-clojure": "https://github.com/theia-ide/vscode-builtin-extensions/releases/download/v1.39.1-prel/clojure-1.39.1-prel.vsix",
    "vscode-builtin-coffeescript": "https://github.com/theia-ide/vscode-builtin-extensions/releases/download/v1.39.1-prel/coffeescript-1.39.1-prel.vsix",
    "vscode-builtin-configuration-editing": "https://github.com/theia-ide/vscode-builtin-extensions/releases/download/v1.39.1-prel/configuration-editing-1.39.1-prel.vsix",
    "vscode-builtin-cpp": "https://github.com/theia-ide/vscode-builtin-extensions/releases/download/v1.39.1-prel/cpp-1.39.1-prel.vsix",
    "vscode-builtin-csharp": "https://github.com/theia-ide/vscode-builtin-extensions/releases/download/v1.39.1-prel/csharp-1.39.1-prel.vsix"
}
```
5. Plugins can be downloaded using the new `theia download:plugins` script provided by the `@theia/cli` extension.
For example:

```json
"scripts": {
  "prepare": "yarn build && yarn download:plugins",
  "build": "theia rebuild:electron && theia build",
  "start": "electron scripts/theia-electron-main.js",
  "package": "electron-builder",
  "package:preview": "electron-builder --dir",
  "download:plugins": "theia download:plugins"
},
```
6. The plugins directory must be referenced so the application can successfully locate them.<br /> There are two approaches to satisfy the lookup:

   - Use the `THEIA_DEFAULT_PLUGINS` environment variable:

   ```bash
   export THEIA_DEFAULT_PLUGINS=local-dir://absolute-path-to-plugins-folder
   ```
   - Use the command line option:

   ```bash
   theia start --plugins=local-dir:../../plugins
   ```

## Additional Examples

You can also take a look at examples from [theia-apps](https://github.com/theia-ide/theia-apps) as images have been updated to include builtin and external extensions.