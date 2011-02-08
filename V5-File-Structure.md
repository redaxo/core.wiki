not yet confirmed

* /index.php -- entry point frontend

* /media/  -- uploaded media

* /assets/ -- public help files
* /assets/addons/addonname/ -- public help files of addon
* /assets/addons/addonname/plugins/pluginname/ -- public help files of plugin

* /redaxo/index.php -- entry point backend							

* /redaxo/src/ -- secure folder . no access from website

* /redaxo/src/generated/ -- caching files
* /redaxo/src/data/ -- private help files
* /redaxo/src/data/addons/addonname/ -- private help/backup files of "addonname"

* /redaxo/src/5.0/
* /redaxo/src/5.0/core/ -- libs, pages of 
* /redaxo/src/5.0/config/ -- config files of current redaxo version 
* /redaxo/src/5.0/addons/addonname/
* /redaxo/src/5.0/addons/addonname/pages/ -- pages of addon
* /redaxo/src/5.0/addons/addonname/lib/ -- classes, lib with autoloaded function
* /redaxo/src/5.0/addons/addonname/assets/ -- public help files, will be copied to public folder
* /redaxo/src/5.0/addons/addonname/(in/un)stall.(sql/php)
* /redaxo/src/5.0/addons/addonname/config.inc.php
* /redaxo/src/5.0/addons/addonname/package.yml -- definitions of addon like version, author, pages
