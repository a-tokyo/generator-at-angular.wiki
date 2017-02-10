[![npm version](https://badge.fury.io/js/generator-at-angular.svg)](https://badge.fury.io/js/generator-at-angular) ![travis build](https://travis-ci.org/A-Tokyo/generator-at-angular.svg?branch=master) [![Coverage Status](https://coveralls.io/repos/github/A-Tokyo/generator-at-angular/badge.svg?branch=master)](https://coveralls.io/repos/github/A-Tokyo/generator-at-angular/badge.svg?branch=master)

### V 0.4.1
- Features:
  - Fix directive html import spelling bug
  - docs.json is now using 2 space indentation to ease git merging

### V 0.4.0
- Features:
  - Add Remove feature that removes any generated item along with its links and docs.
  - Update Docs feature to use JSON
  - Docs now has it's own server

- Migration:
  - Update the docs script in `package.json` to:
    ```
    "docs": "node_modules/node-static/bin/cli.js ./docs -i docs.html -p 8081"
    ```
  - Run `npm install --save node-static`
  - In your `docs.js` file extract the docs var and write in a json file called docs.json
  - Copy the new docs files from the repo and overwrite your old ones, and paste the docs.json you just created.

###### et Voila


### V 0.3.3
- Core Enhancements:
  - Optimized generator flow


### V 0.3.3
- Features:
  - Enhance --dreidev option templates

### V 0.3.2
- Features:
  - add --d alias for --default
  - enhance --dreidev option

### V 0.3.1
- Features:
  - Removed some unused dependancies

### V 0.3.0
- Features:
  - Add --default option to create an app with the defaults
  - Add --dreidev option for DREIDEV to create their applications easily with one line

### V 0.2.9
- Features:
  - Add support for multiple nesting (more than twice) i.e: comp1/comp2/comp3/comp4/directive 
  - Enhance core directive templates to be imported in `core.module.js` not called
  - Enhance service directive templates to be imported in `core.module.js` not called
  - Enhance directive testing templates, service is now added to module using `module.factory(..)`
  - Enhance service testing templates, service is now added to module using `module.factory(..)`
  - Unified comment markers
  - Docs script now tries to open in chrome then falls back to default browse
  - Docs script add linux `xdg-open` command
  - Add `.editorconfig` file to define and maintain consistent coding styles between different editors and IDEs
  - Activated copy-webpack-plugin in `config/global.js`
  - Add a check not to document duplicates (since theyre supposed to be documented)
  - `config/global.js`, `webpack.config.js`, `karma.conf.js` were updated to use const and let instead of var and using strict to support older versions like node 4 and 5.

- Core Enhancements:
  - Unified Markers
  - Make use of es6 to enhance flow and ensure data integrity

- Migration:
  - In your `core.module.js` add the following lines: (p.s: other comment lines in this file are no longer needed)
    ```
    // Add directive imports above

    // Add service imports above

    // Add directive to module above

    // Add service to module above
    ```

  - Update the docs script in `package.json` to:
    ```
    "docs": "open -a \"Google Chrome\" docs/docs.html || open docs/docs.html || xdg-open docs/docs.html",
    ```
  - In `index.routes.js` add the following lines: (p.s: other comment lines in this file are no longer needed)
    ```
    // Add new routes above

    // Add new states above
    ```


### V 0.2.8

- Features:
  - enhance docs
  - fix nested service name bug when dashes are used

- Migration:
NONE

### V 0.2.7

- Features:
  - Add auto-generated documentation feature
  - enhanced testing templates
  - enhanced performance

- Migration:
  - In your index.components.js
    - change the line: `/* Add New COMPONENTS Above */` to `// Add new components above`
  - copy the folder `generators/app/_docs` to your root directory as `docs`
  - In your package.json file add the script: `"docs": "open docs/docs.html",`

### V 0.2.6
- Features:
  - enhanced testing templates
  - add test script to run tests once (to be used by CI)
  - add tests script to run tests in `watch` mode
  - removed 'use strict';
- Migration:
  - update your package.json scripts with the following scripts:
  ```
  "test": "karma start --log-level debug --single-run",
  "tests": "karma start --log-level debug"
  ```

### V 0.2.5
- Features:
  - Added test configurations
  - Added simple test templates
  - Add copy webpack plugin to copy static files to the server
  - Updated packages

- Migration:
  - Update your package dependancies with the following:<br>
  ```
  "angular-mocks": "^1.6.1",
  "copy-webpack-plugin": "^4.0.1",
  "jasmine": "^2.2.1",
  "jasmine-core": "^2.2.0",
  "karma": "^0.13.2",
  "karma-jasmine": "^0.3.5",
  "karma-phantomjs2-launcher": "^0.5.0",
  "karma-webpack": "^1.6.0"
  ```
  - Copy the following files to your already generated app:<br>
  `src/webpack/global.js`,
  `karma.config.js`,
  `test-context.js`
