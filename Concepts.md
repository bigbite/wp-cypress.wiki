## Seeds

Seeds execute PHP in the running container allowing you to perform any required logic you need to set up your environment. Alongside this there are some helpful tools to generate dummy data for testing.

Seeds can be used for two main things:

- Populate the database with data.
- Perform any set up that is required before a test suite.

In the `cypress` directory a new directory should be installed called `seeds`. By default there will already be one Seed, `Init`. As its name suggests, this will be ran when the container is initialised and each time the environment is reset between tests which makes it a good candidate perform any set up that is required for all tests.

For individual test suites you may wish to add more seeds, any file in the `seeds` directory is autoloaded to be executed at a later date. To execute a seed you have create use the seed command `cy.seed('SeedName')`.

> **Tip!** A good place to execute a seed could be in a cypress hook. [Learn More](https://docs.cypress.io/guides/core-concepts/writing-and-organizing-tests.html#Hooks)

## Example

**/wp-cypress/seeds/MySeeder.php**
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