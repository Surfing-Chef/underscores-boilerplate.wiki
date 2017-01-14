#About 5.0
> A detailed description of Surfing-Chef-5.0 - a build system similar to Surfing-Chef-3.0 but implementing the Gulp task runner.

####The Surfing-Chef-5.0 branch builds a workflow that implements Compass, Sass, Susy and Gulp.

- Use the steps outlined above - WordPress, Underscores, Command Line, Git and GitHub
or
- You can grab the master from this repository if starting a new project.

#### Getting Ready:  *_Node.js, NPM_, Ruby and Compass*
- Check if **Node**, **NPM** and **Ruby** are installed:
```console
>npm -v            ## Version of NPM will show if Node.js is installed.
3.10.9                           

>ruby -v
ruby 2.3.3p222 (2016-11-21 revision 56859) [x64-mingw32]
```

- Check for global updates.  Always worth the time to update your workflow before starting a new project:
```console
## NPM ##
>npm update -g npm          ## node-package-manager
>npm list -g --depth=0      ## simple list of globally installed packages
>npm install -g npm-check   ## installs a package update checker
>npm-check -g               ## shows npm packages requiring updates
>npm-check -gu              ## shows npm packages requiring updates with interative options to update

## Ruby ##
>gem update --system        ## check Ruby is up to date
>gem list                   ## list locally installed gems
>gem outdated               ## list locally installed gems with newer versions
>gem update GEMNAME --pre   ## updates installed gem with newest version
```

- Download and install [Node.js](https://nodejs.org/en/) and/or [Ruby](https://rubyinstaller.org/) if necessary. 
 
#### Bookmarks:  
[Video Tutorial](https://www.youtube.com/watch?v=Oehs2H95a6E)  
[Susy Tutorial](https://zellwk.com/blog/susy2-tutorial/)  
[CSS Tricks Gulp Tutorial](https://css-tricks.com/gulp-for-beginners/)  
[Sitepoint bssic Underscores Gulp](https://www.sitepoint.com/wordpress-theme-automation-with-gulp/)



