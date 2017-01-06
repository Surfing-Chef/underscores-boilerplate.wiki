### WordPress
**[Info: WordPress](https://wordpress.org/)**
- Create *_underscores-dev_* folder and install fresh copy of WordPress.
- Change timezone, set tagline etc on dashboard.
- Download the latest [test data](https://wpcom-themes.svn.automattic.com/demo/theme-unit-test-data.xml). Or use [WP Test](https://github.com/poststatus/wptest). **At time of preparing this document *WP Test* had a path error in the xml causing media install issues.  There is a [fix listed in the issues](https://github.com/poststatus/wptest/issues/55).**
- Activate *_WordPress Import_*: `Tools > Import > WordPress > Install Now`.
- Once installed, click `Run Imported > Choose File`.
- Navigate to the downloaded *_theme-unit-test-data.xml_* and click `Upload file and import`.
- Under `Import Attachments`, check the `Download and import file attachments` box and click `submit`.
- Your WordPress database is now populated with data that will allow your site to display all the content necessary for most design and development needs.
- Some developers choose to uninstall and delete all plugins, posts, comments, and pages prior to installing the test-data as it eliminates a few inconsistencies in content.