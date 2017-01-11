#About 5.0
> A detailed description of Surfing-Chef-5.0 which outlines a Gulp workflow or build-system while comparing it to Grunt.

> Build System: a collection of tasks, or task runners, that automate repetitive work.

##Main Components of a Front-End Workflow:
- Package Managers automate package managers and libraries used in the development environment - installation, upgrading, removal, dependencies  
  - Bower, NPM
- Preprocessors add additional features and an optimized syntax that compile into its native language
  - CSS - Sass, Less
  - JavaScript - CoffeeScript, Typescript
  - HTML = HAML, Jade, Markdown, Slim
- Task Runners and Build Tools 
  - Gulp, Grunt

###Structure of a Gulp File:
```javascript
// Required Modules - declare required dependencies
var gulp = require('gulp');
var gulp = require('gulp-uglify');

// Named Tasks - compression, copying, deployment build
gulp.task('scripts', function(){  // task called 'scripts'
  // code
});

// Watch Task - watch files and folders for changes
gulp.task('watch', function(){
  gulp.watch('app/js/**/*.js', ['scripts']);  // watch a task called 'scripts'
});

// Default Task - runs both 'scripts' and 'watch' tasks asynchronously, at the same time
gulp.task('default', ['scripts', 'watch']);

```
- Command to run named tasks: `gulp <task name>`
- Command to run default task: `gulp`

###Gulp vs Grunt
|   | Gulp  | Grunt  |
|---|---|---|---|---|
| Learning Curve  | easier to learn and maintain  | steeper learning curve  |
|   |  code over configuration | relies on a lot of configuration, verbose syntax  |
| Speed  | faster  | possibly slower  |
|   |  uses streams | writes to temp files  |


[Video Tutorial](https://www.youtube.com/watch?v=LmdT2zhFmn4)

