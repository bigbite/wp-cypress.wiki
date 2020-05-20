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