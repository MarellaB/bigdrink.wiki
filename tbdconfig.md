# TBDCONFIG FILE

## Notes
This file is required for all TBD modules, or they will be ignored!

## What it does
The config file is what tells TBD what to do when installing your gulpfile.

Also used when displaying your module on TBD.

## Commands
- run-before
    - If the install script should be run before or after the file is installed.
    - Defaults to false if empty.
    - This will affect the functionality of your module.
- runtime
    - What commands need to be executed for your module.
    - Ignored if empty
    - This will affect the functionality of your module.
- version
    - Used to determine when a new version should be downloaded when checking.
    - Does not update automatically!
    - This will affect the functionality of your module.
- last-updated
    - When a module was last pushed to github.
    - This will not affect the functionality of your module.
- display-developer
    - Your github username.
    - Used to allow you to be linked with your work when downloaded.
    - This is required for all modules.
    - This will not affect the functionality of your module.
- display-name
    - The name of your module.
    - This is required for all modules.
    - This will not affect the functionality of your module.
- description
    - The description of what your module does.
    - Keep it short and sweet.
    - This is required for all modules.
    - This will not affect the functionality of your module.
- requirements
    - The npm modules that are required for your module to run.
    - All modules are assumed to be the newest version.

## Example

    module.exports = {
      run-before: true,
      runtime: 'gulp init && gulp watch',
      version: '1.3.2',
      last-updated: '05-05-16',
      display-developer: 'somebody',
      display-name: 'My Epic Gulpfile',
      description: 'This is everything my incredible gulp file does. Which is everything!',
      requirements: [
        gulp-sass,
        gulp-uglify
      ]
    }