not yet confirmed . will be automatically confirmed at Wed. 02(m)-09(d)-2011 - 11:30 am

# JAN Vorschlag

* /index.php -- entry point frontend

* /media/  -- uploaded media

* /public/ -- public help files
* /public/addons/addonname/ -- public help files of addon
* /public/addons/addonname/plugins/pluginname/ -- public help files of plugin

* /redaxo/ -- secure folder . no access from website except index.php
* /redaxo/index.php -- entry point backend							

* /redaxo/generated/ -- caching files
* /redaxo/private/ -- private help files
* /redaxo/private/addons/addonname/ -- private help/backup files of "addonname"

* /redaxo/src/5.0/
* /redaxo/src/5.0/core/ -- libs, pages of 
* /redaxo/src/5.0/config/ -- config files of current redaxo version 
* /redaxo/src/5.0/addons/addonname/
* /redaxo/src/5.0/addons/addonname/pages/ -- pages of addon
* /redaxo/src/5.0/addons/addonname/lib/ -- classes, lib with autoloaded function
* /redaxo/src/5.0/addons/addonname/public/ -- public help files, will be copied to public folder
* /redaxo/src/5.0/addons/addonname/private/ -- private help files, will be copied to private folder
* /redaxo/src/5.0/addons/addonname/(in/un)stall.(sql/php)
* /redaxo/src/5.0/addons/addonname/config.inc.php
* /redaxo/src/5.0/addons/addonname/package.yml -- definitions of addon like version, author, pages


# MARKUS Vorschlag

* /index.php -- entry point frontend

* /media/  -- uploaded media

* /backend_media/ -- public help files
* /backend_media/addons/addonname/ -- public help files of addon
* /backend_media/addons/addonname/plugins/pluginname/ -- public help files of plugin

* /redaxo/ -- secure folder . no access from website except index.php
* /redaxo/index.php -- entry point backend							

* /redaxo/generated/ -- caching files
* /redaxo/data/ -- core data
* /redaxo/backup/ -- backup data
* /redaxo/data/addons/addonname/  -- addon data

* /redaxo/src/5.0/
* /redaxo/src/5.0/core/ -- libs, pages of 
* /redaxo/src/5.0/config/ -- config files of current redaxo version 
* /redaxo/src/5.0/addons/addonname/
* /redaxo/src/5.0/addons/addonname/pages/ -- pages of addon
* /redaxo/src/5.0/addons/addonname/lib/ -- classes, lib with autoloaded function
* /redaxo/src/5.0/addons/addonname/public/ -- public help files, will be copied to public folder
* /redaxo/src/5.0/addons/addonname/private/ -- private help files, will be copied to private folder
* /redaxo/src/5.0/addons/addonname/(in/un)stall.(sql/php)
* /redaxo/src/5.0/addons/addonname/config.inc.php
* /redaxo/src/5.0/addons/addonname/package.yml -- definitions of addon like version, author, pages
