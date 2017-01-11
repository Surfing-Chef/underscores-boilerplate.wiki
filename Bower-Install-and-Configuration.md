#[Bower Install and Configuration](https://bower.io/)

- **[Bower](https://bower.io/)** is going to manage the front-end dependencies of the projects
- Check if **Bower** is installed:
```console
>bower -v
1.8.0                          
```
- Install **Bower** globally from the command line if necessary: `npm install -g bower`
- Navigate into the project root folder and create a Bower config file:  
- Create a `bower.json` file using the command line, in the theme's root directory:
```console
theme\root\directory> bower init
```
- Follow prompts to create a `bower.json` file. The default values are fine if not changed. The created file can be edited later so do not worry about ommisions or mistakes - open the file in a code editor and adjust as neccessary after created.
- Install packages, automatically writing to `bower.json`
 
