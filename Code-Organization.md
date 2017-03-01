The code is fully implemented in [TypeScript](https://github.com/microsoft/typescript) and sits below the npm scope `@theia` separated in individual node packages. 
Each name is comprised of two parts, the actual name and a platform suffix, indicating one of the following target platform:
- `-common`: Source code that only requires basic JavaScript APIs and run in all the other target environments
- `-dom`: Source code that requires the `browser` APIs like access to the DOM
  - may use code from: `common`
- `-node`: Source code that requires [`nodejs`](https://nodejs.org) APIs
  - may use code from: `common`
- `-electron-dom`: Source code that requires the [Electron renderer-process](https://github.com/atom/electron/tree/master/docs#modules-for-the-renderer-process-web-page) APIs
  - may use code from: `common`, `dom`, `node`
- `-electron-main`: Source code that requires the [Electron main-process](https://github.com/atom/electron/tree/master/docs#modules-for-the-main-process) APIs
  - may use code from: `common`, `node`
