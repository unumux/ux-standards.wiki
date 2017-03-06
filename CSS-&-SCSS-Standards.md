## Contents
[CSS File Construction](#css-file-construction)  
[Tools](#pre-processor)  
[Formatting](#formatting)  
[Selectors](#selectors)  
[Properties and Values](#rule-properties-and-values)  
[Comments](#star-comments)  
[SCSS](#scss)  

[Future Discussion Items](#star-future-discussion-items) 

## Purpose

This document is a collection of enterprise standards and best practices regarding CSS and styling.
The purpose of this document is to be a single source of truth for consistent CSS/SCSS across the Unum enterprise,
as well as a reference point that a developer may use to find information.
This is a living document, and as such should be amended as real-life examples are discovered and addressed.

## CSS File Construction

* in order to set a project up, you will need to have various things installed and running. 
    * Follow along with the [UX CLI](https://github.com/unumux/ux-cli) (UX Command Line Interface).

### Pre-Processor

* [SASS](http://sass-lang.com/) is currently being used to minify and construct our stylesheets. 
    * A single, minified css file is the desired outcome, linked in the head of the document.
    * Avoid using multiple stylesheets.
    * Make the CSS file external, so it is downloaded once and cached.

### CSS Methodologies

* [BEM](getbem.com) for most SCSS/CSS selector structure
    * Strive for component-based modules, not content-based
* OOCS reference for structural composition (reusable chunks of css for specific modules/components) 

## Formatting

### Spacing

* Use tab indention 
* Tabs should equal 4 spaces
* Use a space between the opening brace and the class name:
```css
    // Wrong
    .class-name{...}
 
    // Right
    .class-name {...}
```
* Vendor prefixes should be aligned:  
```css
     .example {
        -webkit-border-radius: 3px;
           -moz-border-radius: 3px;
                border-radius: 3px;
      }
```
* Combinators (and any calc or SCSS computations) should have a space before and after:
```css
    .block > block__element {
        height: calc(50% - 1rem);
    }
```
* Ensure all calculations are wrapped in parentheses:
```css
    .class-name {
        width: calc(100vw / 2);
    }
```
* Closing selector braces should be in line with the selector name and on their own line:
```css
    .class-name {
        color: #fff;
    } // This brace should be in line with the namespace
```

### Measurements

* Use percentages when layout components stay relational to each other (like a component that always takes up 75% of the screen and a second one that always takes up 25%)
* Use px units for when measurement should not change based on user-set font size or browser zooming.
* Use up to 10 decimal places in em units to ensure accuracy - overkill I know but hey
* Use units when measuring dimensions (margins, borders, padding etc).

### Rule Structure

* Remove empty rulesets
* Selectors and declarations should be written on single lines:
```css
    .a,
    .h4,
    .p {
        color: blue;
        font-size: 1.25rem;
    }
```
* Rulesets should have an empty line between them:
```css
    .example {
        property-name: value;
    }
  
    .another-example {
        property-name: value;
    }
```
* Use all lowercase when creating a class or variable, or when referencing a div or element:
```css
    .banner__heading--positive {...}

    $component-heading-text: #ccc;
```
* Use dashes over camelCasing in class names. Underscores are used as part of the BEM methodology.
```css
    // This is a good -if verbose- example:
    .primary-banner__heading--postive {...} 

    // This is terrible dont do this:
    .thisIsBad_dontDoThis-BadStuff {...}
```
* Use double quotes for properties:
```css
    .banner__heading--positive {
        font-family: "Open Sans", helvetica, sans-serif;
          background-image: url("/images/logo.jpg");
    }
```
* All property-value pairs should be on a new line, indented once and have an ending semi-colon:
```css
    .class-name {
        color: #fff;
        font-weight: 300;
        text-decoration: underline;
    }
```
* Any comma-separated property values should have a space after each comma.
* Do not include spaces after commas within () values (like rgb(), rgba() etc).

### Colors

* Hexadecimal codes should be in lowercase
* Use shorthand hex notation where available:
```css
    .class-name {
        color: #ffffff; //regular hex notation
    }
  
    // Should be
    .class-name {
        color: #fff; //shortened hex notation
    }
```
* Do not use named colors:  
```css 
    .class-name {
        color: blue; //bad   
    }
```
* For examples of color variables, see the section in [SCSS Color Variables](#scss-variables)

### Comments

* Use line comments (//) over block comments
* Put comments on their own line (avoid end-of-line comments)
* Write detailed comments for code that isn't self-documenting:
    * Uses of z-index
    * Compatibility or browser-specific hacks
* Ensure comments are user-friendly (can easily be understood by other devs)
* highlight purpose or context of item being explained in comment
```css 
    // Bad example of a comment:
    // Class Name
    .class-name {...}

    // Good example of a comment:
    // Wrapping element for .class-a and .class-b
    .class-name {...}
```
* Length of code or comment lines should be 80 characters or less:
```css
    // Dang this is a really long comment, it really had to detail
    // what happened in this particular segment of css
    // it should be easy to read without having to scroll
    // for three hundred characters horizontally
```

### Fonts

* Use number values for font weights, not words.
* Use rem units for font sizes with a px fallback. [18f example](#https://pages.18f.gov/frontend/#measurements) with mixin. 
* Set HTML font size to a default size (10px) so .1rem = 1px.

### Media Queries

* Place media queries as close to relevant rulesets as possible. Do not bundle them in a separate stylesheet or bunch them at the bottom of the doc:
```css
    .class-name {...}
    
    @media (min-width: 680px) {
       .class-name {...}
    }
```
* Using SCSS you should nest your MQ in the relevant class:
```css
    .class-name {
        background-color: lighten($primary-component-background, 10%);
    
        @media (min-width: 680px) {
            background-color: $primary-component-background;
        } 
    }
```
* Note: this will compile to the same structure as the css example above  
* Use variables to set your MQs throughout so they are easy to update


### Values  

* Avoid using arbitrary numeric values for properties:
```css
    // Wrong
    .class-name {
        margin-top: .37rem;
    }

    // Right
    .class-name {
        margin-top: $computed-shared-value;    
    }
    // Where that value is used across multiple components
    // for consistent appearance
```
* Values less than 1 should have a leading zero - 0.5
* Be consistent with the units used throughout your document
* Line-height value should be [unitless](https://css-tricks.com/almanac/properties/l/line-height/#article-header-id-0)
```css
    .good-example {
        line-height: 1;
    }
```
* Use a value of '0' instead of none to specify an element has no border or padding or margin etc:
```css
    .class-name {
        border: 0;
    }
```
* Avoid specifying units for zero values:  
```css
    // Wrong
    .class-name {
        border: 0px;
    }

    // Right
   .class-name {
        border: 0;
    }
```

## Selectors

* Use classes over generic element tag styling

### HTML and attribute selectors

* Use HTML and attribute selectors **only when necessary**.
* Attribute values in selectors should also be surrounded by double quotes as well.
```css
    // Attribute selector:
    [type="input"] {...}

    // Element selector
    h1 {...}
```
* When styling html elements, use only a supplied theme or class (.context-style):
```css
    .context-style {
        h1 {
            font-weight: 700;
        }
    }
```
* Do not use tag selectors unnecessarily: 
```css
    // Wrong
    p.context-style {
        font-weight: 700;
    }

    // Right
    .context-style {
        font-weight: 700;
    }
```

### Classes 

* Use only classes to do the majority of the styling

### IDs

* Do not use IDs as selectors

### Specificity

* Use class name(s) to apply styles. Avoid using elements for as much as possible except base theme styles. 
    * This decreases specificity issues, leaky css, and aids in future-proofing code.
* Scope classes to closest parent only when necessary.

### Nesting

* Try to avoid using combined or nested selectors.
* If you have no choice, apply styles to an element by using nested rulesets no more than three selectors deep.
    * BEM principles will help restrict and enforce this convention for most use cases

### JavaScript Hooks

* Sometimes you will need to use JS in order to hook into a module. In that case, a separate class, prefixed with 'js' is recommended:
```html
    <h1 class="primary-feature--headline js-toggle">Title</h1>
```
* Do not use a 'js-' class to attach styles to an element.

## Rule Properties and Values

### Order of CSS Property Declarations (Property: Value; pairs)

* for a full list of all SCSS properties and their orders, [read the SCSS properties](#scss-rule-construction-and-property-order)
* Property declaration should be alphabetical
* Property declarations should not be written in shorthand:
    * common overused shorthand properties include:
        * padding
        * margin
        * font
        * background
        * border
        * border-radius
```css
    // Wrong
    .class-name {
        padding: 0 0 1rem 0;
    }
    
    // Right
    .class-name {
        padding-bottom: 0;
        padding-left: 0;
        padding-right: 0;
        padding-top: 1rem;
    }
```

## SCSS

### SCSS Basics

* All sass partials should be prefixed with an underscore and use the .scss file extension:
```html
    _banner.scss   
```

### SCSS Selector Composition

* Include files should be at the top of the selector:

```css
    @mixin base() {
        color: $primary-component-background-color;
    }

    .class-name {
        @include base;

        font-weight: 700;
    
    }
```
* Import mixins using @import, reserve using @extend for very specific use cases.
* Import files should be at the end of the selector:
```css
    @mixin base() {
        color: $primary-component-background-color;
    }

    .class-name {
        @include base;

        font-weight: 700;

        @import "heading";
        @import "subheading";
    }
```

```scss
_partial-file-example.scss
 
    @mixin base() {
        //code goes here
    }
 
    .main-selector {
        // includes go here
        @include base;
 
        //properties not in the base mixin go here
        color: red;
        margin: 0;
        padding: 20px;
                
        //psuedo selectors and elements go here
        &:before {
            ...
        }
 
        //media queries for selector go here
        @media all and (min-width: 600px) {
            ...
        }
 
        //sub-elements code goes here
        &__content {
            color: blue;
        }
 
        //import things here
        @import “sub-import-thing”
    } 
```

### SCSS Variables

* Use imported or already existing branding or theme colors as bases for your variables, abstracted out and ensure you add 'default' at the end of any variables you create/use that you might need to easily override in a later partial: 
```css
    // Variable from the 'descriptive-colors.scss' theme partial:
    $color-ocean: #3baecc;

    // Using the descriptive color in the theme palate:
    $color-text-primary: $color-ocean !default;

    // Using the theme palate color in a component variable:
    $component-text-heading: $color-text-primary !default;
```  
* Create variables when the value is repeated more than once, or the value is likely to be updated more than once, or all occurrences of the value are tied to the variable.
* The !global flag should only be used when overriding a global var from a local scope.
* _**Variables across the whole scss codebase should be placed in their own file**_ - this needs team discussion
* Don't name variables based on context:
```css
    // Wrong
    $background-color: $color-ocean !default; 

    // Right
    $color-text-primary: $color-ocean !default;
```
* _**Set variables for breakpoints at the top of the stylesheet**_ - team discussion

### SCSS Mixins

* All .SCSS component-named partials should keep the base styles in a base mixin that is contained at the top of the document:
```css
    // This is scss in an individual component root file - for ex. 'banner.scss'
    @mixin base() {
        text-align: center;
    }
     
   .banner {
        @include base;
    }
```
* Try to use mixins whenever possible for any groups of properties that are repeated and located together.
* Use mixins when things require [parameters](#https://pages.18f.gov/frontend/#mixins).
* Use mixins to change size.

### SCSS Folder Structure for Partials

* There should be only one .CSS file in the "style" root, only one .SCSS file, and folders for mixins and components:  
    * **styles** - (project's root styles folder)
        * site.min.css
        * site.scss
        * **mixins** (folder)
        * **components** (folder)
* The site.scss file would pull in the mixins, base styles, vars and component index:  
```css
    // Root site.scss
    @import "./components/index";
    @import "./mixins/index";
```
* The root components index will import the base file for each of the component files nested in their own specific component folder:
```css
    // Base Component Index - the file in the root of the components folder
    @import "./banner/styles/banner";
    @import "./breadcrumbs/styles/breadcrumbs";
    @import "./button/styles/button";
    @import "./dialog/styles/dialog";
```
* The component index file should be the name of component - this helps when you have many components open in text editor. This file imports the .scss partials that make up the component, and creates a base mixin:
```css
    // Individual Component root file - for ex. 'banner.scss'
    @mixin base() {
        text-align: center;
    }
     
   .banner {
        @include base;

        @import "./heading";
        @import "./subheading";
        @import "./actions";
    }
```

### SCSS Rule Construction and Property Order

* @extends; // Do not use in day to day code unless there is a need
* @includes;
* declaration list (property: name;);
* media queries{};
* :pseudo-states;
* { nested elements {}};
* { nested classes {}};
* @imports;
* repeat the above hierarchy within nested elements/classes.
* Example css/scss properties (Start with any includes/extends, attributes for the element, property-value pairs, then media queries for the element, then nested selectors' attributes and MQs):
```css
    @mixin base() {
        background-color: #fff;
        margin-bottom: 1.5rem;
    }


    .banner {
        @include base;

        @media only screen and (min-width: 768px) {
            box-sizing: border-box;
        }

        @media only screen and (min-width: 1024px) {
            width: 65%;
        }

        &:hover {
            background-color: darken($primary-component-heading-background, 10%);
        }

        &__heading {
            background: $primary-component-heading-background;
            color: #fff;
            margin-bottom: 1.5rem;
            
            @media only screen and (min-width: 768px) {
                margin-left: 1rem;
            }

            @media only screen and (min-width: 1024px) {
                display: inline-block;
                width: 30%;
            }

            &:hover {
                background-color: lighten($primary-component-heading-background, 10%);
            }

            &--positive {
                min-height: 150px;
                padding-top: 1rem;
                position: relative;
            }
        }

    @import "heading";
    @import "subheading";
    }
```

##Common Global Rules

* When attempting a fix, always try to remove code before adding more.
* Variable names should not be how something looks, but rather what the something *_does_*.
```css
   // This is ok:
   $ocean: #00a3bb;

   // This is better:
   $primary-color: #00a3bb;

   // This is even BETTER better:
   $component-banner-background: $primary-color;
```   
* Avoid using '!important' to override styles. 

## :star: Future Discussion Items

* **Basic setup of global resets**
* Media Queries - global vs component
* Should the long-handed declarations in the [shorthand](#order-of-css-property-declarations-property-value-pairs) section also be alphabetized, or arranged like the short-hand T-R-B-L order is? I believe they should but want team to confirm.