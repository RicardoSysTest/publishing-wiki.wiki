
## Runnig an Electron App

1. Start by creating a folder and initializing an npm package within it with `npm init`
2. Install Electron into your app's devDependencies `npm install electron --save-dev` 
3. Before creating your first Electron app, use a trivial script to ensure your main process entry point is configured correctly. Create a index.js file in the root folder of your project with a single line of code:
```js
   console.log(`Hello from Electron`);
```
4.To execute this script, add `electron .` to the start command in the `scripsts` field of your package.json. This command will tell the Electron executable to look for the main script in the current directory and run it in dev mode:
```js
{
  "name": "my-electron-app",
  "version": "1.0.0",
  "description": "Hello World!",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Jane Doe",
  "license": "MIT",
  "devDependencies": {
    "electron": "23.1.3"
  }
}
```
4. Execute the command `npm run start`

## Loading a web page into a BrowserWindow
In Electron, each window displays a web page that can be loaded either from a local HTML file or a remote web address. For this example, you will be loading in a local file. Start by creating a barebones web page in an index.html file in the root folder of your project:
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <!-- https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP -->
    <meta
      http-equiv="Content-Security-Policy"
      content="default-src 'self'; script-src 'self'"
    />
    <meta
      http-equiv="X-Content-Security-Policy"
      content="default-src 'self'; script-src 'self'"
    />
    <title>Hello from Electron renderer!</title>
  </head>
  <body>
    <h1>Hello from Electron renderer!</h1>
    <p>👋</p>
  </body>
</html>
```
Now that you have a web page, you can load it into an Electron [BrowserWindow](https://www.electronjs.org/docs/latest/api/browser-window). Replace the contents of your index.js file with the following code. We will explain each highlighted block separately:
```js
const { app, BrowserWindow } = require('electron')

const createWindow = () => {
  const win = new BrowserWindow({
    width: 800,
    height: 600
  })

  win.loadFile('index.html')
}

app.whenReady().then(() => {
  createWindow()
})
```

### Import Module
```js
/*
* Importing two Electron modules:
   - app          => Control the application event lifecycle
   -BrowserWindow => Creates and manages app window.
*/
const { app, BrowserWindow } = require('electron')
```

### Writting a reusable function to istantaite windows
The `createWindow` function loads your web page into a new BrowerWindow instance:
```js
const createWindow = () => {
  const win = new BrowserWindow({
    width: 800,
    height: 600
  })

  win.loadFile('index.html')
}
```