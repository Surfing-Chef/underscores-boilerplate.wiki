###Create a Susy Project

- Navigate your terminal to the root directory of your project and create a new Susy project
```console
>compass create ..\root\directory -r susy -u susy
directory sass/
directory stylesheets/
   create config.rb
   create sass/style.scss
   create sass/_grids.scss
    write stylesheets/style.css

*********************************************************************
Congratulations! Your compass project has been created.

You may now add and edit sass stylesheets in the sass subdirectory of your project.

Sass files beginning with an underscore are called partials and won't be
compiled to CSS, but they can be imported into other sass stylesheets.

You can configure your project by editing the config.rb configuration file.

You must compile your sass stylesheets into CSS when they change.
This can be done in one of the following ways:
  1. To compile on demand:
     compass compile [path/to/project]
  2. To monitor your project for changes and automatically recompile:
     compass watch [path/to/project]

More Resources:
  * Website: http://compass-style.org/
  * Sass: http://sass-lang.com
  * Community: http://groups.google.com/group/compass-users/


Welcome to Susy! Check out the full documentation online:

    http://susy.oddbird.net/

To import your new stylesheets add the following lines of HTML (or equivalent) to your webpage:
<head>
  <link href="/stylesheets/style.css" rel="stylesheet" type="text/css" />
</head>
>
```

- At this point the `config.rb` has been created.  It will communicate with your project, but only the auto created files.   I create a development folder called "_", the underscores symbol. (see [Understanding Underscores Folder Structure](https://github.com/Surfing-Chef/underscores-boilerplate/wiki/Understanding-Underscores-Folder-Structure)). So the `config.rb` gets altered to implement this 'rerouting'.  :
```ruby
# Development config

require 'susy'
require 'compass/import-once/activate'
# Require any additional compass plugins here.


# Set this to the root of your project when deployed:
http_path = "/"
css_dir = "_/css"
sass_dir = "_/sass"
#javascripts_dir = "_/javascripts"
#images_dir = "_/images"

output_style = :expanded
line_comments = true

project_type = :stand_alone
preferred_syntax = :scss
relative_assets = true

# Calls config_prod.rb to create a compressed production version
on_stylesheet_saved do
  `compass compile -c config_prod.rb --force`
end

```
- Note the call to config_prod.rb to compile the development SCSS to deployment CSS in the root.  Create a new file in the root of your project called config_prod.rb and it should contain the following, adjust paths according to your file structure:
```ruby
# Deployment config
require 'susy'

# Compass Configuration Properties
http_path = '/'
css_dir = '.'
sass_dir = '_/sass'
#javascripts_dir = '_/js'
#images_dir = '_/images'

output_style = :compressed
line_comments = false

project_type = :stand_alone
preferred_syntax = :scss
relative_assets = true
```
First, `config.rb` will use the given parameters to process and compile the projects files, into the development file structure.  It will then call `config_prod.rb` to  write a compressed copy to the root directory or another specified  location the html with look.
