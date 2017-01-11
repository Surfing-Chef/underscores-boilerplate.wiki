#[Bower Package Manager](https://bower.io/)

### The Tools:  *_Node.js, NPM_, Bower*
- Check if **Node** and **NPM** are installed:
```console
>npm -v            ## Version of NPM will only show if Node.js is installed.
3.10.9                           
```
- Download and install [Node.js](https://nodejs.org/en/) if necessary.  
- Check for global updates.  Always worth the time to update your workflow before starting a new project:
```console
## NPM ##
>npm update -g npm          ## node-package-manager
>npm list -g --depth=0      ## simple list of globally installed packages
>npm install -g npm-check   ## installs a package update checker
>npm-check -g               ## shows npm packages requiring updates
>npm-check -gu              ## shows npm packages requiring updates with interative options to update
```  
- Check if **Bower** is installed:
```console
>bower -v
1.8.0                          
```
- Install Bower globally from the command line if necessary: `npm install -g bower`
- Navigate into the project root folder and create a Bower config file:  
- Create a `bower.json` file using the command line, in the theme's root directory:
```console
theme\root\directory> bower init
```
- Follow prompts to create a `bower.json` file. The default values are fine if not changed. The created file can be edited later so do not worry about ommisions or mistakes - open the file in a code editor and adjust as neccessary after created.
