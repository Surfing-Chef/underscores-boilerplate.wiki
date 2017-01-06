### Automation
#### [grunt-contrib-watch](https://github.com/gruntjs/grunt-contrib-watch)

- load the watch plugin, and create a watch task:
```javascript
module.exports = function(grunt) {
  // Load Tasks
  grunt.loadNpmTasks('grunt-contrib-uglify');
  grunt.loadNpmTasks('grunt-contrib-watch');  // load watch package
  ...
    }, // uglify                
    watch: {                    // comma seperated, new watch task object,
      files: ['dev/js/*.js'],
      tasks: ['uglify']
    } // watch
  }); // grunt.initConfig
}; // module.exports

```

- Run grunt watch in terminal. It waits to detect changes:
```console
>grunt watch
Running "watch" task
Waiting...
```

- Upon detecting changes in the specified file(s), the *_watch_* task will execute the attached task, *_uglify_*
```console
>> File "dev\js\script.js" changed.
Running "uglify:my_target" (uglify) task
>> 3 files created.

Done.
Completed in 1.462s at Sat Dec 31 2016 15:15:54 GMT-0800 (Pacific Standard Time) - Waiting...
```

- *_`<Ctrl>-C`_* pressed twice  will cancel the task:
```console
^CTerminate batch job (Y/N)?
^C
>
```

#### default task(s)
```javascript
...
    } // watch      
  }); // grunt.initConfig

  // Register default task(s)
  grunt.registerTask('default', 'watch');

}; // module.exports
```

- A registered default task or list of tasks run when the grunt command is entered in the terminal:
```console
>grunt
Running "watch" task
Waiting...
```

#### reloading a browser on save
- Create an *_options_* object and a *_scripts_* object in the *_watch_* task.  Move the *_files_* and *_tasks_* objects into the new *_scripts_* object.
```javascript
...
    watch: {
      options: { livereload: true },
      scripts: {
        files: ['dev/js/*.js'],
        tasks: ['uglify']
      }
    } // watch
```

- Open footer.php from the theme's root directory, and add the following code just before the closing body tag:
```html
...
  <script src="http://localhost:35729/livereload.js"></script>
 </body>
</html>   
```

- After restarting the terminal and running *_grunt_* command, load the Underscores Wordpress site into a browser, or refresh it if loaded. Add the following to the end of *_header.php_*, after the `div.site-content` and save your changes:
```html
...
	<div id="content" class="site-content">
	<h1>TEST TEXT to delete after testing</h1><!-- added new , delete after testing -->
```

- The browser should have automatically updated itself
