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
| package               | Integer ref. Package.id | The package to which the food belongs.
| type                  | Integer default 0       | Food = 0, Recipe = 1.
| name                  | Text default 'Unnamed'  | Food name. Should be short (e.g. <30 chars). Length not enforced.
| recipe_servings       | Integer default 1       | Number of servings made by sum of all ingredients.
| reference_serving_mg  | Integer                 | Serving, in mg, for which nutritional information is specified.
| kcal                  | Integer                 | Kilocalories (Calories) per serving.
| carb_mg               | Integer                 | Carbohydrates, in mg, per serving.
| fat_mg                | Integer                 | Fat, in mg, per serving.
| protein_mg            | Integer                 | Protein, in mg, per serving.
| last_used             | Integer default 0       | Time (in seconds) since Epoch of last creation of a Record referencing this food directly (not as an Ingredient).

**Recipes** are Foods made up of zero or more Ingredients.

### Unit

### Ingredient

### Record

### BodyMass