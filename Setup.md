## Create a new project

* [Create a new Rails application](https://github.com/rails/webpacker#installation) with Webpacker added to it and [install PatternFly](https://www.patternfly.org/get-started/setup/).
  * `yarn add patternfly`

## Setting up PatternFly

> I found some issues with the [Vertical Navigation](https://www.patternfly.org/pattern-library/navigation/vertical-navigation/) which doesn't seem to work with [Turbolinks](https://github.com/turbolinks/turbolinks). For now I just disabled Turbolink.

The [PatternFly quickstart](https://github.com/patternfly/patternfly/blob/master/QUICKSTART.md#consuming-patternfly-sass) assumes setting up is quite easy, but I had to make some extra steps.

Importing the main PatternFly Sass file doesn't work. I think this is caused by imports in the main PatternFly file itself and is referencing files that cannot be found. Instead we create our own and luckily we can copy/paste most of the main PatternFly Sass file for this.

### Add the required directories to to the search path

* Create [`config/webpack/patternfly.js`](https://github.com/bazzel/patternfly-rails/blob/master/config/webpack/patternfly.js).

* Edit `config/webpack/environment.js` and put the following code above `module.exports = environment`:

```
// config/webpack/environment.js
//
const patternflyConfig = require('./patternfly')
environment.config.merge(patternflyConfig);
```

## Create and add the stylesheet

* Create [`app/javascript/packs/styles.scss`](https://github.com/bazzel/patternfly-rails/blob/master/app/javascript/packs/styles.scss):

```
# app/views/layouts/application.html.erb
...
<head>
  ...
  <%= stylesheet_pack_tag 'styles', 'data-turbolinks-track': 'reload' %>
  ...
</head>
...
```
* Create `app/javascript/styles/application.scss`
* Adjust the paths to the fonts and images folders by adding the following variables:

```
// app/javascript/styles/application.scss
$font-path:      "~patternfly/dist/fonts/";
$icon-font-path: $font-path;
$img-path:       "~patternfly/dist/img/";
```

* Copy the content of `node_modules/patternfly/dist/sass/_patternfly.scss` and edit *all* `@import`'s by adding a `~` (tilde) to the paths. You also need to edit the import for font-awesome by adding an underscore to it (why?).

Your file should look like this:

```
// app/javascript/styles/application.scss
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
> For most of my project I kinda organize my stylesheets using [SMACSS](https://smacss.com). This is not required, so you can choose the structure you want. However, I do advice to split up your SCSS-files to keep them more organized.

* I had to make one more adjustment to avoid an error when starting the webpack-dev-server by removing `postcss-cssnext` from `.postcssrc.yml` (which is hidden in the root of your Rails project):

```
# .postcssrc.yml
plugins:
  postcss-import: {}
```

You should now be able to start the webpack dev server without errors:

```
$ bin/webpack-dev-server
```

## Adding scripts

* Edit [`app/assets/javascripts/application.js`](https://github.com/bazzel/patternfly-rails/blob/master/app/assets/javascripts/application.js)

* Add the `application.js` to the head section in your layout file:

```
# app/views/layouts/application.html.erb
...
<head>
  ...
  <%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
  ...
</head>
...
```

## You're good to go!

That's 'all' you have to do to setup PatternFly. You can now start up your Rails server or [[scaffold a resource|Scaffold-a-resource]] to see PatternFly at work.