# pnpm node-gyp VS 2026 reproduction

This repo demonstrates that pnpm 10.24.0, which bundles node-gyp 11.x.x, doesn't support Visual Studio 2026.

## The problem

This bundled node-gyp is version 11.x.x, which doesn't recognize Visual Studio 2026 (version 18).

node-gyp 12.0.0 added VS 2026 support via [nodejs/node-gyp#3240](https://github.com/nodejs/node-gyp/pull/3240).

## Reproduction steps

1. Have only Visual Studio 2026 installed on Windows
2. Clone this repo
3. Run `pnpm install`

You'll see the build fail with:

```
PS C:\Users\sorin\Projects\pnpm-node-gyp> pnpm install
Lockfile is up to date, resolution step is skipped
Packages: +3
+++
Progress: resolved 3, reused 3, downloaded 0, added 3, done
node_modules/.pnpm/win-export-certificate-and-key@2.1.0/node_modules/win-export-certificate-and-key: Running install scripnode_modules/.pnpm/win-export-certificate-and-key@2.1.0/node_modules/win-export-certificate-and-key: Running install script, failed in 4.3s (skipped as optional)

dependencies:
+ system-ca 2.0.1

Done in 4.7s using pnpm v10.24.0

PS C:\Users\sorin\Projects\pnpm-node-gyp> cd node_modules/.pnpm/win-export-certificate-and-key@2.1.0/node_modules/win-export-certificate-and-key
PS C:\Users\sorin\Projects\pnpm-node-gyp\node_modules\.pnpm\win-export-certificate-and-key@2.1.0\node_modules\win-export-certificate-and-key> pnpm rebuild
.: Running install script, failed in 4.4s
. install$ node-gyp rebuild
│ C:\Users\sorin\Projects\pnpm-node-gyp\node_modules\.pnpm\win-export-certificate-and-key@2.1.0\node_modules\win-export…
│ gyp info it worked if it ends with ok
│ gyp info using node-gyp@11.5.0
│ gyp info using node@22.14.0 | win32 | arm64
│ gyp info find Python using Python version 3.13.1 found at "C:\Users\sorin\AppData\Local\Programs\Python\Python313-arm…
│ gyp ERR! find VS
│ gyp ERR! find VS msvs_version not set from command line or npm config
│ gyp ERR! find VS VCINSTALLDIR not set, not running in VS Command Prompt
│ gyp ERR! find VS could not use PowerShell to find Visual Studio 2017 or newer, try re-running with '--loglevel silly'…
│ gyp ERR! find VS
│ gyp ERR! find VS Failure details: undefined
│ gyp ERR! find VS unknown version "undefined" found at "C:\Program Files\Microsoft Visual Studio\18\Community"
│ gyp ERR! find VS could not find a version of Visual Studio 2017 or newer to use
│ gyp ERR! find VS not looking for VS2017 as it is only supported up to Node.js 21
│ gyp ERR! find VS not looking for VS2017 as it is only supported up to Node.js 21
│ gyp ERR! find VS not looking for VS2017 as it is only supported up to Node.js 21
│ gyp ERR! find VS not looking for VS2015 as it is only supported up to Node.js 18
│ gyp ERR! find VS not looking for VS2013 as it is only supported up to Node.js 8
│ gyp ERR! find VS
│ gyp ERR! find VS **************************************************************
│ gyp ERR! find VS You need to install the latest version of Visual Studio
│ gyp ERR! find VS including the "Desktop development with C++" workload.
│ gyp ERR! find VS For more information consult the documentation at:
│ gyp ERR! find VS https://github.com/nodejs/node-gyp#on-windows
│ gyp ERR! find VS **************************************************************
│ gyp ERR! find VS
│ gyp ERR! configure error
│ gyp ERR! stack Error: Could not find any Visual Studio installation to use
│ gyp ERR! stack at VisualStudioFinder.fail (C:\Users\sorin\AppData\Local\node\corepack\v1\pnpm\10.24.0\dist\node_modul…
│ gyp ERR! stack at VisualStudioFinder.findVisualStudio (C:\Users\sorin\AppData\Local\node\corepack\v1\pnpm\10.24.0\dis…
│ gyp ERR! stack at process.processTicksAndRejections (node:internal/process/task_queues:105:5)
│ gyp ERR! stack at async createBuildDir (C:\Users\sorin\AppData\Local\node\corepack\v1\pnpm\10.24.0\dist\node_modules\…
│ gyp ERR! stack at async run (C:\Users\sorin\AppData\Local\node\corepack\v1\pnpm\10.24.0\dist\node_modules\node-gyp\bi…
│ gyp ERR! System Windows_NT 10.0.26200
│ gyp ERR! command "C:\\Program Files\\nodejs\\node.exe" "C:\\Users\\sorin\\AppData\\Local\\node\\corepack\\v1\\pnpm\\1…
│ gyp ERR! cwd C:\Users\sorin\Projects\pnpm-node-gyp\node_modules\.pnpm\win-export-certificate-and-key@2.1.0\node_modul…
│ gyp ERR! node -v v22.14.0
│ gyp ERR! node-gyp -v v11.5.0
│ gyp ERR! not ok
└─ Failed in 4.4s at C:\Users\sorin\Projects\pnpm-node-gyp\node_modules\.pnpm\win-export-certificate-and-key@2.1.0\node_modules\win-export-certificate-and-key
 ELIFECYCLE  Command failed with exit code 1.
 WARN   Local package.json exists, but node_modules missing, did you mean to install?
```

## Expected behavior

Native addons should compile successfully.x supports VS 2026.

## Environment

- pnpm: 10.24.0
- Node: 22.14.0
- OS: Windows 11 Professional
- Visual Studio: 2026 (18.0.x)
