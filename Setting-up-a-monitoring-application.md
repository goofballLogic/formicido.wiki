Here's a quick and dirty guide to configuring and running a Formicido monitor in configuration mode.

```bash
mkdir monitor
cd monitor
mkdir data
npm init
npm install --save formicido
vim index.js
```
Note that the last step can also be completed with an editor like emacs although your productivity may suffer.

Populate your index.js with:

index.js:
```javascript
const formicido = require( "formicido" );
const config = {

    port: 8888,
    repo: { root: __dirname + "/data" }

};
formicido( config ).then( () =>

    console.log( `Configuration fixture is running at: http://localhost:${config.port}` )

);
```

To run the configuration app:

```bash
npm start launch --port 8888 --repo ./data

Running { port: 8888,
  repo: { root: '/home/goofballLogic/src/my-project/monitor/data' } }
Configuration fixture is running at: http://localhost:8888

```