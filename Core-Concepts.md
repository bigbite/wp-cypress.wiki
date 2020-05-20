Automated tests tend to consist of four steps: setup, exercise, verification and teardown.

## Step One: Setup

In the first step, setup, we create the data and environment that the test needs in order run. WP Cypress handles creating an environment but we also might need to perform additional set up before specific tests or populate the database with test data. In WP Cypress we can handle this using Seeds.

Seeds execute PHP in the running container allowing you to perform any required logic you need to set up your environment. Alongside this there are some helpful tools to generate dummy data for testing.

Seeds are used for two things:

- Populate the database with data.
- Perform any set up that is required before a test suite.

In the `cypress` directory a new directory should be installed called `seeds`. By default there will already be one Seed; `Init`. As its name suggests, this will be ran when the container is initialised and each time the environment is reset between tests which makes it a good candidate perform any set up that is required for all tests.

For individual test suites you may wish to add more seeds, any file in the `seeds` directory is auto-loaded to be executed at a later date. To execute a seed you have create use the seed command `cy.seed('SeedName')`.

> **Tip!** A good place to execute a seed could be in a cypress hook. [Learn More](https://docs.cypress.io/guides/core-concepts/writing-and-organizing-tests.html#Hooks)

### Example Seed

###### /cypress/seeds/MySeeder.php
```php
<?php

use \WP_Cypress\Seeder\Seeder;

class MySeeder extends Seeder {
    public function run() {
        $title = $this->faker->sentence();

        $this->generate->posts( [
            'post_title' => $title,
            'import_id'  => 10,
         ], 1 );

        $this->generate->comments( [
            'comment_post_ID' => 20,
        ], 10 );
    }
}
```
> **Important!** The file's name must match the name of the class.

For more information on `\WP_Cypress\Seeder` see the [API documentation](https://github.com/bigbite/wp-cypress/wiki/API#Seeder).

## Step Two: Exercise

In the second step, exercise, we walk through the steps that are necessary to get the application into the state we’re interested in. Cypress provides helpful commands to help get the application into the desired state. On top of this, WP Cypress provides additional commands that may prove useful within the context of a WordPress application. For example, if you wish to test functionality within the WordPress editor you may find the `editPost` command useful to visit a specific posts edit page:

```javascript
describe('Visit a post', () => {
  before(() => {
    cy.editPost(1);
  });
});
```

For a list of available commands provided by WP Cypress, please refer to the [API documentation](https://github.com/bigbite/wp-cypress/wiki/API#Commands).

## Step Three: Assertion

In the third step, assertion, we ask, “Did the code do the thing it was expected to do?”. Cypress bundles the Chai assertion library bringing you many assertions to help you verify that your application is behaving the way you'd expect. To see what assertions are available please visit the [Cypress documentation](https://docs.cypress.io/guides/references/assertions.html#Chai)

## Step Four: Teardown

Finally, in teardown, we put the application back the way we found it before running any more tests. In WP Cypress this is handled before each describe block so you don't have to worry about it. This process consists of:

1. Ensuring the correct version[s] of WordPress are running for the current block of tests.
2. Re-setting the database.
3. Re-installing WordPress.
4. Re-activating the relevant themes and plugins.
5. Re-running the `Init` seed.
