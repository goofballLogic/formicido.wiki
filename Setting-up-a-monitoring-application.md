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

Edit index.js to read:
```javascript
require( "formicido" );
```

<br />

***

<br />

Now you're ready to run the configuration app, either as a plain node script:
```bash
node . launch --port 8888 --repo ./data --origin http://localhost:8888
```

or using npm:
```bash
npm start launch -- --port 8888 --repo ./data --origin http://localhost:8888

Running { port: '8888',
  host: '0.0.0.0',
  origin: 'http://localhost:8888',
  repo: './data' }
Configuration fixture is running at: http://localhost:8888

```