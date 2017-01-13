#Creating the Gulpfile
> Pluginsare installed
> **gulp-plumber** will ***prevent pipes from breaking*** caused by errors from gulp plugins.  
**gulp-uglify** will ***minify js files***.  
**gulp-rename** will ***rename js files***.   
**gulp-compass** will add ***Compass and Sass support***.  
**gulp-autoprefixer** will ***prefix CSS***.  
**del** will ***delete files and folders using globs***.  
**gulp-browser-sync** will add live ***CSS reload and browser syncing***.  
A **[Glob](https://en.wikipedia.org/wiki/Glob_(programming))** is a way of ***matching patterns using wildcard characters***. 

- Install the plugins to the project file and include them in the package.json:
```console
>npm install gulp-plumber gulp-uglify gulp-rename gulp-compass gulp-autoprefixer del gulp-browser-sync --save-dev
``` 
####Glob Reference Links
https://github.com/isaacs/node-glob  
https://github.com/isaacs/minimatch  
http://www.smashingmagazine.com/2014/06/11/building-with-gulp/

###Tutorial Link
https://www.youtube.com/watch?v=jgcfEhiCkG4&list=PLv1YUP7gO_viROuRcGsDCNM-FUVgMYb_G&index=3