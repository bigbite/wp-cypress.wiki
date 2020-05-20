> **WP Cypress is in active development, the API may be unstable until `v1.0`. Where possible, we will try to maintain backwards compatibility.**

## Requirements

WP Cypress is an npm package that is designed to be installed on a per project basis. Before installing, ensure you have the following installed on your machine:

- Node
- Yarn
- Docker
- Composer

## Installation

1. Install cypress

```sh
yarn add cypress --dev
```
2. Initialize cypress

```sh
yarn run cypress open
```

3. Install WP Cypress

```sh
yarn add @bigbite/wp-cypress --dev

```
4. Add the support file to `/cypress/support/index.js` 

```javascript
import '@bigbite/wp-cypress/lib/cypress-support';
```

5. Add the plugin to `/cypress/plugin/index.js`. It is important the default cypress plugin function is `async` and it returns the value of `wpCypressPlugin`.

```javascript
const wpCypressPlugin = require('@bigbite/wp-cypress/lib/cypress-plugin');

module.exports = async (on, config) => {
  return wpCypressPlugin(on, config);
}
```

6. Update `/cypress.json` with your configuration.

```json
{
  "pageLoadTimeout": 30000,
  "wp": {
    "version": ["5.3.2", "5.4"],
    "timezone": "Europe/London",
    "plugins": [
      "./"
    ],
    "themes": []
  }
}

```

