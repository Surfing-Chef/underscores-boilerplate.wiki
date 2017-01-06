### Susy Responsive Grids 2.0
> [link to video overview of Susy 2](https://www.youtube.com/watch?v=_jhAcB5vCmQ): A very different set up than outlined in this wiki, but the video touches on many of the implementations of Susy 2.0.  

- Create a new `.scss` file in the root of the `dev/sass` folder with a nested representation of your site's structure. SASS and Susy make it easy to nest styles in this fashion. An example:
```css
/*--------------------------------------------------------------
# Susy Grids
--------------------------------------------------------------*/

html {
  body {
    body>div {

      header {
        .site-branding {

        }/*.site-branding*/
        .site-navigation {

        }/*.site-navigation*/
      } /*header*/

      .content {

      }/*.content*/

      footer {
        .site-info {

        } /*.site-info*/
      } /*footer*/

    }/*body>div*/
  }/*body*/
}/*html*/
```
This is where site specific styles can be implemented before placing them into other modules to maintain organized code.  Be aware of the 'cascading' part of CSS when moving _styles, mixins_ and _partials_.  The `style.scss` co-ordinates the order of import and implementation of styles.  At the end of `style.scss`, import the new `.scss`.   The example below shows a file called `scStyles.scss`:
```CSS
/*--------------------------------------------------------------
# Site Styles
--------------------------------------------------------------*/
@import "scStyles";
```
