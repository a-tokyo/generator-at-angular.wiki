[![npm version](https://badge.fury.io/js/generator-at-angular.svg)](https://badge.fury.io/js/generator-at-angular) ![travis build](https://travis-ci.org/A-Tokyo/generator-at-angular.svg?branch=master) [![Coverage Status](https://coveralls.io/repos/github/A-Tokyo/generator-at-angular/badge.svg?branch=master)](https://coveralls.io/repos/github/A-Tokyo/generator-at-angular/badge.svg?branch=master)

Development Branch:

![travis build](https://travis-ci.org/A-Tokyo/generator-at-angular.svg?branch=development) [![Coverage Status](https://coveralls.io/repos/github/A-Tokyo/generator-at-angular/badge.svg?branch=development)](https://coveralls.io/repos/github/A-Tokyo/generator-at-angular/badge.svg?branch=development)

## Features in next release:


## Core Enhancements in next release:


## Migrations for next release:


## Features TODO:
- Add --remove flag in sub-generators to remove a directive
- Make Docs Dynamic

## Features for Later:
- Upgrade webpack (2.2.0 still causes problems like the ones higher than the curr version)

## Known bugs
  > * **Problem:** Webpack2 unable to import function with only export default value.

  >   **Workaround**: Use ```import * as variable from 'package' ``` instead of ```import variable from 'package' ```

  <hr/>

  > * **Problem:** Webpack2 lastest build of today JAN 24 2017 2.2.0 throws an error and crashes while starting the server.

  >   **Workaround**: Fixed Webpack version to: 2.1.0-beta.25 and Webpack-dev-server to "2.1.0-beta.7" until the build is stable.