The code is fully implemented in [TypeScript](https://github.com/microsoft/typescript). Within the top level folders, that indicate what the contained code is about, we separate between the following platforms:
- `-common`: Source code that only requires basic JavaScript APIs and run in all the other target environments
- `-browser`: Source code that requires the `browser` APIs like access to the DOM
  - may use code from: `common`
- `-node`: Source code that requires [`nodejs`](https://nodejs.org) APIs
  - may use code from: `common`
- `-electron-browser`: Source code that requires the [Electron renderer-process](https://github.com/atom/electron/tree/master/docs#modules-for-the-renderer-process-web-page) APIs
  - may use code from: `common`, `browser`, `node`
- `-electron-main`: Source code that requires the [Electron main-process](https://github.com/atom/electron/tree/master/docs#modules-for-the-main-process) APIs
  - may use code from: `common`, `node`
