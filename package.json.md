### package.json

**[Info: Using a package.json](https://docs.npmjs.com/getting-started/using-a-package.json)**

- Create a *_package.json_* using the command line, in the theme's root directory:
```console
theme\root\directory> npm init
```

- Follow prompts to create a *_package.json_*. Content in parentheses is the default value if not changed. The created file can be edited later so do not worry about ommisions or mistakes - open the file in a code editor and adjust as neccessary after created.

- Install plugins into the same directory as the *_package.json_* file. Installation of *_grunt, grunt-contrib-watch, grunt-contrib-compass, grunt-contrib-uglify_* are shown below:
```console
theme\root\directory> npm install --save-dev grunt
```

- Note errors and warnings while installing each plugin and its dependencies, and update appropriately to ensure proper execution at project runtime.  This install process will create a new folder called **node_modules** containing necessary package files for the all plugins' dependencies. The nice thing about installing the plugins this way is that *_npm_* will write code to the *_package.json_* file rather than having to manually input code.  

- When cloning, moving, or sharing the theme development folder, BE SURE TO INSTALL OR REINSTALL the packages defined in the package.json file. Restart your console after the update, before issuing the grunt command.  Again as suggested above, note errors and warnings while installing each plugin and its dependencies, and update appropriately:

```console
>grunt
grunt-cli: The grunt command line interface (v1.2.0)

Fatal error: Unable to find local grunt.

If you're seeing this message, grunt hasn't been installed locally to
your project. For more information about installing and configuring grunt,
please see the Getting Started guide:

http://gruntjs.com/getting-started

>npm install
npm WARN prefer global coffee-script@1.10.0 should be installed with -g

...
```

> Previous steps regarding the *_package.json_* file, as well as the following ones about the *_gruntfile.js_*, are outlined in detail on [gruntjs.com](http://gruntjs.com/getting-started).
