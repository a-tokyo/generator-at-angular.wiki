# Generator-at-angular


## Versions and migration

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

## Known bugs:
  > * **Problem:** Webpack2 unable to import function with only export default value.

  >   **Workaround**: Use ```import * as variable from 'package' ``` instead of ```import variable from 'package' ```
  > * **Problem:** Webpack2 lastest build of today DEC 5 2016 throws an error while starting the server.

  >   **Workaround**: Fixed Webpack version to: 2.1.0-beta.25 and Webpack-dev-server to "2.1.0-beta.7" until the build is stable.