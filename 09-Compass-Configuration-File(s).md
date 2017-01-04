### Compass Configuration File(s)
#### [Compass Core Framework](http://compass-style.org/)

- Create a new file in the theme root directory called *_config.rb_*
- Add the following lines of code and save it:
```ruby
# Compass Configuration Properties
css_dir = 'dev/css'
sass_dir = 'dev/sass'
javascript_dir = 'dev/js'
output_style = :nested
```

- Back in the *_grunt.js_* file, make the following additions:
- load the *_grunt-contrib-compass_* plugin
```javascript
...
  // Load Tasks
  grunt.loadNpmTasks('grunt-contrib-uglify');
  grunt.loadNpmTasks('grunt-contrib-compass');
  grunt.loadNpmTasks('grunt-contrib-watch');

```

- add a *_compass_* task to the following lines of code in *_grunt.js_*: 
```javascript
...
    }, // uglify

    compass: {
      dev: {
        options: {
          config: 'config.rb'
        } //options
      } //dev
    }, // compass
...
    watch: {
      options: { livereload: true },
      scripts: {
        files: ['dev/js/*.js'],
        tasks: ['uglify']
      }, // scripts
      sass: {
        files: ['dev/sass/*.scss'],
        tasks: ['compass:dev']
      }, // sass
```

- add instructions into the *_watch_* task to execute the *_compass_* task
```javascript
...
    watch: {
...
      }, // scripts
      sass: {
        files: ['dev/sass/*/*.scss'],
        tasks: ['compass:dev']
      }, // sass
 ...
 ```
 
 - Now when any changes are made in the development SCSS files, a new development CSS file is made, including comments indicating the SCSS sources.  This development CSS can then be minified with other plugins and saved to the root directory resulting in smaller file size and faster loading.
 
-  Alternatively, changing the *_css_dir_* and *_output_style_* properties in the *_config.rb_* will eliminate the extra steps above and extraneous processing. :
```ruby
css_dir = '.'
sass_dir = 'dev/sass'
javascript_dir = 'dev/js'
output_style = :nested
```