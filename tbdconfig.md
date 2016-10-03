# TBDCONFIG FILE

## Notes
This file is required for all TBD recipes, or they will be ignored!

## What it does
The config file is what tells TBD what to do when installing your gulpfile.

Also used when displaying your recipe on TBD (If *public-namespace*).

## Commands
- public-namespace
    - If the recipe should be able to be found without the "@username" surname.
    - Useful for private recipes.
    - Does not hide your recipe, simply makes it not appear on TBD, and allows
      you to use names which already exist in the public namespace.
    - Defaults to true if empty.
    - This will not affect the functionality of your recipe.
- commands
    - All commands that can be called in the recipe.
    - Object notation: {'command': 'Short Description'}
    - These are not all tasks, only what the user SHOULD call when necessary.
    - Not required, but recommended for multi-purpose files.
    - This will not affect the functionality of your recipe.
- version
    - Used to determine when a new version should be downloaded when checking.
    - Does not update automatically!
    - This will affect the functionality of your recipe.
- last-updated
    - When a recipe was last pushed to github.
    - This will not affect the functionality of your recipe.
- display-developer
    - Your github username.
    - Used to allow you to be linked with your work when downloaded.
    - This is required for all recipes.
    - This will not affect the functionality of your recipe.
- display-name
    - The name of your recipe.
    - This is required for all recipes.
    - No recipes can have the same name, if the same name is found, TBD will check
      first commit date and pick the oldest recipe.
    - This will not affect the functionality of your recipe.
- description
    - The description of what your recipe does.
    - Keep it short and sweet.
    - This is required for all recipes.
    - This will not affect the functionality of your recipe.
- requirements-local
    - The local npm modules that are required for your recipe to run.
    - All recipes are assumed to be the newest version.
    - This will affect the functionality of your recipe.
- requirements-global
    - The global npm modules that are required for your recipe to run.
    - All recipes are assumed to be the newest version.
    - This will affect the functionality of your recipe.

## Example

    recipe.exports = {
      display-name: 'My Epic Gulpfile',
      display-developer: 'somebody',
      description: 'This is everything my incredible gulp file does. Which is everything!',
      version: '1.3.2',
      last-updated: '05-05-16',
      commands: {
        'publish': 'Uglify and concat all files, and prepare for deploy',
        'clean': 'Lint and organize JS files',
        'coffee': 'Run normal, but with coffee compilation'
      },
      requirements-local: [
        gulp-sass,
        gulp-uglify,
        gulp-util
      ],
      requirements-global: [
        gulp,
        browserify
      ]
    }