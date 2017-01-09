###Create a Bourbon Project

- The *'sassified'* Underscores theme comes with a sass folder containing the various *SCSS* files uses to create the *CSS*. 

- Navigate to the **sass** folder called **plugins**.
- Navigate the terminal path into the **modules** folder and install bourbon, bitters and neat:
```console
>bourbon install
Bourbon files installed to bourbon/

>bitters install
Bitters files installed to base/base

>neat install
Neat files installed to neat/

>
```
- Create a new file in the **plugins** directory called **_dir-plugins.scss** and import the installed plugins:
```css
@import "bourbon/bourbon";
@import "neat/neat";
@import "base/base";      // bitters
```

- Edit styles.scss to reflect the following:

```css
	## Galleries
--------------------------------------------------------------*/
@import "variables-site/variables-site";
@import "mixins/mixins-master";
@import "plugins/dir-plugins";

/*--------------------------------------------------------------
# Normalize
--------------------------------------------------------------*/

```

- Finally, navigate terminal to project root and run sass to watch and compile:
```console
project\root\directory>sass --watch sass/style.scss:style.css
```

- Or we can compress the CSS output:
```console
>different command to watch and compress
```