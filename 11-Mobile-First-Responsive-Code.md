### Mobile First Responsive Code
#### Set Up Susy Defaults
[Susy Info](http://susydocs.oddbird.net/en/latest/susyone/)

- Create a partial called *_suzy.scss* in the *sass/layout* folder.  This is where the SCSS will set up the responsive framework for the site. Place the following code into the new file to establish the grid system for Susy:
```CSS
// Susy Setup
$total-columns: 12;
$colummn-width: 4em;
$gutter-width: 1em;
$grid-paddding: $gutter-width;

// set box-sizing for accurate layouts
@include border-box-sizing;

// media break point variables
$small: 30em;
$medium: 47em;
$large: 75em;

// Site specific code goes here
```

- Import the new *_susy_* partial into the *_style.scss_* file:
```CSS
/*--------------------------------------------------------------
# Utilities
--------------------------------------------------------------*/
@import "imports";
@import "variables-site/variables-site";
@import "mixins/mixins-master";
@import "layout/susy";
```

#### Implement Susy using classes.
> Example 1 - layout class on child elements:

CSS:  
```CSS
.layout {
  @include container;
  padding: 3px;

}
```
HTML:  
```HTML
<header id="masthead" class="site-header" role="banner">
		<div class="site-branding layout"> 
```

> Example 2: responsive attributes

CSS:  
```CSS
// Site specific code goes here
.layout {
  @include container;
  padding: 3px;

  @include at-breakpoint($medium) {
    @include span-columns(8,12);
  }
}
```