###Create a Bourbon Project

- The *'sassified'* Underscores theme comes with a sass folder containing the various *SCSS* files uses to create the *CSS*.  Create a development folder called `_`, just an underscores symbol, and move the **_sass_** folder into it. (see [Understanding Underscores Folder Structure](https://github.com/Surfing-Chef/underscores-boilerplate/wiki/Understanding-Underscores-Folder-Structure)).  
- Navigate your terminal to the root directory of your project and create a new **Bourbon** project:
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

- Compass creates two folders, ***sass*** and ***stylesheets***, as well as a sparkly new `config.rb` file.  Move `_grid.scss` from the new **_sass_** folder into the ***_/sass*** folder and delete the new ***sass*** and ***stylesheets*** folders.  
- The new `config.rb` file will communicate with your project, but only with the auto-created files.  So it must be altered to implement the existing folder structure:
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
- Note the call to `config_prod.rb` to compile the development **SCSS** to deployment **CSS** in the root.  Create a new file in the root of your project called `config_prod.rb` and it should contain the following, adjust paths according to your file structure if different than above:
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
- To recap:
 - `config.rb` will use the given parameters to process and compile the projects files, into the development file structure.  
 - `config.rb` will then call `config_prod.rb` to write a compressed copy to the root directory (or another specified  location the html with look for it) using its own parameters.
- To start using your new workflow, head to the terminal, navigate to the project root directory where the `config.rb` exists and enter the following command:
```console
>bundle exec compass watch
```
- To keep things simple, this workflow omits the setting up of any live reloading scripts.