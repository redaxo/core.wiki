not yet confirmed

* /index.php -- entry point frontend

* /media/  -- uploaded media

* /assets/ -- public help files
* /assets/addons/addonname/ -- public help files of addon
* /assets/addons/addonname/plugins/pluginname/ -- public help files of plugin

* /redaxo/index.php -- entry point backend							

* /redaxo/include/generated/ -- caching files
* /redaxo/include/data/ -- private help files
* /redaxo/include/data/addons/addonname/ -- private help/backup files of "addonname"

* /redaxo/include/src/
* /redaxo/include/src/5.0/
* /redaxo/include/src/5.0/core/ -- libs, pages of 
* /redaxo/include/src/5.0/config/ -- config files of current redaxo version 
* /redaxo/include/src/5.0/addons/addonname/
* /redaxo/include/src/5.0/addons/addonname/pages/ -- pages of addon
* /redaxo/include/src/5.0/addons/addonname/lib/ -- classes, lib with autoloaded function
* /redaxo/include/src/5.0/addons/addonname/assets/ -- public help files, will be copied to public folder
* /redaxo/include/src/5.0/addons/addonname/(in/un)stall.(sql/php)
* /redaxo/include/src/5.0/addons/addonname/config.inc.php
* /redaxo/include/src/5.0/addons/addonname/package.yml -- definitions of addon like version, author, pages
