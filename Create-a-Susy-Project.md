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

- At this point the config.rb can be altered to suit any development folder structure.  I use a folder called _ for development files then write a compressed copy to the root directory at compile time:

