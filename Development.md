The primary development environment for Formicido is the Cloud9 online IDE: https://ide.c9.io. Development should be possible in any node.js environment, although please note the environment variables inspected in `config.js`

## Tests
All tests run through browserstack using webdriver.io. If you want to use something else, you'll need to reconfigure the hooks: https://github.com/goofballLogic/formicido/blob/master/features/support/hooks.js.

Browserstack have given formicido free (open-source) credentials to use for development, so if you want those contact me directly via my gmail account _tinycode2_.

## env.sh
Some of the run-scripts in the package.json file will attempt to execute a shell script named `env.sh`. This shouldn't be checked in to github as it is designed to hold your credentials, in addition to initialising the execution environment.

An example env.sh follows:

```bash
export BROWSERSTACK_ACCESS_KEY=" . . . "
export BROWSERSTACK_USERNAME=" . . . "
. $NVM_DIR/nvm.sh
nvm use 6.4
mkdir -p ./data
```
