As distributed to researchers in the field, the MEME tool is a single executable application. This is an Electron app, which is essentially an HTML/Javascript web application bundled with NodeJS and Chromium. This guide describes the high-level organization of the application and how to contribute to it. 

Under the hood, MEME uses HTML/Javascript in **three distinct programming contexts** that share the same developer tools. The three parts are:

1. MEME **Server** (an Electron desktop app) - The clickable desktop app that displays an informational window about how to connect to the MEME Web App through a web browser. 
2. MEME **Web Apps** (multiple Chrome web browser app instances) - These are web apps served to multiple web browsers. They are seved by the MEME Desktop App, which has a built-in web server.
3. MEME **development scripts** (NodeJS command line apps) - These are javascript files that are executed on the command line through NodeJS. They can also be executed programmatically from the Electron Desktop App. 

It is easy to confuse one environment for another. For most developers, you will primarily be working on the second class of MEME code, which is our web application framework. 

## Proposed Development Modes

#### Web App Develop

The developer workflow is similar to past projects like NetCreate and PLAE, using command line tools to:

* compile the web applications and serve from an internal web server
* provide web app services through the UNISYS (now called UR) system interface
* watch for changes to web application source code, and automatically refresh client browsers

Tool Chain: 

* npm script spawns `webpack-dev-server` to deliver web applications with livereload
* npm script also spawns `URNET` system so web applications can access its features
* no Electron app


```
webpack-dev-server 
  --hot 
  --host 0.0.0.0 
  --config=./webpack.dev.config.js 
  --mode development

options.devServer {
  contentBase: path.resolve(__dirname,'dist'),
  stats: {
    colors: true, chunks: true, children: false
  },
  before() {
    spawn(
      'electron',
      ['.'], 
      { shell:true, env:process.env, stdio:'inherit' }
    )
    .on('close',code=> process.exit(0);
    .on('error'), error => console.error(error))
  }
}

```


#### Electron Develop

Tool Chain:

* npm script spawns Electron app
* npm script also spawns `URNET`
* Electron app can connect to URNET's API programmatically
* Electron app delivers *PRE-BUILT* web app (no live reload of this source)
* Changes to the Electron app source DO cause reload of the Electron app itself

#### Electron Standalone Develop

Tool Chain:

* npm script packages the entire set of distribution files into a single runtime
* Electron app provides debug and logging tools
* all debug code in webapp and electron app is still available for debugging; it's not a true "production" release.
* installer is produced, and reports back to some kind of installation server




