## Cypress configuration

Configuration options are added to the [cypress configuration](https://docs.cypress.io/guides/references/configuration.html#Options) in `cypress.json`

Name |  Description | Example | Type(s)
--- | --- | --- | ---
version | The version(s) of WordPress to run tests. | `["5.3.2, "5.4"]` | `Array`, `String`
timezone | The timezone of the WordPress install. | `"Europe/London"` | `String`
plugins | Relative path(s) to a plugin file or directory, supports globbing. | `["./plugins/*"]` | `Array`
themes | Relative path(s) to a theme directory, supports globbing. The first theme in the array will be activated. | `["./"]` | `Array`
config | Config variables added to `wp-config.php` | `{ "WP_DEBUG": false }` | `Object`

## Additional Configuration

When testing plugins and themes, there may be additional configuration and set up that is required to test certain requirements or features. A common solution to this is to create a plugin that handles this and ensure it is installed by adding it to the plugins configuration array.

