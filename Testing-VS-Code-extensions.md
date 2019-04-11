**How to test**:
- [build Theia from sources](https://github.com/theia-ide/theia/blob/master/doc/Developing.md#quick-start)
- create `plugins` folder under Theia repo folder
- download an extension (vsix file) from [VS Code Marketplace](https://marketplace.visualstudio.com/vscode) to `plugins` folder:<sup>1</sup>
<img width="320" alt="screen shot 2019-01-18 at 09 05 54" src="https://user-images.githubusercontent.com/3082655/51373362-5ade9f80-1b00-11e9-9062-bdcc166a0df2.png">

- [start Theia browser example](https://github.com/theia-ide/theia/blob/master/doc/Developing.md#run-the-browser-based-example-application)
- check that the extension is installed, `View` main menu -> `Plugins`
- test functionality of the extension

**If something does not work**:
- file an issue
   - please check first that there is no similar issue already
- mention which extension
- what does not work
  - always check your expectations with what VS Code does
- check browser console and server logs for errors and warnings. If there are some, mention them in the issue as well

<sup>1</sup>Alternatively, you can use the command "Deploy plugin by id" from the command palette. When asked for a parameter, enter the following: ```vscode:extension/<exension id>```. "\<extension id\>" stands for the "Unique Identifier" from the extension homepage in the VS Code Marketplace.
