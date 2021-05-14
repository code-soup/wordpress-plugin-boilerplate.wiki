1. [About](#about)
2. [Features](#features)
3. [Requirements](#requirements)
4. [Installation instructions](#installation-instructions)
5. [Configuration options](#configuration-options)
    1. [Build commands](#build-commands)
    2. [Additional commands](#additional-commands)
6. [Project structure](#project-structure)
7. [Hooking up with $hooker](#hooking-up-with-hooker)
8. [SCSS](#scss)
    1. [Mixins](#mixins)
		1. [Font Size](#1-font-size)
		2. [Font Family](#2-font-family)
		3. [Input Placeholder](#3-input-placeholder)
		4. [Link Colors](#4-link-colors)
		5. [IE 10-11](#5-ie10-11)
    2. [Functions](#functions)
		1. [Color](#1-get-color)
		2. [Width](#2-span)
		3. [Gutter](#3-gutter)
9. [Using traits](#using-traits)
10. [Best practices](#best-practices)
11. [Image optimisation](#image-optimisation)
12. [SVG sprite example](#svg-sprite-example)
13. [Plugin constants](#plugin-constants)
14. [Fonts](#fonts)
15. [Swiper + Demo](#swiper--demo)
16. [Breakpoints](#breakpoints)


<br>
<br>
<br>
<br>

# About
This is simplified fork of [WordPress Plugin Boilerplate](https://github.com/DevinVinson/WordPress-Plugin-Boilerplate).
Includes a Webpack build script and webpack-dev-server for local development.
Integrates PHP namespacing and PSR-4 autoloader for better experience.

<br>
<br>
<br>

# Features
- PHP namespacing and PSR-4 autoloader
- Webpack
- Webpack dev server for live reloading
- ES6 with Babel for JavaScript
- ESLint
- Stylelint
- Sass / SCSS for stylesheets
- SVG Sprites

<br>
<br>
<br>

# Requirements
* [WordPress](https://wordpress.org/) >= 5.0
* [PHP](http://php.net/manual/en/install.php) >= 7.3
* [MySQL](https://www.mysql.com/) >= 5.0.0
* [Composer](https://getcomposer.org/download/)
* [Node.js](http://nodejs.org/) >= 12.6.x
* [Yarn](https://yarnpkg.com/en/docs/install)

<br>
<br>
<br>

# Installation instructions

1. Fork or clone repository in your local dir, eg:
```shell
~/wp-content/plugins/your-plugin-name/
```
Run `git clone git@github.com:code-soup/wordpress-plugin-boilerplate.git .` in that local dir via terminal.
All the following commands need to be run in this folder via terminal.

2. Remove template git repo & start fresh (one command at a time)\
`rm -rf .git`\
`git init`\
`git add .`\
`git commit -am 'init'`

3. Update `wppb` namespace in `composer.json`, `index.php`, `run.php` and `includes` folder files.

4. Update plugin details (PLUGIN_PREFIX, PLUGIN_NAME, PLUGIN_VERSION and PLUGIN_TEXT_DOMAIN) in `/includes/Utils.php`.

5. Update plugin details (Name, Description, etc..) in `index.php` file header.

6. Install PHP dependencies\
`composer install`

7. Install node packages\
`yarn`

8. Make a copy of `/src/config.js`, rename it to `/src/config-local.js` and update paths to your local environment.

9. Create initial build\
`yarn build`

10. Go to `wp-admin/plugins.php` and activate your plugin.

<br>
<br>
<br>

# Configuration options

This is done in config-local.js
* `entry` - setup root files of scripts and styles for frontend & backend
* `openBrowserOnWatch` — Open a browser tab with local devUrl on `yarn start` compile, set to `true` or `false`
* `showErrorsInBrowser` — Webpack errors will be shown on frontend if set to `true`, otherwise errors will only be shown in CLI
* `useSSLinDev` — If your site uses uses SSL (https) set this to `true`
* `publicPath` — file path to the plugin
* `devUrl` — `localhost` or custom domain name for local development
* `proxyUrl` — Set a URL to use on `yarn start`
* `proxyPort` — Set a port to use on `yarn start`
* `watch` — folders/files to include in live reload

## Build commands
* `yarn start` — Start your development process, this will compile and live reload your browser or inject css when possible while in development
* `yarn build` — Compile and optimize the files
* `yarn build:prod` — Compile and optimize assets for production (minify css/js and run image optimization)


### Additional commands
* `yarn clean` — Remove your `dist` folder
* `yarn reinit` — Remove your `dist` and `node_modules` folder and reinstall node dependencies
* `yarn lint` — Run ESLint/Stylelint against your source files and build scripts
* `yarn lint:scripts` — Run ESLint against your source files and build scripts
* `yarn lint:styles` — Run Stylelint against your source files

<br>
<br>
<br>



# Project structure
```
wppb
│
├── dist
│   ├── icons
│   ├── scripts
│   ├── sprite
│   └── styles
├── includes
│   ├── admin
│   │   ├── Admin.php
│   │   └── index.php
│   ├── frontend
│   │   ├── Frontend.php
│   │   └── index.php
│   ├── templates
│   │   └── index.php
│   ├── Activator.php
│   ├── Assets.php
│   ├── Deactivator.php
│   ├── I18n.php
│   ├── index.php
│   ├── Loader.php
│   ├── PluginInit.php
│   └── Utils.php
├── languages
│   └── plugin.pot
├── src
│   ├── config
│   ├── fonts
│   ├── icons
│   ├── images
│   ├── scripts
│   ├── styles
│   └── config.js
├── vendor
│   ├── composer
│   └── autoload.php
├── .editorconfig
├── .eslintrc
├── .gitignore
├── .estylelintrc.js
├── composer.json
├── index.php
├── LISCENCE.txt
├── package-lock.json
├── package.json
├── README.md
├── run.php
└── uninstall.php
```

<br>
<br>
<br>

# Hooking up with $hooker

<br>
<br>
<br>

# SCSS
Include scss files you want to use to styles root folder (/src/styles/), admin styles are included in admin.scss, and front-end files are included in main.scss.

Predefined plugin style values can be found in the /src/styles/_utils/_variables.scss file. It contains basic settings for grid, fonts, colors and breakpoints.

<br>

## Mixins

### 1. font-size
Use pixel values taken from image editing software and turn those into relative css units.
Pixel font-size and letter-spacing are converted to rem values, line-height is converted to % value.
Units are calculated based on the font "base-size" ( 16px is the default value ) set in the variables.scss file.

Usage:
```scss
@include font-size( $font-size : mandatory, $line-height : optional, $letter-spacing : optional )
```

Example:
```scss
p {
  @include font-size( 24, 28, 100 );
}
```

Output:
```scss
p {
  font-size: 1.5rem;
  line-height: 116.66667%;
  letter-spacing: 0.1rem;
}
```

<br>
<br>

### 2. font-family
Use one of the font-families predefined in the variables.scss file. Default values for `font-weight` is `400`, and `font-style` is `normal`

Usage:
```scss
@include font-family( $name, $weight: 400, $style: "normal" );
```
Second and third arguments are optional with default values.

Example:
```scss
p {
  @include font-family( "helvetica", 400, italic );
}
```

Output:
```css
p {
  font-style: italic;
  font-family: Helvetica, sans-serif;
  font-weight: 700;
}
```

<br>
<br>

### 3. input-placeholder
Style the placeholder for `<input>` elements. Automatically handles vendor prefixing i.e. different browsers.

Usage:
```scss
input {
  @include input-placeholder {
    font-weight: 700;
    color: #666;
  }
}
```

Output:
```css
input::placeholder {
  font-weight: 700;
  color: #666;
}
```

<br>
<br>

### 4. link-colors
Create link pseudoclases with one line.

Usage:
```scss
@include link-colors( $normal, $hover: "none");
```

Example 1 ( one param ):
```scss
a {
  @include link-colors( #f00 );
}
```

Output 1:
```css
a:link,
a:hover,
a:focus,
a:active,
a:visited {
  color: #f00;
}
```

Example 2 ( both params ):
```scss
a {
  @include link-colors( #f00, #0f0);
}
```

Output 2:
```css
a:link,
a:focus,
a:active,
a:visited {
  color: #f00;
}

a:hover {
  color: #0f0;
}
```

<br>
<br>

### 5. ie10-11
Target IE10 & IE11 browser with media query

Usage:
```scss
@include ie10-11 {
  $content
}
```

Example:
```scss
@include ie10-11 {
  .my-rule { display: none; }
}
```

Output:
```css
@media screen and (-ms-high-contrast: none), (-ms-high-contrast: active) {
  .my-rule { display: none; }
}
```

<br>
<br>
<br>

## Functions

### 1. get-color
Use one of the colors predefined in the variables.scss file. Works with any color based css property.

Usage:
```scss
color: get_color( $color_name );
background-color: get_color( $color_name );
```

Example:
```scss
color: get_color('brand');
background-color: get_color('black');
```

Output:
```css
color: #0c5a9a;
background-color: #000;
```

<br>
<br>

### 2. span
Calculate element width based on a grid. Number of columns can be changed and it is set to 12 by default in the variables.scss file.

Usage:
```scss
width: span( $cols );
```

Example:
```scss
.el-1 {
  width: span(3);
}
.el-2 {
  width: span(4);
}
.el-3 {
  width: span(6);
}
.el-4 {
  width: span(8);
}
```

Output:
```css
.el-1 {
  width: 25%;
}

.el-2 {
  width: 33.33333%;
}

.el-3 {
  width: 50%;
}

.el-4 {
  width: 66.66667%;
}
```

<br>
<br>

### 3. gutter
This serves as a fallback method for creating gaps between columns until the `gap` css property is widely supported to be used in production. Usually used for horizontal element spacing in a `flex` layout. Calculates padding between elements i.e. gutter width is based on the gutter value predefined in the variables.scss file. Has an optional attribute to calculate only a half of the actual predefined settings which is useful for laying out elements next to each other.

Usage:
```scss
p {
  gutter($half: false);
}
```

Example:<br>
Predefind gutter value of 20px in variables.scss
```html
<div class="container">
  <div class="row">
    <div class="col"></div>
    <div class="col"></div>
  </div>
</div>
```

```scss
.container {
    padding-left: gutter(true);
    padding-right: gutter(true);
}

.row {
  margin-left: - gutter(true);
  margin-right: - gutter(true);
  display: flex;
}

.row > [class^="col-"] {
  padding-left: gutter(true);
  padding-right: gutter(true);
  width: span(6);
}
```
Output:
```css
.container {
  padding-left: 10px;
  padding-right: 10px;
}

.row {
  margin-left: -10px;
  margin-right: -10px;
  display: felx;
}

.col {
  padding-left: 10px;
  padding-right: 10px;
  width: 50%;
}
```
<br>
<br>
<br>

# Using traits

<br>
<br>
<br>

# Best practices

<br>
<br>
<br>

# Image optimisation
Image optimisation is achieved by using the [imagemin-mozjpeg](https://github.com/imagemin/imagemin-mozjpeg#readme) package. Nevertheless, it is recommended to do it on your own before dropping files to images folder to get the best results.

<br>
<br>
<br>

# SVG sprite example
[SVG Spritemap by cascornelissen](https://github.com/cascornelissen/svg-spritemap-webpack-plugin) package is used to create a sprite map.

On `yarn build` command all the icons from the `/src/icons/` source folder are combined into a single file and copied to `/dist/sprite/spritemap.svg` file.

For example when there's a file twitter.svg in the `/src/icons/` source directory and the prefix option is set to sprite- (default), the sprite can be included in a HTML-file like so:
```html
<svg>
    <use xlink:href="/dist/sprite/spritemap.svg#sprite-twitter"></use>
</svg>
```

<br>
<br>
<br>

# Plugin constants
Constants are defined in the `/includes/Utils.php` file under $constants array.

<br>
<br>
<br>

# Fonts
Include custom fonts by using [Transfonter](https://transfonter.org/), a free font-face generator.
To generate a font-face use these settings on their page: ![screenshot](https://user-images.githubusercontent.com/22823970/117682355-4338f280-b1b3-11eb-95cf-31526273f7f1.png)

You can add fonts by separating them in files per `font-weight` e.g. for Graphik 700 create a file `/src/styles/base/fonts/_graphik-700.scss` and add the matching code generated by transfonter to the file content. Make sure to add "../" to font path if transfonter doesn't do it for you. This is requred because of the folder structure in the `dist` folder.
```scss
@font-face {
  font-family: Graphik;
  font-weight: 700;
  font-style: normal;
  font-stretch: normal;
  font-display: swap;
  src: url(../fonts/Graphik-Bold-Web.eot);
  src:
    url(../fonts/Graphik-Bold-Web.eot?#iefix) format("embedded-opentype"),
    url(../fonts/Graphik-Bold-Web.woff2) format("woff2"),
    url(../fonts/Graphik-Bold-Web.woff) format("woff");
}
```

Otherwise you can include all the code from the same family in one file if you want.\
Next, add it by name in `variables.scss` in the `$fonts` map and remove the default font failies if they will not be needed.
```scss
/**
 * Font settings
 */
$fonts: (
    "base-size": 16,
    "helvetica": "Helvetica, sans-serif",
    "arial": "Arial, sans-serif",
	"graphik": "Graphik, sans-serif",
);
```
Then you can use the font in your stylesheet by calling the `font-family` mixin: `@include font-family("graphik");`

<br>
<br>
<br>

# Swiper + Demo
Add https://swiperjs.com + Demo

<br>
<br>
<br>

# Breakpoints
Based on [Breakpoint SASS](http://breakpoint-sass.com/)

Uses `get-bp` custom scss function for media queries. Can be used with predefined breakpoint names in variables.scss or with a pixel value. Predefined values are based on [Yesviz](https://yesviz.com/viewport/) values. It has a mobile first approach so it generates `min-width` rule by default if only one param is used. If a second param is added it uses `(min-width)` and `(max-width)` accordingly.

Usage:
```scss
@include breakpoint( 1320px ) {
  $content
}
```
or
```scss
@include breakpoint( get_bp( $predifined-name ) ) {
  $content
}
```
or
```scss
@include breakpoint( get_bp( $predifined-name 0 ) ) {
  $content
}
```
Example 1:
```scss
@include breakpoint( 1320px ) {
  .my-rule { display: none; }
}
```
Output 1:
```css
@media ( min-width: 1320px ) {
  .my-rule { display: none; }
}
```
Example 2:
```scss
@include breakpoint( get_bp('laptop-l') ) {
  .my-rule { display: none; }
}
```
Output 2:
```css
@media ( min-width: 1320px ) {
  .my-rule { display: none; }
}
```
Example 3:
```scss
@include breakpoint( get_bp('laptop-l') 0 ) {
  .my-rule { display: none; }
}
```
Output 3:
```css
@media ( min-width: 0px ) and ( max-width: 1320px ) {
  .my-rule { display: none; }
}
```
