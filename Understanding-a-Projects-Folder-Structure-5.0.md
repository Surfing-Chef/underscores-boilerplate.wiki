###Understanding Underscores Folder Structure 5.0
- The Sass files are all located in the sass folder.  All development files are organized in the `_` folder. So the path to my sass files is `../_/sass/**/*.scss`.  Listing of key files/folders:
```console
<..>
    <_>
        <bower_components>
        <css>
        <fonts>
        <images>
        <js>
        <sass>
            <other>
            <scss>
            <subfolders>
            _normalize.scss
            _style.scss
        bower.json
    <Other>
    <WordPress>
    <Folders>
    .gitignore
    config.rb
    style.css
>

```
- The `config.rb` file will look at this structure and compile all the **scss** files contained in the **sass* folder as well as its subfolders, based on nested imports.  So `style.scss` imports all the content from other **scss** files, some of which contain imports of their own. It is then compiled into **CSS** and sent to the **CSS** folder.  The `config_prod.rb` will also compile in the same way, but send it to the root directory. 
- At deployment time, only the development files need to be held back from the server:  the `_` folder,  its contents, as well as `config.rb` and its counterpart, `config_prod.rb`.  
