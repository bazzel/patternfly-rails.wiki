## Create a new project

* [Create a new Rails application](https://github.com/rails/webpacker#installation) with Webpacker added to it and [install PatternFly](https://www.patternfly.org/get-started/setup/).
  * `yarn add patternfly --dev`

## Setting up PatternFly

The [PatternFly quickstart](https://github.com/patternfly/patternfly/blob/master/QUICKSTART.md#consuming-patternfly-sass) assumes setting up is quite easy, but I had to make some extra steps.

Importing the main PatternFly Sass file doesn't work. I think this is caused by imports in the main PatternFly file itself and is referencing files that cannot be found. Instead we create our own and luckily we can copy/paste most of the main PatternFly Sass file for this.

### Add the required directories to to the search path

* Create `config/webpack/patternfly.js` and add the following code:

```
// config/webpack/patternfly.js
//
// Check if these are match the directories in node_modules:
const paths = [
  'patternfly/dist/sass',
  'bootstrap-sass/assets/stylesheets',
  'font-awesome-sass/assets/stylesheets'
];

const resolvedModules = paths.map((path) => `node_modules/${path}`);

module.exports = {
  resolve: {
    modules: resolvedModules
  }
};
```
* Edit `config/webpack/environment.js` and put the following code above `module.exports = environment`:

```
// config/webpack/environment.js
//
const patternflyConfig = require('./patternfly')
environment.config.merge(patternflyConfig);
```

## Copy assets

We need to copy the fonts and images that are used by PatternFly to the public folder to avoid errors and/or 404's.

```
$ cp -r node_modules/patternfly/dist/fonts public
$ cp -r node_modules/patternfly/dist/img public
```

## Create and add the stylesheet

* Create `app/javascript/packs/patternfly.scss`
* Adjust the paths to the fonts and images folders by adding the following variables:

```
/* app/javascript/packs/patternfly.scss */
$font-path:      "/fonts/";
$icon-font-path: $font-path;
$img-path:       "/img/";
```

* Copy the content of `node_modules/patternfly/dist/sass/_patternfly.scss` and edit *all* `@import`s by adding a `~` (tilde) to the paths. You also need to edit the import for font-awesome by adding an underscore to it(why?).

Your file should look like this:

```
/* app/javascript/packs/patternfly.scss */
$font-path:      "/fonts/";
$icon-font-path: $font-path;
$img-path:       "/img/";

/* PatternFly */

// Patternfly variables
@import '~patternfly/variables';

// Bootstrap Core variables and mixins
@import "~bootstrap/variables";
@import "~bootstrap/mixins";

...

// Font Awesome
@import '~_font-awesome';

...
```

