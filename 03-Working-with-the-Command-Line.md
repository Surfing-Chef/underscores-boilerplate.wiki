### Working with the Command Line
The next steps - Git, Node.js, Ruby - require some use of the command line.  
I was intimidated by this at first, but its not really that complex.
There are wordpress plugins for implementing sass in wordpress themes,
but I like to know how and why things are.
Using the command line gives much more control over package installs
and updates.

If a directory path is extremely long, the following command shortens it to just a chevron.  The **cd** command will show your current directory:
```
c:\this\is\a\really\long\path\name\that\clutters\up\the\console\making\things\hard\to\read>

prompt $g
>

> cd
c:\this\is\a\really\long\path\name\that\clutters\up\the\console\makking\things\hard\to\read>
```

### Git and Github
- Sign in to your Github account.
- Create a new repository, but do not create a **README.md** or **.gitignore** at this point. Adding anything except the name at this point confuses the next steps.
- **README.md** and **.gitignore** can be created later.
- Ensure you have **[Git](https://git-scm.com/downloads)** or **[Github Desktop](https://desktop.github.com/)** installed on your computer. Be sure to click the **Use Git from the Windows Command Prompt** option.

_The following is taken from the pages of Github: [https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/]:_

- Open a new command line, and navigate into the directory of your underscores theme.  Mine is as follows:
```console
> cd C:\wamp64\www\underscores-dev\wp-content\themes\underscoresboilerplate
```

- Initialize the local directory as a Git repository:
```console
> git init
```

- Add the files in your new local repository. This stages them for the first commit. Disregard any **_LF will be replaced by CRLF..._** warnings:
```console
> git add .
```  

- Commit the files that you've staged in your local repository:
```console
> git commit -m "initial commit"
```

- In the Command prompt, add the URL for the remote repository where your local repository will be pushed.  This can be copied from the link within the repository you set up above.  Look for **Clone or download** copy the URL from there.  You might see instructions similar to these as well:
```console
git remote add origin https://github.com/YOUR-username/YOUR-repository-name.git
```

- Push the changes in your local repository to GitHub:
```console
git push origin master
```

- Create a .gitignore and save it in the root of the theme directory.  I have a Gist maintained here: [https://gist.github.com/Surfing-Chef/6d08c52b6450a7c071b92e9994ecdcf3].

- Git and Github are now ready to track changes.  Use of Github Desktop or Git Bash and the command line to track changes should be part of any development workflow. The full use potential of Git and Github is not within the scope of this document. At the very least, a version control system to track changes should be utilized. _[read more](https://www.g2crowd.com/categories/version-control-systems)_