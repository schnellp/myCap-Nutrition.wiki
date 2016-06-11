## Tables

| Table      | Depends On          |
|------------|---------------------|
| Package    |                     |
| Food       | Package             |
| Unit       | Food                |
| Ingredient | Food, Unit          |
| Record     | Food, Unit          |
| BodyMass   |                     |

### Package

| Column      | Type                    | Description
|-------------|-------------------------|-------------------
| id          | Integer primary key     | Unique identifier.
| active      | Integer default 1       | Visible in standard queries.
| name        | Text default 'Untitled' | Package name. Should be short (e.g. <30 chars). Length not enforced.
| description | Text                    | Package description. May be longer (e.g. ~140 chars). Length not enforced.

### Food

| Column                | Type                    | Description
|-----------------------|-------------------------|-------------------
| id                    | Integer Primary Key     | Unique identifier.
| active                | Integer default 1       | Visible in standard queries.
| package               | Integer ref Package.id  | The package to which the food belongs.
| type                  | Integer default 0       | Food = 0, Recipe = 1.
| name                  | Text default 'Unnamed'  | Food name. Should be short (e.g. <30 chars). Length not enforced.
| notes                 | Text                    | Not used.
| recipe_servings       | Integer default 1       | Number of servings made by sum of all ingredients.
| reference_serving_mg  | Integer                 | Serving, in mg, for which nutritional information is specified.
| kcal                  | Integer                 | Kilocalories (Calories) per serving.
| carb_mg               | Integer                 | Carbohydrates, in mg, per serving.
| fat_mg                | Integer                 | Fat, in mg, per serving.
| protein_mg            | Integer                 | Protein, in mg, per serving.
| last_used             | Integer default 0       | Time (in seconds) since Epoch of last creation of a Record referencing this food directly (not as an Ingredient).

**Recipes** are Foods made up of zero or more Ingredients.

### Unit

| Column                | Type                    | Description
|-----------------------|-------------------------|-------------------
| id                    | Integer Primary Key     | Unique identifier.
| active                | Integer default 1       | Visible in standard queries.
| food_id               | Integer ref Food.id     | Food which the unit describes.
| name                  | Text default 'Unnamed'  | Unit name. Should be short (e.g. <30 chars). Length not enforced.
| amount_mg             | Integer                 | Mass, in mg, of one unit of food.

### Ingredient

| Column                | Type                    | Description
|-----------------------|-------------------------|-------------------
| id                    | Integer Primary Key     | Unique identifier.
| active                | Integer default 1       | Visible in standard queries.
| recipe_id             | Integer ref Food.id     | Recipe of which this ingredient is a part.
| food_id               | Integer ref Food.id     | Food which comprises this ingredient.
| unit_id               | Integer ref Unit.id     | Unit in which the amount of food in this ingredient is specified.
| quantity_cents        | Integer                 | Amount, in specified units, of the specified food comprising this ingredient.

### Record

| Column                | Type                    | Description
|-----------------------|-------------------------|-------------------
| id                    | Integer Primary Key     | Unique identifier.
| active                | Integer default 1       | Visible in standard queries.
| date                  | Text                    | Date, in yyyy-MM-dd format, of this record.
| time                  | Text                    | Not used.
| food_id               | Integer ref Food.id     | Food consumed for this record.
| unit_id               | Integer ref Unit.id     | Unit of food.
| quantity_cents        | Integer                 | Amount, in hundredths of specified unit, of food consumed.

### BodyMass (not used)

| Column                | Type                    | Description
|-----------------------|-------------------------|-------------------
| id                    | Integer Primary Key     | Unique identifier.
| active                | Integer default 1       | Visible in standard queries.
| date                  | Text                    | Date, in yyyy-MM-dd format, of this record.
| time                  | Text                    | Not used.
| mass_g                | Integer                 | Bodyweight, in g.
