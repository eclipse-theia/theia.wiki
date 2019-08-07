This document explains how LSP and Monaco are integrated together in Theia.

### Components

- VS Code language client
  - [Microsoft/vscode-languageclient](https://github.com/microsoft/vscode-languageserver-node/tree/master/client) allows VS Code extensions to integrate language servers adhering to the [language server protocol](https://github.com/Microsoft/vscode-languageserver-protocol) (LSP).
  - We've decided to reuse it instead of implementing and maintaining custom Monaco language client, since LSP apis are very close to VS Code and Monaco apis.
  - Unfortunately, it's transpiled to es6 and Theia code is transpiled to es5. So instead of using it directly, we use a fork transpiled to es5: [TypeFox/vscode-base-languageclient](https://github.com/TypeFox/vscode-languageserver-node/tree/master/client).
    - We've tried migrating Theia to es6, but:
      - It produces incompatible code against ts libraries which are compiled for es5, i.e. it cannot extend classes compiled against es5 with generated es6 code.
      - It breaks semantics of some JS functions i.e. `Object.keys` returns all properties if target is es5 (to be compatible with es3), but only enumerable for es6. We've discovered that it adds bugs in Theia code (like for proxies) and its dependencies (inversifyjs).
      - Because of it compiling different components against different es version will add maintenance overhead for us now and we've decided to stick with a fork.
- JSON RPC over Web Socket
  - [TypeFox/vscode-ws-jsonrpc](https://github.com/TypeFox/vscode-ws-jsonrpc) implements communication between a JSON RPC client and server over WebSocket based on [Microsoft/vscode-jsonrpc](https://github.com/microsoft/vscode-languageserver-node/tree/master/jsonrpc).

- [Microsoft/monaco-editor-core](https://www.npmjs.com/package/monaco-editor-core)
> Why not [Microsoft/monaco-editor](https://www.npmjs.com/package/monaco-editor)?
- [typefox/monaco-editor-core](https://www.npmjs.com/package/@typefox/monaco-editor-core)
- [typefox/monaco-languageclient](https://github.com/TypeFox/monaco-languageclient)

### Migration Guidelines

#### Upgrade [TypeFox/vscode-base-languageclient](https://github.com/TypeFox/vscode-languageserver-node/tree/master/client) to latest [Microsoft/vscode-languageclient](https://github.com/microsoft/vscode-languageserver-node/tree/master/client)
  - Make a new branch and reset it to the latest upstream state:
```bash
# upstream should point to https://github.com/microsoft/vscode-languageserver-node
git reset --hard upstream/master
# see version in package.json
git checkout -b monaco-languageclient/${version} 
git push -u origin HEAD
```
  - In package.json rename to `vscode-base-languageclient`.
  - In tsconfig.json switch to es5 and enable `downlevelIteration`.
  - Install dependencies and compile from the root: `npm i && npm run clean && npm run compile`.
  - Commit all changes.
  - Login to npm with TypeFox user and publish: `npm login && npm publish`.
    - Alternatively do a PR with steps above from your fork and ask someone from TypeFox to publish.

#### Upgrade [TypeFox/vscode-ws-jsonrpc](https://github.com/TypeFox/vscode-ws-jsonrpc) to latest [Microsoft/vscode-jsonrpc](https://github.com/microsoft/vscode-languageserver-node/tree/master/jsonrpc)
  - The version range for [Microsoft/vscode-jsonrpc](https://github.com/microsoft/vscode-languageserver-node/tree/master/jsonrpc) should be included as a dependency by [Microsoft/vscode-languageclient](https://github.com/microsoft/vscode-languageserver-node/tree/master/client) used on the previous step.
  - In package.json update version to the latest vscode-jsonrpc version, use caret versions for minor forward compatibility.
  - Install dependencies and compile from the root: `npm i && npm run clean && npm run compile`.
  - Commit all changes.
  - Login to npm with TypeFox user and publish: `npm login && npx np`.
    - **Important:** don't use `npm publish` but `npx np` for publishing in order to have proper tag and bump a _minor_ version
    - Alternatively do a PR with steps above from your fork and ask someone from TypeFox to publish.

#### TBD...
- TBD...