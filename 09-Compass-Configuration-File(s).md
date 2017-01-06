### Compass Configuration File(s)
#### [Compass Core Framework](http://compass-style.org/)

- Create a new file in the theme root directory called `config.rb`.  Add the following lines of code and save it:
```ruby
## DEVELOPMENT

# Compass plugins
require 'susy'

# Compass Configuration Properties
http_path = '/'
css_dir = 'dev/css'
sass_dir = 'dev/sass'
javascript_dir = 'dev/js'
fonts_dir = 'fonts'
images_dir = 'img'

line_comments = true
output_style = :expanded

project_type = :stand_alone
preferred_syntax = :scss
relative_assets = true

# Calls config_prod.rb to create a compressed production version
on_stylesheet_saved do
  `compass compile -c config_prod.rb --force`
end
```

- Create a new file in the theme root directory called `config_prod.rb`.  Add the following lines of code and save it:
```ruby
# PRODUCTION
require 'susy'

# Compass Configuration Properties
http_path = '/'
css_dir = '.'
sass_dir = 'dev/sass'
javascript_dir = 'dev/js'
fonts_dir = 'fonts'
images_dir = 'img'

line_comments = false
output_style = :compressed

project_type = :stand_alone
preferred_syntax = :scss
relative_assets = true
```
Now when `config.rb` is executed and creates the development files, `config_prod.rb` will generate the production file(s);
- Back in the `grunt.js` file, make the following additions:
- load the *_grunt-contrib-compass_* plugin
```javascript
...
  // Load Tasks
  grunt.loadNpmTasks('grunt-contrib-uglify');
  grunt.loadNpmTasks('grunt-contrib-compass');
  grunt.loadNpmTasks('grunt-contrib-watch');

```

- add a *_compass_* task to the following lines of code in `grunt.js` after the *_uglify_* task: 
```javascript
    }, // uglify

    compass: {
      dev: {
        options: {
          config: 'config.rb'
        } //options
      } //dev
    }, // compass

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

    watch: {

      }, // scripts
      sass: {
        files: ['dev/sass/*', 'dev/sass/*/*.scss' ],
        tasks: ['compass:dev']
      }, // sass
 ```
 
 - Now when any changes are made in the development `SCSS` files, a new development CSS file is made, including comments indicating the SCSS sources, as well as a *_minified_* version in the root directory resulting in smaller file size and faster loading when distributed.
 

```