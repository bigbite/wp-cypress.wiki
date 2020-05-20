## Commands

Command | Description | Params | Example
--- | --- | --- | ---
wp | Execute the WP CLI | Command `[String]` | `cy.wp('cli version')`
seed | Execute the WP CLI | Seed Name `[String]` | `cy.seed('MySeeder')`
installTheme | Install a theme | Theme Name `[String]` |`cy.installTheme('my-theme')`
activateTheme | Activate a theme | Theme Name `[String]` |`cy.activateTheme('my-theme')`
installPlugin | Install a plugin | Plugin Name `[String]` |`cy.installPlugin('my-plugin')`
activatePlugin | Activate a plugin | Plugin Name `[String]` |`cy.activatePlugin('my-plugin')`
deactivatePlugin | De-activate a plugin | Plugin Name `[String]` |`cy.deactivatePlugin('my-plugin')`
visitAdmin | Visit the WordPress admin panel | None | `cy.visitAdmin()`
editPost | Visit the a post's edit page | Post ID `[Number]` | `cy.editPost(1)`
saveCurrentPost | If on a post's edit page, save the post | None | `cy.saveCurrentPost()`
setSelection | If a text input is active, set the selection. | Text to Select `[String]` | `cy.get('.editable-element').click().setSelection('selection')`

## Seeder

### Namespace

`\WP_Cypress\Seeder`

---

### abstract class Seeder implements [SeederInterface](#interface-seederinterface)

#### Traits

Trait | Description
--- | ---
[Date](#trait-date) | Shared helper methods for dates

#### Properties

Property |  Description
--- | ---
protected $generate | Reference to a [Generator](#class-generator) instance
protected $faker | Reference to a Faker\Generator instance, see [Faker docs](https://github.com/fzaninotto/Faker#create-fake-data)

#### Methods

Method |  Description | Return | From
--- | --- | --- | ---
now() | Get the current date in `Y-m-d H:i:s` format | string  | [Date](#trait-date)

---
### interface SeederInterface

#### Methods

Method |  Description | Return
--- | --- | ---
run() | Executes when seeded | void

---

### trait Date 

#### Methods

Method |  Description | Return
--- | --- | ---
now() | Get the current date in `Y-m-d H:i:s` format | string

---
### class Generator

#### Methods

Method |  Description | Return
--- | --- | ---
posts( array $properties, number $count ) | Generate posts with dummy data | void
comments( array $properties, number $count ) | Generate comments with dummy data | void