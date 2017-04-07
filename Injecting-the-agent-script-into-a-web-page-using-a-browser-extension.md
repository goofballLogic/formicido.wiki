For this walk-through, I am using the following two utilities:

1. local-ssl-proxy: https://github.com/cameronhunter/local-ssl-proxy
2. Tampermonkey chrome extension: https://tampermonkey.net/

### local-ssl-proxy
Although I am running my Formicido monitor over http on the default port: http://localhost:8888, the site into which I am injecting the agent is running https (https://www.w3schools.com). In order to avoid mixed-content errors, I need to proxy my localhost http traffic through an SSL proxy. I've opted to use https://github.com/cameronhunter/local-ssl-proxy for a zero-configuration approach:

```bash
$ local-ssl-proxy --target 8888
```

### Tampermonkey
Tampermonkey runs a script against any URL you configure. Here's an example of the script I'm using:

```javascript

// ==UserScript==
// @name         New Userscript
// @namespace    http://tampermonkey.net/
// @version      0.1
// @description  try to take over the world!
// @author       You
// @match        https://www.w3schools.com/*
// @grant        none
// ==/UserScript==

(function() {
     
    var scriptElement = document.createElement( "script" );
    scriptElement.type = "text/javascript";
    scriptElement.src = "https://localhost:9001/agent";
    document.body.appendChild( scriptElement );
    
})();
```

Having configured these two utilities, when I load https://www.w3schools.com/html/default.asp in its own browser tab, I now find the following HTML snippet in the BODY of the page:

```html
<script type="text/javascript" src="https://localhost:9001/agent"></script>
```

To test that the script has loaded correctly, I run the following code from the developer console:

```javascript
window.postMessage({}, "*");
```

and I note that the developer console reports:
```HTML
Agent received >MessageEvent {isTrusted: true, data: Object, origin: "https://www.w3schools.com", lastEventId: "", source: Window...} https://www.w3schools.com https://localhost:9001
```

From this I see that the agent is receiving messages posted, that it is inpsecting their origin "https://www.w3schools.com" and comparing it with the origin it will accept "https://localhost:9001"

This means that the agent is working.



