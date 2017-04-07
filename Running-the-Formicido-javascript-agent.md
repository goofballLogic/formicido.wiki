There are two ways you may consider to run the agent within your application. The simplest way may be to add the following SCRIPT element to the HEAD of your web-site:
```html
<!-- The design-time agent for Formicido -->
<SCRIPT src="http://localhost:8888/agent"></SCRIPT>
```

However, this approach pre-supposes that you have the ability to modify your code in a way which doesn't compromise your production deployment.

Another way to accomplish the same effect is to inject this script using a browser extension such as Tampermonkey. This process is explained here: https://github.com/goofballLogic/formicido/wiki/Injecting-the-agent-script-into-a-web-page-using-a-browser-extension
