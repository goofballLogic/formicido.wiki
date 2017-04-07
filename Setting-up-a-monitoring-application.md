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

***

![](https://github.com/goofballLogic/formicido/raw/assets/yes.png)

Now you're ready to run the configuration app, either as a plain node script:
```bash
node . launch --port 8888 --repo ./data
```

or using npm:
```bash
npm start launch -- --port 8888 --repo ./data
```

Running { port: 8888,
  repo: { root: '/home/goofballLogic/src/my-project/monitor/data' } }
Configuration fixture is running at: http://localhost:8888

```