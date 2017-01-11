#Structure of a Gulp File:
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
