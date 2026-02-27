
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
