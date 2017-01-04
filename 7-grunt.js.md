### grunt.js

- create a gruntfile.js starting with an uglify task to minify JavaScript files:
```javascript
// Wrapper function
module.exports = function(grunt) {
  // Load plugins
  grunt.loadNpmTasks('grunt-contrib-uglify');
  // Project configuration
  grunt.initConfig({
    // Create comma, separated, tasks
    uglify: {  // task
      my_target: { // target
        files: {
          'js/customizer.js': ['dev/js/customizer.js'],
          'js/navigation.js': ['dev/js/navigation.js'],
          'js/skip-link-focus-fix.js': ['dev/js/skip-link-focus-fix.js']
        } // files
      } // my_target
    } // uglify
  }); // grunt.initConfig
}; // module.exports
```

- Run a grunt command to test the new uglify task which should create compressed versions of the javascript files specified in the gruntfile.js:
```console
> grunt uglify
Running "uglify:my_target" (uglify) task
>> 3 files created.
```