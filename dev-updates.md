This is a log of developer insights and progress.

### Entry 1: What is Electron?

Online references do a poor job of differentiating Electron from Electron tooling and utilities. Complicating the picture is understanding how Webpack works (dev tool) with `node` (dev tool) and `npm` (dev package tool). Even the "official" tools overlap in their purpose, and reference implementations do not clearly distinguish between the multiple code execution starting points and multiple build stages, many of which have the *same name* but run in a *different context*. As for myself, I'm not familiar with using `npm` as the main build tool interface or with Webpack's build process. 

#### The Essence of Electron

* The Electron npm package has two parts: a runtime binary that is NodeJS combined with Chromium, and a NodeJS library that provides helpers to integrate with the native operating system.
* Electron allows you to write web applications using HTML/CSS/JAVASCRIPT that run in "renderer" (browser window) processes that are like tabs in Chrome. These web applications, running in an Electron renderer process, can also access any NodeJS feature! This makes the system very powerful and self-contained.
* To write Electron code, you require the 'electron' library in your NodeJS program, then access its various helper objects to spawn Browser Windows and access operating system features. In this way, you can make your web application work like a desktop app.
* To distribute an Electron App, you bundle the Electron runtime binary with your files. There is a separate tool called electron-builder that will automate this process for you.
* Likewise, there are many other tools that purport to simplify Electron development for you. However, these tools are *NOT* part of Electron and do not help you develop an understanding of essential Electron development concepts. If anything they obfuscate what Electron actually does using out-of-date tools and documentation. 

A simple Electron app consists of two files: a NodeJS program (e.g. `main.js`) that uses the `electron` library to open an HTML file (e.g. `index.html`) into a Chromium BrowserWindow. The HTML file can then load its own assets (javascript, css, etc) like any web page running in the Chrome browser. The additional superpower that Electron-hosted web pages gain is access to the NodeJS environment in client-side Javascript, meaning your web page can do all kinds of interesting things that are usually forbidden by the browser for security reasons. 

Note that your local web pages are accessed as *FILES*, but you can also access assets via HTTP/HTTPS as well. However, since Electron provides *full access to your NodeJS environment*, be careful about what you load.

#### Webpack and Electron

More advanced web app development uses a build tool like Webpack, which is designed to be used from the command line. 

* Webpack is a tool that enables modular javascript WebApp development. 
* Webpack automagically rewrites individual .JS files into  into a compact "bundle" file that is ready for use in a web server. 
* Webpack *only* makes bundles, but it can also do transformation as it bundles (e.g. converting JSX to JS through Babel) through its extensive "loaders" and "plugins" ecosystem.
* Webpack itself does not handle development serving or livereloading, but `webpack-dev-server` is a utility that does this.
* Webpack is often invoked through NPM scripts defined in `package.json`, which acts as the primary task runner for development compilation and debugging tasks.

Important Webpack Concepts:

* The best concise overview of how Webpack works is [Webpack Concepts](https://webpack.js.org/concepts/). Don't waste your time searching for other tutorials on Webpack until you have read this. 
* Concept: Webpack is a NodeJS-based tool. The Webpack configuration files are written in Javascript and executed by Node, exporting a configuration object. 
* Concept: The Webpack configuration file is an executable Javascript file that exports an object. It has access to NodeJS and NPM packages, so this is where you can "script" Webpack itself.
* Concept: Webpack basic operation starts with a defined "entry point" file, scanning it for other included javascript, css, or other assets. Ultimately, these files are "bundled" together in the `dist` folder by default and are ready to be served to a web browser.
* Concept: Webpack "tests" tell it how to process each kind of file using a "loader". For example, `.js` files can be handled by `babel-loader` before it's bundled. Here's a list of [available loaders](https://webpack.js.org/loaders/).
* Concept: Webpack has "plugins", which can hook into different stages of the Webpack lifecycle. See the list of [available plugins](https://webpack.js.org/plugins/), or for deeper understanding  see the [API Reference](https://webpack.js.org/api/) for the various Compiler and Compilation hooks available. 
* Concept: Webpack configuration files are often designed to be "merged" together, so you need to understand the `webpack-merge` *and* Webpack's default values to make any sense of it. You also need to understand the concepts above.

#### Electron, Webpack, and NPM

After incorporating Webpack into our development workflow, we have the following **tasks** to implement through the `npm run` script interface:

* **BUILD:APP** uses Webpack to create the bundled javascript, assets, and html page for the Electron App. The bundle is written to a 'dist' folder.
* **BUILD:WEB** uses Webpack to create the bundled javascript, assets, and html pages for the Web App, which is a different set of files that are served from our Express server.
* **BUILD** invokes BUILD:APP and BUILD:WEB
* **DEV** invokes BUILD, then launches the Electron binary with the MainProcess program `main.js`. MainProcess opens a BrowserWindow that loads the ElectronApp html file from 'dist' and enables "live reloading" on all ElectronApp, WebApp, and MainProcess files. MainProcess also spawns the AppServer and UNISYS socket service.
* **PACKAGE** creates an installable stand-alone package.
* **CLEAN** removes the 'dist' directory
* **CLEAN:RUNTIME** removes the 'dist' directory and also any runtime data files
* **DEV:INSTALL** runs the necessary `npm ci` command on first-time use
* **DEV:INSTALL:CLEAN** removes the `node_modules` folder then runs DEV:INSTALL
* (opt) **DEBUG** invokes DEV with additional debugging support
* (opt) **TEST** runs tests (regimen to be defined)
