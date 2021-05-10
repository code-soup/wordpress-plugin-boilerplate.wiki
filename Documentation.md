1. [About](#about)
2. [Features](#features)
3. [Requirements](#requirements)
4. [Installation instructions](#installation-instructions)
5. [Configuration options](#configuration-options)
6. [Project structure](#project-structure)
7. [Hooking up with $hooker](#hooking-up-with-hooker)
8. [SCSS](#scss)
	1. [Mixins](#mixins)
	2. [Functions](#functions)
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
* [PHP](http://php.net/manual/en/install.php) >= 7.1
* [MySQL](https://www.mysql.com/) >= 5.0.0
* [Composer](https://getcomposer.org/download/)
* [Node.js](http://nodejs.org/) >= 12.6.x
* [Yarn](https://yarnpkg.com/en/docs/install)

<br>
<br>
<br>

# Installation instructions

<br>
<br>
<br>

# Configuration options

<br>
<br>
<br>

# Project structure

<br>
<br>
<br>

# Hooking up with $hooker

<br>
<br>
<br>

# SCSS
CSS mixins & functions documentation with demo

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
Use one of the font-families predefined in the variables.scss file. Default values for font-weight is 400, and font-style is "normal"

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
Target IE10/IE11 browser with media query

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

### 1. get-bp
Shorthand for media queries. Can be used with predefined breakpoint names in variables.scss or with a pixel value. This one is creted with mobile first approach so it generates min-width rule by default. But if 0 is added as a second param it uses max-width.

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

<br>
<br>


### 2. get-color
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

### 3. span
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

### 4. gutter
Usually used for element spacing in the flex layout. Calculates padding between elements i.e. gutter width is based on the gutter value predefined in the variables.scss file. Has an optional attribute to calculate only a half of the actual predefined settings which is useful for laying out elements next to each other.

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
  display: felx;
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
included but you better do it on your own before dropping files to images folder

<br>
<br>
<br>

# SVG sprite example

<br>
<br>
<br>

# Plugin constants

<br>
<br>
<br>

# Fonts
Add custom font-face

<br>
<br>
<br>

# Swiper + Demo
Add https://swiperjs.com + Demo

<br>
<br>
<br>

# Breakpoints

<br>
<br>
<br>
