This document explains how LSP and Monaco are integrated together in Theia.

### Components

- VS Code Language Client
  - [Microsoft/vscode-languageclient](https://github.com/microsoft/vscode-languageserver-node/tree/master/client) allows VS Code extensions to integrate language servers adhering to the [language server protocol](https://github.com/Microsoft/vscode-languageserver-protocol) (LSP).
  - We've decided to reuse it instead of implementing and maintaining custom Monaco language client, since LSP apis are very close to VS Code and Monaco apis.
  - Unfortunately, it's transpiled to es6 and Theia code is transpiled to es5. So instead of using it directly, we use a fork transpiled to es5: [TypeFox/vscode-base-languageclient](https://github.com/TypeFox/vscode-languageserver-node/tree/master/client).
    - We've tried migrating Theia to es6, but:
      - It produces incompatible code against ts libraries which are compiled for es5, i.e. it cannot extend classes compiled against es5 with generated es6 code.
      - It breaks semantics of some JS functions i.e. `Object.keys` returns all properties if target is es5 (to be compatible with es3), but only enumerable for es6. We've discovered that it adds bugs in Theia code (like for proxies) and its dependencies (inversifyjs).
      - Because of it compiling different components against different es version will add maintenance overhead for us now and we've decided to stick with a fork.
- JSON RPC over Web Socket
  - [TypeFox/vscode-ws-jsonrpc](https://github.com/TypeFox/vscode-ws-jsonrpc) implements communication between a JSON RPC client and server over WebSocket based on [Microsoft/vscode-jsonrpc](https://github.com/microsoft/vscode-languageserver-node/tree/master/jsonrpc).
- Monaco Language Client
  - [TypeFox/monaco-languageclient](https://github.com/TypeFox/monaco-languageclient) allows Monaco editor to integrate language servers adhering to the LSP.
  - For LSP, it has runtime dependencies only to [TypeFox/vscode-base-languageclient](https://github.com/TypeFox/vscode-languageserver-node/tree/master/client). In practice, it's always used in the browser context, so end clients should use [TypeFox/vscode-ws-jsonrpc](https://github.com/TypeFox/vscode-ws-jsonrpc) as well in order to communicate with language servers running on the backend via web-sockets. In order to ensure that, the repository comes with an example depending on local version of Monaco language client and [TypeFox/vscode-ws-jsonrpc](https://github.com/TypeFox/vscode-ws-jsonrpc).
  - For Monaco, it does not have runtime dependencies in order to allow alternative Monaco distribution:
    - It uses [Microsoft/monaco-editor-core](https://www.npmjs.com/package/monaco-editor-core) as a dev dependency in order to get access to Monaco apis at compilation time.
    - [Microsoft/monaco-editor-core](https://www.npmjs.com/package/monaco-editor-core) is a minimal official distribution. It does not include any language grammar or smartness contributions.
    - An example in the repo is using [Microsoft/monaco-editor-core](https://www.npmjs.com/package/monaco-editor-core) as a runtime dependency for the demonstration purposes.
- Theia
  - Theia is using [TypeFox/monaco-editor-core](https://www.npmjs.com/package/@typefox/monaco-editor-core) distribution that does not contain any language contributions as [Microsoft/monaco-editor](https://www.npmjs.com/package/monaco-editor), and not tree shaken as [Microsoft/monaco-editor-core](https://www.npmjs.com/package/monaco-editor-core):
    - We are not interested in Monaco grammars and smartness for languages like css, js/ts, json and so on, because we define grammars with TextMate for VS Code compatibility and provide language smartness via LSP.
    - We don't need tree shaking because we want to consume a bit more than just Monaco from VS Code repository in order to reuse complete functionality of the quick palette and other services for VS Code compatibility.
  - Monaco integration logic should be encapsulated into `@theia/monaco` extension and not used lightly in other extensions, since we rely on internal VS Code apis. During the upgrade it should be enough to update this extension.
  - End clients should work with Monaco agnostic apis, like `@theia/editor` that provides apis similar to Monaco but based on stable LSP apis. `@theia/monaco` extension is responsible for conversions between LSP and Monaco apis.
  - Monaco, VS Code and LSP apis are generally very close with a difference that positions in Monaco are 1-based, but 0-based in VS Code and LSP.

### Layers

| Layer | API | Uses |
| ------------- | ------------- | ------------- | 
| `@theia/plugin-ext(-vscode)` | VS Code <-> LSP<br>VS Code <-> Monaco | `vscode-languageserver-protocol`<br>`vscode`<br> `@theia/monaco` and its dependent | 
| `@theia/editor` and its clients | LSP | `vscode-languageserver-protocol` | 
| `@theia/monaco` | LSP <-> Monaco | `@theia/editor`<br>`vscode-languageserver-protocol`<br>`monaco-editor-core`<br>`monaco-languageclient` | 
| Monaco language client | Monaco <-> LSP<br>LSP <-> VS Code | `vscode`<br>`vscode-languageserver-protocol`<br>`monaco-editor-core`<br>`vscode-base-languageclient` | 
| VS Code language client  | VS Code <-> LSP | `vscode`<br>`vscode-languageserver-protocol` |  
| Language server (JS/TS, Java and so on)  | LSP <-> language | `vscode-languageserver-protocol` |  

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

#### Upgrade [TypeFox/monaco-languageclient](https://github.com/TypeFox/monaco-languageclient) to the latest [TypeFox/vscode-base-languageclient](https://github.com/TypeFox/vscode-languageserver-node/tree/master/client) and [TypeFox/vscode-ws-jsonrpc](https://github.com/TypeFox/vscode-ws-jsonrpc)
- Update package.json files to versions of dependencies in previous steps.
- Update vscode engine and version in alignment with a version used by [TypeFox/vscode-base-languageclient](https://github.com/TypeFox/vscode-languageserver-node/tree/master/client).
- Get rid of node-modules and lock files and then install dependencies again for all packages.
- Make sure that library and examples compiling:
  - If converters between Monaco and LSP breaks then can have a look at `codeConverter` and `protocolConverter` in [TypeFox/vscode-base-languageclient](https://github.com/TypeFox/vscode-languageserver-node/tree/master/client) in order to understand how converters should be updated. Make sure to look at a branch matching to the latest version.
  - If VS Code API compatibility breaks then check whether new apis are used by [TypeFox/vscode-base-languageclient](https://github.com/TypeFox/vscode-languageserver-node/tree/master/client). If not then just mock them. If they are used implement them with LSP apis.
  - It could be that previously mocked VS Code APIs are used now. They should be implemented as well.
    - You can get a list of used vscode symbols with `npx @theia/vscode-coverage -m src/main.ts` running from `vscode-languageserver-node/client`.
- Use the JSON server example for smoke testing.
- If everything is fine then publish it as next version and test in Theia.
  - Temporarily update version in package.json to `${next-version}-next.1` and then call `npm publish --tag=next` in order to publish with `next` tag, if you need to iterate several times then increment the last number.
  - Commit all changes.
  - Login to npm with TypeFox user and publish: `npm login && npx np`.
    - **Important:** don't use `npm publish` but `npx np` for publishing in order to have proper tag and bump a _minor_ version
    - Alternatively do a PR with steps above from your fork and ask someone from TypeFox to publish.

#### Upgrade [TypeFox/monaco-languageclient](https://github.com/TypeFox/monaco-languageclient) to the latest [Microsoft/monaco-editor-core](https://www.npmjs.com/package/monaco-editor-core)
- TBD...

#### Upgrade [TypeFox/monaco-editor-core](https://www.npmjs.com/package/@typefox/monaco-editor-core) to the latest [Microsoft/monaco-editor-core](https://www.npmjs.com/package/monaco-editor-core)
- TBD...

#### Upgrade Theia to the latest [TypeFox/monaco-languageclient](https://github.com/TypeFox/monaco-languageclient) and [TypeFox/monaco-editor-core](https://www.npmjs.com/package/@typefox/monaco-editor-core)
- TBD...
