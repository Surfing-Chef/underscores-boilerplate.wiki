#Gulp Install and Configuration
> **Gulp** is the ***streaming build system***.

- Check if **Gulp** is installed globally:
```console
>npm list -g --depth=0
C:\Users\Surfing-Chef\AppData\Roaming\npm
+-- bower@1.8.0
+-- browserify@13.3.0
+-- coffee-script@1.12.2
+-- grunt-cli@1.2.0
+-- gulp@3.9.1
+-- gulp-coffee@2.3.3
+-- gulp-sass@3.1.0
+-- npm-check@5.4.0
+-- npm-check-updates@2.8.9
`-- npm-install-peers@1.0.1-rc.3
>                         
```

- Install **Gulp** globally from the command line if necessary: `>npm install -g gulp`
- Navigate into the project root folder and create a `package.json` file using the command line:
```console
>npm init
```
- Follow prompts to create a `package.json` file. The default values are fine if not changed. The created file can be edited later so do not worry about ommisions or mistakes - open the file in a code editor and adjust as necessary after the file is created.

- Install Gulp to the project:
```console
>npm install gulp --save-dev
```
- Create a `gulpfile.js` in the project root directory
 
