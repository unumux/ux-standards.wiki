## Contents
| Nav                                                                            | Nav                                                 |
| -------------------------------------------------------------------------------|---------------------------------------------------- |
| [CSS File Construction](#css-file-construction)                                | [SCSS Formatting](#scss-formatting)                 |
| * [Tools](#pre-processor)                                                      | * [Folder Contstruction](#scss-folder-structure)    |
| [CSS Rule Formatting](#css-rule-formatting)                                    | * [Partial Construction](#scss-partial-structure)   |
| * [Spacing](#spacing)                                                          |                                                     |
| * [Measurements](#measurements)                                                |                                                     |
| * [Order](#order-of-css-property-declarations-property-value-pairs)            |                                                     |
| * [Colors](#colors)                                                            |                                                     |
| * [Comments](#comments)                                                        | [Print Style Formatting](#print-styles)             |
| * [Fonts](#fonts)                                                              |                                                     |
| * [Media Queries](#media-queries)                                              |                                                     |
| * [Values](#values)                                                            |                                                     |
| * [Selectors](#html-and-attribute-selectors)                                   |                                                     |
| * [Classes](#classes)                                                          |                                                     |
| * [IDs](#ids)                                                                  |                                                     |
| * [Specificity](#specificity)                                                  |                                                     |
| * [Nesting](#nesting)                                                          |                                                     |
| * [Javascript Hooks](#javascript-hooks)                                        |                                                     |




[Future Discussion Items](#star-future-discussion-items) 

## Purpose

This document is a collection of enterprise standards and best practices regarding CSS and styling.
The purpose of this document is to be a single source of truth for consistent CSS/SCSS across the Unum enterprise,
as well as a reference point that a developer may use to find information.
This is a living document, and as such should be amended as real-life examples are discovered and addressed.
The goal is a CSS/SCSS document that is easy to read, easy to maintain, and does what it is supposed to do.

## CSS File Construction

* In order to create a project up or work on an existing one, there is some preliminary set up that needs to be completed. 
    * Follow the steps to install and run UX with the [UX CLI](https://github.com/unumux/ux-cli) (UX Command Line Interface).

### Pre-Processor

* [SASS](http://sass-lang.com/) is currently being used to minify and construct our stylesheets. 
    * A single, minified css file is the desired outcome, linked in the head of the document.
    * Avoid using multiple stylesheets.
    * Make the CSS file external, so it is downloaded once and cached.

### CSS Methodologies

* [BEM](getbem.com) for most SCSS/CSS selector structure
    * Strive for component-based modules, not content-based
* [OOCSS](https://github.com/stubbornella/oocss/wiki) is a good reference for structural composition (reusable chunks of css for specific modules/components) 

## CSS Rule Formatting

### Spacing

* Use tab indention 
* Tabs should equal 4 spaces
* Use a space between the opening brace and the class name:
```css
    // Wrong
    .example-class{...}
 
    // Right
    .example-class {...}
```
* Vendor prefixes should be aligned:  
```css
     .example-class {
        -webkit-border-radius: 3px;
           -moz-border-radius: 3px;
                border-radius: 3px;
      }
```
* Combinators (and any calc or SCSS computations) should have a space before and after:
```css
    .example-class > .example-class {
        height: calc(50% - 1rem);
    }
```
* Ensure all calculations are wrapped in parentheses:
```css
    .example-class {
        width: calc(100vw / 2);
    }
```
* Closing selector braces should be in line with the selector name and on their own line:
```css
    .example-class {
        color: #fff;
    } // This brace should be in line with the namespace
```

### Measurements

* Use percentages when layout components stay relational to each other (like a component that always takes up 75% of the screen and a second one that always takes up 25%)
* Use px units for when measurement should not change based on user-set font size or browser zooming.
* Use rem units for font sizes.
* Use up to 10 decimal places in em units to ensure accuracy - overkill I know but hey
* Use units when measuring dimensions (margins, borders, padding etc).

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
    .example-class {
        padding: 0 0 1rem 0;
    }
    
    // Right
    .example-class {
        padding-bottom: 0;
        padding-left: 0;
        padding-right: 0;
        padding-top: 1rem;
    }
```
* Only include properties being used in rule declarations. For example, if there are no styles necessary for 'border-top', then do not declare it in the rule.

* Avoid using '!important' to override styles. 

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
    .example-class {
        property-name: value;
    }
  
    .example-class {
        property-name: value;
    }
```
* Use all lowercase when creating a class or variable, or when referencing a div or element:
```css
    .example-class {...}

    $component-heading-text: #ccc;
```
* Use dashes over camelCasing in class names. Underscores are used as part of the BEM methodology.
```css
    // This is a good -if verbose- example:
    .example-class__heading--postive {...} 

    // This is terrible dont do this:
    .thisIsBad_dontDoThis-BadStuff {...}
```
* Use double quotes for properties:
```css
    .example-class__heading--positive {
        font-family: "Open Sans", helvetica, sans-serif;
          background-image: url("/images/logo.jpg");
    }
```
* All property-value pairs should be on a new line, indented once and have an ending semi-colon:
```css
    .example-class {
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
    .example-class {
        color: #ffffff; //regular hex notation
    }
  
    // Should be
    .example-class {
        color: #fff; //shortened hex notation
    }
```
* Do not use named colors:  
```css 
    .example-class {
        color: blue; //bad   
    }
```
* For examples of color variables, see the section in [SCSS Color Variables](#scss-variables)

### Comments

* Well-commented code is important, take time to properly describe 
    what the code does, limitations, construction etc
* Try to use line comments (//) over block comments (/* ... */)
* Put comments on their own line above the class or declaration in question, and avoid end-of-line comments
* Write detailed comments for code that isn't self-documenting:
    * Uses of z-index
    * Compatibility or browser-specific hacks
* Ensure comments are user-friendly (can easily be understood by other devs)
* highlight purpose or context of item being explained in comment
```css 
    // Bad example of a comment:
    // Class Name
    .example-class {...}

    // Good example of a comment:
    // Wrapping element for .class-a and .class-b
    .example-class {...}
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
* Try to specify in the rule what your MQ is for (screen, tv, handheld etc) so it will not be applied to ALL stylesheets:
```css
    .example-class {...}
    
    @media screen (min-width: 680px) {
       .example-class {...}
    }
```
* Use relative units for MQ's, avoid using pixel-based units.
* Place media queries as close to relevant rulesets as possible. Do not bundle them in a separate stylesheet([print](#print-styles) is an exception) or bunch them at the bottom of the doc:
```css
    .example-class {...}
    
    @media screen (min-width: 680px) {
       .example-class {...}
    }
```
* Using SCSS you should nest your MQ in the relevant class:
```css
    .example-class {
        background-color: lighten($primary-component-background, 10%);
    
        @media screen (min-width: 680px) {
            background-color: $primary-component-background;
        } 
    }
```
* Note: this will compile to the same structure as the css example above  
* Use variables to set your MQs throughout so they are easy to update
* Avoid using an arbitrary number of media queries or breakpoints

### Values  

* Avoid using arbitrary numeric values for properties:
```css
    // Wrong
    .example-class {
        margin-top: .37rem;
    }

    // Right
    .example-class {
        margin-top: $computed-shared-value;    
    }
    // Where that value is used across multiple components
    // for consistent appearance
```
* Values less than 1 should have a leading zero - 0.5
* Be consistent with the units used throughout your document
* Line-height value should be [unitless](https://css-tricks.com/almanac/properties/l/line-height/#article-header-id-0)
```css
    .example-class {
        line-height: 1;
    }
```
* Use a value of '0' instead of none to specify an element has no border or padding or margin etc:
```css
    .example-class {
        border: 0;
    }
```
* Avoid specifying units for zero values:  
```css
    // Wrong
    .example-class {
        border: 0px;
    }

    // Right
   .example-class {
        border: 0;
    }
```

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
    p.example-class {
        font-weight: 700;
    }

    // Right
    .example-class {
        font-weight: 700;
    }
```

### Classes 

* Try to use only classes to style the project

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

## SCSS Formatting

### SCSS Folder Structure

* There should be only one .CSS file in the "style" root, only one .SCSS file, and folders for mixins and components:  
    * **styles** - (project's root styles folder)
        * site.min.css
        * site.scss
        * **mixins** (folder)
        * **components** (folder)
* The site.scss file would pull in the mixins, base styles, vars and component index:  
```scss
    // Root site.scss
    @import "./components/index";
    @import "./mixins/index";
```
* The root components index will import the base file for each of the component files nested in their own specific component folder:
```scss
    // Base Component Index - the file in the root of the components folder
    @import "./banner/styles/banner";
    @import "./breadcrumbs/styles/breadcrumbs";
    @import "./button/styles/button";
    @import "./dialog/styles/dialog";
```
* The component index file should be the name of component - this helps when you have many components open in text editor. This file imports the .scss partials that make up the component, and creates a base mixin:
```scss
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

### SCSS Partial Structure

* All sass partials should be prefixed with an underscore and use the .scss file extension:
```html
    _banner.scss   
```

### SCSS Variables

* Variable names should not be how something looks, but rather what the something *_does_*.
```css
   // This is ok:
   $ocean: #00a3bb;

   // This is better:
   $primary-color: #00a3bb;

   // This is even BETTER better:
   $component-banner-background: $primary-color;
```   

* Use imported or already existing branding or theme colors as bases for your variables, abstracted out and ensure you add 'default' at the end of any variables you create/use that you might need to easily override in a later partial: 
```scss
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
```scss
    // Wrong
    $background-color: $color-ocean !default; 

    // Right
    $color-text-primary: $color-ocean !default;
```
* _**Set variables for breakpoints at the top of the stylesheet**_ - team discussion

### SCSS Mixins

* All .SCSS component-named partials should keep the base styles in a base mixin that is contained at the top of the document:
```scss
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

### SCSS Selector Construction and Property:Value; Organization

* @extends; // Do not use in day to day code unless there is a need
* @includes;
* declaration list (property: name;);
* media queries{};
* :pseudo-states;
* { nested elements {}};
* { nested classes {}};
* @imports;
* repeat the above hierarchy within nested elements/classes.

* Include files should be at the top of the selector:
```scss
    @mixin base() {
        color: $primary-component-background-color;
    }

    .example-class {
        @include base;

        font-weight: 700;
    
    }
```

* Import files should be at the end of the selector:
```scss
    @mixin base() {
        color: $primary-component-background-color;
    }

    .example-class {
        @include base;

        font-weight: 700;

        @import "heading";
        @import "subheading";
    }
```

* Example partial css/scss structure (Starting with any includes, attributes for the element, property-value pairs, then media queries for the element, then nested selectors' attributes and MQs):
```scss
_partial-file-example.scss
    // Mixin at the top of the partial here
    @mixin base() {
        //code goes here
    }
    
    .example-class {
        // includes go here
        @include base;
 
        //properties not in the base mixin go here
        color: red;
        margin: 0;
        padding: 20px;

        // MQ specific to the selector not in base:
        @media only screen and (min-width: 768px) {
            box-sizing: border-box;
        }

        @media only screen and (min-width: 1024px) {
            width: 65%;
        }

        //psuedo selectors and elements go here
        &:before {
            ...
        }
        &:hover { 
            ...
        }
 
        //media queries for selector go here
        @media all and (min-width: 600px) {
            ...
        }
 
        //sub-elements code goes here
        &__content {
            color: blue;

            // sub-element specific MQs
             @media only screen and (min-width: 768px) {
                margin-left: 1rem;
            }

            @media only screen and (min-width: 1024px) {
                display: inline-block;
                width: 30%;
            }

            // sub-element psuedo-class/element styles
            &:hover {
                background-color: lighten($primary-component-heading-background, 10%);
            }
        }
 
        //import things here
        @import "heading";
        @import "subheading";
    } 
```

## Print Styles
* Try to write print styles to elements rather than selectors. It is more important to target as much code with as little css as possible than write more lines to address specific classes. 
* The 'print' attribute, when used to invoke the print stylesheet, should help avoid any specificity conflicts. 
```scss
	@media print {
		body {
            ...
		}
        h1 {
            ...
        }
        img {
            ...
        }
		....
	}
```  

_Some of the example rules **may** have to be repeated as necessary for any specifically styled content that might supercede it in specificity, and/or suffoxed with an !important tag_

* Include a print styles partial within the base elements file:
```scss
    //need a better path
    @include: "print/print"; 
```

* Make sure all font sizes are in points (printers render that better than px, ems or %s). 12pt is the most recommended:
```scss
	@media print {
		body {
			font-size: 12pt;
		}
		....
	}
```  

* Use a serif font for easier readability on paper:
```scss
	@media print {
		body {
			font-family: Georgia, "Times New Roman", serif;
		}
		....
	}
```

* Remove/reset background colors to white as a default, and any text as black for the printer: 
```scss
	@media print {
		body {
            // or background-color: none;
			background-color: #fff;
			color: #000;
		}
		....
	}
```

* If a margin is needed, use centimeters for printer ease:
```scss
	@media print {
		body {
			margin: 2cm;
		}
	}
```

* Remove all images –especially any background images (logo Included):
```scss
	@media print {
        img {
            display: none;
        }
		....
	}
```  

* Specify rules to avoid breaking elements in certain places:
```scss
	@media print {
		h2, h3 {
			page-break-after: avoid;
		}
		ul, ol, dl {
			page-break-inside: avoid;
		}
	}
```

* You can also specify when to start a new page for elements in certain places:
```scss
	@media print {
        //Say this is for a comments section 
        //that a user may want to opt out of printing...
		.comments {  
			page-break-before: always;
		}
	}
```

### Print Stylesheet Navigation
* Remove the navigation – it does not help you on a printed page
* You can keep breadcrumbs as a reference point to the page you were on when you printed; 
OR This handy JS will insert the URL of the page you are on currently on the printed page:
```js
	$(document).ready(function () {
	var footerPrintLink = window.location.href;
	$(‘.printLink’).append(footerPrintLink);
	});

	// also requires a <p class=’printLink’></p>somewhere in the footer
```

* Enlarge the content area to fit on an 8.5 x 11 piece of paper
```scss
	@media print {
		body {
			width: 100%;
            margin: 0;
            padding: 0;
		}
	}
```
* Add back any global styles that would mirror the look of the website (font-family, size, etc)_


### Print Stylesheet Links
* Add web URL or contact info to each page (ensure that carries over from footer or somewhere)
* Spell out hyperlinks and treat linked text a little differently (underline etc)
Use something like:
```scss
	* a:link:after {
	content: " (" attr(href) ") ";
	font-size: 9pt;
	text-decoration: underline;
	}

	a[href^="/"]:after {
	content: " (http://my.coloniallife.com" attr(href) ") ";
	}
```
* To print out URLS behind links for the web. The second one appends relative links to the end of the URL that is within the parentheses. 

### Floats
* Floats that contain more than 1 page of information have a tendency to not print out after the first page. To solve that, set the float of the element to ‘none’ (float: none !important;) on whichever element needs it, only adding the important if necessary. This puts the content of the float back in the normal doc flow.
* Use margins for all spatial requirements. Some browsers do not handle padding well for print.


## :star: Future Discussion Items

* **Basic setup of global resets**
* Should the long-handed declarations in the [shorthand](#order-of-css-property-declarations-property-value-pairs) section also be alphabetized, or arranged like the short-hand T-R-B-L order is? I believe they should but want team to confirm.