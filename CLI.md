## CLI

Once installed, WP Cypress is executable from `./node_modules/.bin`. The available commands are now available to run in your project root directory:

Name |  Description | Example
--- | --- | ---
start | Start a test environment | `yarn run wp-cypress start`
stop | Stop the current test environment | `yarn run wp-cypress stop`
wp | Execute the WordPress CLI in the running container | `yarn run wp-cypress wp "cli version"`

> Stuck? Try running `yarn run wp-cypress --help`

Once installed and configured. Start a test environment by running `yarn run wp-cypress start` in your project root directory. This may take a while as it builds and starts a new docker container. However, you only need to run this once. This commands also acts as a restart, firstly removing any containers and volumes before starting the docker container.

Once it is running there is no need to re-start it every time you run cypress. WP Cypress will handle resetting the environment between each suite of integration tests.
