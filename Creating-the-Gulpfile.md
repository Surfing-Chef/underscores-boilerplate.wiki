#Creating the Gulpfile
Plugins are installed into the project file and automatically added into the package.json file as dev-dependents.  
| **gulp-plumber** | ***prevent pipes from breaking*** caused by errors from gulp plugins |
| **gulp-uglify**|***minify js files|
| **gulp-rename**|***rename js files|
| **gulp-compass**|add ***Compass and Sass support|
| **gulp-autoprefixer**|***prefix CSS|
| **del**|***delete files and folders using globs|
| **gulp-browser-sync**|add live ***CSS reload and browser syncing|
 
  
- Navigate to the project folder root and enter the following command:
```console
>npm install gulp-plumber gulp-uglify gulp-rename gulp-compass gulp-autoprefixer del gulp-browser-sync --save-dev
``` 
This installs the plugins to the project file and includes them in the package.json.  

 
####Glob Reference Links
> **[A Glob](https://en.wikipedia.org/wiki/Glob_(programming))** is a way of ***matching patterns using wildcard characters***.
https://github.com/isaacs/node-glob  
https://github.com/isaacs/minimatch  
http://www.smashingmagazine.com/2014/06/11/building-with-gulp/

###Tutorial Link
https://www.youtube.com/watch?v=jgcfEhiCkG4&list=PLv1YUP7gO_viROuRcGsDCNM-FUVgMYb_G&index=3