**How to test**:
- [build Theia from sources](https://github.com/theia-ide/theia/blob/master/doc/Developing.md#quick-start)
- create `plugins` folder under Theia repo folder
- download an extension (vsix file) from [VS Code Marketplace](https://marketplace.visualstudio.com/vscode) to `plugins` folder:<sup>1</sup>
<img width="320" alt="screen shot 2019-01-18 at 09 05 54" src="https://user-images.githubusercontent.com/3082655/51373362-5ade9f80-1b00-11e9-9062-bdcc166a0df2.png">

- [start Theia browser example](https://github.com/theia-ide/theia/blob/master/doc/Developing.md#run-the-browser-based-example-application)
- check that the extension is installed, `View` main menu -> `Plugins`
- test functionality of the extension

----

Alternatively, if you want to try any of the existing [`vscode-extension-samples`](https://github.com/microsoft/vscode-extension-samples) without packaging them into a `.vsix` with `vsce`. You can do the following:
 - Clone the samples:
```
git clone https://github.com/microsoft/vscode-extension-samples.git
```
 - Build one of the samples, for instance `webview-sample`:
```
cd vscode-extension-samples/webview-sample/ && npm i && npm run compile
```
 - Make sure the `out` folder exists with the `extension.js` content.
 - Start Theia and open a workspace on the sample. In this case, it is `path/to/the/vscode-extension-samples/webview-sample/`.
 - <kbd>F1</kbd> > `Hosted Plugin: Start Instance`. Your instance will open in a new window on port `3030`.
 - Try the extension.
   - For instance, with the `webview-sample`, <kbd>F1</kbd> > `Cat Codinng: Start cat coding session` > 🐈

----

**If something does not work**:
- file an issue
   - please check first that there is no similar issue already
- mention which extension
- what does not work
  - always check your expectations with what VS Code does
- check browser console and server logs for errors and warnings. If there are some, mention them in the issue as well


<sup>1</sup>Alternatively, you can use the command "Deploy plugin by id" from the command palette. When asked for a parameter, enter the following: ```vscode:extension/<exension id>```. "\<extension id\>" stands for the "Unique Identifier" from the extension homepage in the VS Code Marketplace.