#Creating the gulpfile.js

###For this project:  

|   |   |
|---|---|  
| ***gulp-plumber*** | prevent pipes from breaking caused by errors from gulp plugins |
| ***gulp-uglify*** | minify js files |
| ***gulp-rename***|ename js files|
| ***gulp-compass***|add Compass and Sass support|
| ***gulp-autoprefixer***|prefix CSS|
| ***del***|delete files and folders using globs|
| ***gulp-browser-sync***|add live ***CSS reload and browser syncing|
  
- Navigate to the project folder root and enter the following command:
```console
>npm install gulp-plumber gulp-uglify gulp-rename gulp-compass gulp-autoprefixer del gulp-browser-sync --save-dev
``` 
This installs the plugins to the project file and includes them in the package.json.  

- Now installed, the gulpfile will put the installed plugins to work:
```javascript
// REQUIRED
var gulp = require('gulp'),
    uglify = require('gulp-uglify'),
    compass = require('gulp-compass'),
    rename = require('gulp-rename');

// NAMED TASKS
// Scripts Task
gulp.task('scripts', function(){  // task called 'scripts'
  gulp.src(['_/js/**/*.js', '!_/js/**/*.min.js'])
  .pipe(rename({suffix:'.min'}))
  .pipe(uglify())
  .pipe(gulp.dest('_/js'));

});

// Compass/Sass Tasks - watch files and folders for changes
gulp.task('compass', function(){
  gulp.src('_/sass/**/*.scss')
  .pipe(compass({
    config_file: './config.rb',
    css: '_/css',
    sass: '_/sass',
    require: ['susy']
  }))
    .pipe(gulp.dest('_/css/'));
});

// Watch Task - watch files and folders for changes
gulp.task('watch', function(){
  gulp.watch('_/js/**/*.js', ['scripts']);
  gulp.watch('_/sass/**/*.scss', ['compass']);
});

// Default Task - runs specified tasks asynchronously
gulp.task('default', ['scripts', 'compass', 'watch']);
```

 
####Glob Reference Links
> **[A Glob](https://en.wikipedia.org/wiki/Glob_(programming))** is a way of ***matching patterns using wildcard characters***.
https://github.com/isaacs/node-glob  
https://github.com/isaacs/minimatch  
http://www.smashingmagazine.com/2014/06/11/building-with-gulp/

###Tutorial Link
https://www.youtube.com/watch?v=jgcfEhiCkG4&list=PLv1YUP7gO_viROuRcGsDCNM-FUVgMYb_G&index=3