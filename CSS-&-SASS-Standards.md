This document is in process

## Contents
[Guidelines](#css-guiding-principles-and-practices)  
[Tools](#pre-processor)  
[Formatting](#formatting)  
[Selectors](#star-selectors)  
[Properties and Values](#star-rule-properties-and-values)  
[Comments](#star-comments)  
 
[SCSS](#scss)  

[Future Discussion Items](#star-future-discussion-items) 

## CSS Guiding Principles and Practices
The purpose of this document is to help create consistent CSS/SCSS across the Unum enterprise. This is a living document, and as such can be amended and alterations can be made as real-life examples are addressed.

### Pre-Processor ###
  * The Unum enterprise is currently using SASS. 
  * [SCSS](http://sass-lang.com/)

### CSS Methodologies ###
  * BEM for most SCSS/CSS structure
    * Strive for component-based modules, not content-based
    * Helper type file that would contain all mixins and variables referenced in a project
  * OOCS reference for structural composition (reusable chunks of css for specific modules/components) 

## Formatting
### Spacing ###
  * Use tab indention 
  * Tabs should equal 4 spaces
  * Use a space between the opening brace and the class name:
```css
    //Bad
    .class-name{...}
 
    //Good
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
  * Closing selector braces should be in line with the selector name and on their own line:
```css
    .class-name {
        color: #fff;
    } // This brace should be in line with the namespace
```

### Rule Structure ###
  * Remove empty rulesets
  * Selectors and declarations should be written on single lines:
```css
    .a,
    .h1,
    .p {
      color: blue;
      font-size: 10px;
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
  * Use double quotes for properties:
```css
    .banner__heading--positive {
        font-family: "Open Sans", helvetica, sans-serif;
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

### Colors ###
  * Hexadecimal codes should be in lowercase
  * Use shorthand hex notation where available:
```css
    .class-name {
        color: #ffffff; //regular hex notation
    }
  
    //Should be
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
###Comments###
  * Length of code or comment lines should be 80 characters or less:
```css
    //Dang this is a really long comment, it really had to detail
    //what happened in this particular segment of css
    //it should be easy to read without having to scroll
    //for three hundred characters horizontally
```

  
## :star: Selectors
1. **Specificity**
    * Use class name(s) to apply styles. Avoid using elements for as much as possible except base theme styles. 
    * This decreases specificity issues, leaky css, and aids in future-proofing code.

2. **Nesting**
    * Try to avoid using combined or nested selectors.
    * If you have no choice, apply styles to an element by using nested rulesets no more than three selectors deep.
      *BEM principles will help restrict and enforce this convention for most use cases


3. **Classes vs. IDs**
  * Do not use IDs as selectors
  * Use dashes over camelCasing in class names. Underscores are only okay if they are part of a methodology.
  ```css
      .this-is-good {
        //code
      }

      .thisIsBad {
        //code
      }
  ```



4. **JavaScript Hooks**
  *Sometimes you will need to use JS in order to hook into a module. In that case, a separate class, prefixed with 'js' is recommended
```html
    <h1 class="primary-feature--headline js-toggle">Title</h1>
```

## :star: Rule Properties and Values
1. **Order of Properties**
    * SCSS-Specific: Start with attributes for the element, then media queries for the element, then nested selectors' attributes and MQs:
```css
    .page-content {
        background: #fff;
        margin-bottom: 1.5rem;

        @media only screen and (min-width: 768px) {
            box-sizing: border-box;
        }

        @media only screen and (min-width: 1024px) {
            width: 65%;
        }

        &__view {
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

            .wrapper {
                min-height: 150px;
                padding-top: 1rem;
                position: relative;
            }
        }
    }
```


2. **Values**
  * Shorten color values when possible
  * Be consistent with the units used throughout your document
  * Line-Height value should be unitless
  ```css
      .good-example {
        line-height: 10;
      }
  ```
  * Values less than 1 should have a leading zero - 0.5

## SCSS
* All sass partials should be prefixed with an underscore:
```html
    _banner.scss   
```
* All sass files should be using the .scss file extension
* Include files should be at the top of the selector:
```css
    @mixin base() {
        color: $primary-component-background-color;
    }

    .class-name {
        @include base;

        font-weight: bold;
    
    }
```
* Import files should be at the end of the selector:
```css
    @mixin base() {
        color: $primary-component-background-color;
    }

    .class-name {
        @include base;

        font-weight: bold;

        @import "heading";
        @import "subheading";
    }
```
2. **Folder structure for SASS partials**
    * There should be only one .css file in the 'style' root, only one .scss file, and folders for mixins and components:  
        * **styles** - (project's root styles folder)
            * site.min.css
            * site.scss
            * :white_check_mark: **mixins**
            * :white_check_mark: **components**
    * The site.scss file would pull in the mixins, base styles, vars and component index:  
    ```css
        //Root site.scss
        @import "./components/index";
        @import "./mixins/index";
    ```
    * The root components index will import the base file for each of the component files nested in their own specific component folder:
    ```css
        //Base Component Index - the file in the root of the components folder
        @import "./banner/styles/banner";
        @import "./breadcrumbs/styles/breadcrumbs";
        @import "./button/styles/button";
        @import "./dialog/styles/dialog";
    ```
    * The component index file should be the name of component - this helps when you have many components open in text editor. This file imports the .scss partials that make up the component, and creates a base mixin:
    ```css
        //Individual Component root file - for ex. 'banner.scss'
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
3. **Common global rules**
    * When attempting a fix, always try to remove code before adding more.
    * Variable names should not be how something looks, but rather what the something *does*.
    ```css
       //This is good
       $primary-color: #00a3bb;

       //This is even BETTER
       $component-banner-background: $primary-color;
    ```   

    ```css
       //This is BAD
       $ocean: #00a3bb;
    ```
    *  Use imported or already existing branding or theme colors as bases for your variables, abstracted out: 
    ```css
       // Using an existing branding variable,
       // create a more semantic one for the project
       $primary-color: $ocean;
    ```
    * Import mixins using @import, reserve using @extend for very specific use cases
    ```css
       // Import from mixins
       .required {
           @import "basic-format";
           color: $primary-color;
       }
    ```



## Comments
1. Use line comments (//) over block comments
2. Put comments on their own line (avoid end-of-line comments)
3. Write detailed comments for code that isn't self-documenting:
  * Uses of z-index
  * Compatibility or browser-specific hacks



## :star: Future Discussion Items
**Basic setup of global resets**
* Shorthand Properties (for the Properties Sections) - Do not use, need to add to guide
* Media Queries
* Mixins and Variables
