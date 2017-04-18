## Your script, configured

Once your script is created, you should be able to view it in your configured data folder. By default, the script is assigned an awkward, but unique identifier as its `id` and filename. You might want to rename the script (and possibly its paths) in order to find them more easily in the future

See here for an example of how to do this: https://github.com/goofballLogic/formicido/wiki/Renaming-a-script-and-its-paths.html

For the rest of the walk-through we are assuming that you have renamed your script "my-first-script".

## Run the script in headless mode

To run your script in headless mode you can do:

```bash
npm start -- run --repo ./data --diagnostics ./data my-first-script
```

or

```bash
node . run --repo ./data --diagnostics ./data my-first-script
```