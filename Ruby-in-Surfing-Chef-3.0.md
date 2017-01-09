### Ruby
Helpful links
> [Ruby Installer for Windows](http://rubyinstaller.org/)
> [Bundler](http://bundler.io/): The best way to manage a Ruby application's gems  
> [DevKit for Windows](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/)

- If Ruby is not installed on your system, download and install from [here](http://rubyinstaller.org/):  
  Select Language > accept license > tick box beside Add Ruby executables to your PATH > Install > Finish
- Installing DevKit for Windows isn't absolutely necessary, but [suggested](https://corlewsolutions.com/articles/article-22-install-ruby-devkit-on-windows-7).  The link above outlines the installation process.  
- Once Ruby is installed, open your command line terminal:
```console
>ruby -v
ruby 2.3.3p222 (2016-11-21 revision 56859) [x64-mingw32]        ## indicates installed

>gem install rubygems-update                                    ## install rubygems-update
Fetching: rubygems-update-2.6.8.gem (100%)
Successfully installed rubygems-update-2.6.8
Parsing documentation for rubygems-update-2.6.8
Installing ri documentation for rubygems-update-2.6.8
Done installing documentation for rubygems-update after 38 seconds
1 gem installed
                                 
>gem update                                                     ## updates gems installed with Ruby
```
- Next, install Compass, Sass and Susy:
```console
>gem install compass             ## install Sass as well

Done installing documentation for sass, multi_json, compass-core, compass-import-once, chunky_png, rb-fsevent, ffi, rb-inotify, compass after 20 seconds
9 gems installed

>gem install susy

Done installing documentation for susy after 0 seconds
1 gem installed

>gem install breakpoint

Done installing documentation for sassy-maps, breakpoint after 0 seconds
2 gems installed

>gem install normalize

Done installing documentation for i18n, activesupport, builder, activemodel, arel, tzinfo, activerecord, normalize after 21 seconds
8 gems installed

>gem update                      ## install Sass as well                               
```

- Using bundler is a huge help:
 
> "Bundler provides a consistent environment for Ruby projects by tracking and installing the exact gems and versions that are needed.
> Bundler is an exit from dependency hell, and ensures that the gems you need are present in development, staging, and production."  

```console
>gem install bundler
```
- Navigate your terminal to the root directory of your project and create a Gemfile:
```console
>bundle init
```
- Open the new Gemfile and define the specific Gems and versions to use for the project:
```ruby
# frozen_string_literal: true
source "https://rubygems.org"

gem 'compass','~>1.0.3'
gem 'sass','~>3.4.23'
gem 'susy','2.2.12'
gem 'breakpoint','2.7.1'
gem 'normalize','0.0.3'

# gem "rails"
```
- Get appropriate gem metadata and versions:
```console
>bundle install
Resolving dependencies...

Bundle complete! 5 Gemfile dependencies, 21 gems now installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.

>
```
