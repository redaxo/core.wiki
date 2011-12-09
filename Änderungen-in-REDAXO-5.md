*_Hinweis: Die Liste ist noch nicht vollständig, auch können sich hier genannte Dinge bis zum Release noch ändern!_*

h3. Kompatibilität

In REDAXO 5 hat sich einiges geändert. Um den Umstieg leichter zu gestalten und "alte" AddOns lauffähig zu machen, gibt es ein "compat" Addon mit den beiden PlugIns "4.x" und "3.x". Dadurch kann man zukünftig selbst entscheiden, bis wohin man die Kompatibilität haben möchte. Die (bisher) hier genannten Änderungen werden vollständig durch das "4.x"-PlugIn unterstützt.

h3. $REX

Die globale Variable $REX wurde entfernt. Im Allgemeinen wurde sie ersetzt durch die statische Klasse "rex", viele Dinge aus $REX werden nun aber an anderen Stellen gelagert. AddOn-spezifische Dinge sollten zum Beispiel direkt in den neuen AddOn-Objekten gelagert werden (siehe unten). Möchte man aber mal etwas modulübergreifend zwischenlagern o. ä., dann kann man dafür durchaus die Methoden @rex::setProperty()@ und @rex::getProperty()@ verwenden.

|_. REDAXO 4 |_. REDAXO 5 |
| $REX['SERVER'] etc. | rex::getProperty('server')<br /> rex::setProperty('server', $value) |
| $REX['REDAXO'] | rex::isBackend() |
| $REX['CUR_CLANG'] |rex_clang::getId() |
| $REX['CLANG'] | rex_clang::getAll() |
| $REX['MOD_REWRITE'] | _existiert nicht mehr_ |
| $REX['TABLE_PREFIX'] | rex::getTablePrefix()<br /> rex::getTable($table) _(ergibt: 'rex_'.$table)_ |
| $REX['USER']<br /> $REX['USER']->hasPerm('myperm[]') | rex::getUser()<br /> rex::getUser()->hasPerm('myperm[]') |
| $REX['PERM'][] = 'myperm[]' | rex_perm::register('myperm[]', $name = null)<br />_zweiter (optionaler) Parameter ist ein Bezeichner, der in der Rechteverwaltung erscheint_ |
| $REX['EXTPERM'][] = 'myperm[]' | rex_perm::register('myperm[]', $name = null, rex_perm::OPTIONS) |
| $REX['EXTRAPERM'][] = 'myperm[]' | rex_perm::register('myperm[]', $name = null, rex_perm::EXTRAS) |
| $REX['HTDOCS_PATH']<br /> $REX['INCLUDE_PATH']<br /> $REX['FRONTEND_PATH']<br /> $REX['MEDIAFOLDER']<br /> $REX['FRONTEND_FILE'] | rex_path (siehe [[hier|V5 File Structure]]) |
| $REX['ADDON'] | rex_addon bzw. rex_plugin (siehe unten) |

h3. Funktionen und Klassen

|_. REDAXO 4 |_. REDAXO 5 |
| OOArticle<br /> OOCategory<br /> OOMedia<br /> OOMediaCategory<br />rex_navigation | rex_ooArticle<br /> rex_ooCategory<br /> rex_ooMedia<br /> rex_ooMediaCategory<br />rex_ooNavigation |
| rex_register_extension()<br /> rex_register_extension_point() | rex_extension::register()<br /> rex_extension::registerPoint() |
| rex_put_file_contents() | rex_file::put()<br /> rex_file::putCache() _(JSON-formatiert)_ <br /> rex_file::putConfig() _(YAML-formatiert)_ |
| rex_get_file_contents() | rex_file::get()<br /> rex_file::getCache()<br /> rex_file::getConfig() |
| rex_replace_dynamic_contents() | _Existiert nicht mehr, da dynamische Inhalte in eigenen Dateien gespeichert werden sollen_ |
| rex_deleteDir()<br /> rex_deleteFiles()<br /> rex_createDir()<br />rex_copyDir() | rex_dir::delete()<br /> rex_dir::deleteFiles()<br /> rex_dir::create()<br /> rex_dir::copy() |
| rex_send_file()<br /> rex_send_resource()<br /> rex_send_article()<br /> rex_send_content() | rex_response::sendFile()<br /> rex_response::sendResource()<br /> rex_response::sendArticle()<br /> rex_response::sendContent() |
| $I18N->msg()<br />rex_translate() | rex_i18n::msg()<br />rex_i18n::translate() |
| rex_lang_is_utf8() | _Existiert nicht mehr, da REDAXO 5 immer UTF8 verwendet_ |
| rex_create_lang() | _Existiert nicht mehr, da rex_i18n nun statisch ist_ |
| OOAddon::getProperty($addon, $property)<br /> OOAddon::isAvailable($addon)<br /> OOPlugin::isInstalled($addon, $plugin)<br /> _etc._ | rex_addon::get($addon)->getProperty($property)<br /> rex_addon::get($addon)->isAvailable()<br /> rex_plugin::get($addon, $plugin)->isInstalled()<br /> _etc._ |
| rex_hasBackendSession() | rex_backend_login::hasSession() |

h3. rex_sql

|_. REDAXO 4 |_. REDAXO 5 |
|$sql->setWhere('myid="35" OR abc="zdf"') | $sql->setWhere('myid = :id OR abc = :abc', array(':id' => 3, ':abc' => 'zdf')) oder $sql->setWhere(array('id' => 3, 'abc' => 'zdf'))|
| $sql->setQuery('UPDATE rex_table SET a="$i" WHERE myid="35" ') | $sql->setQuery('UPDATE rex_table SET a=? WHERE myid="35" ', array($i))|
| $sql->setQuery('SELECT * FROM rex_table WHERE col_str = "$adf" and col_int = "4"') | $sql->setQuery('SELECT * FROM rex_table WHERE col_str = :mystr and col_int = :myint', array(':mystr' => $adf, ':myint' => 4))|

h3. Packages (AddOns/PlugIns)

Package ist der neue gemeinsame Oberbegriff für AddOns und PlugIns.

Die statischen Package-Informationen, wie Version, Autor etc. sollten statt in der config.inc.php, in der neuen package.yml stehen. In dieser Datei kann auch angegeben werden, welche REDAXO-Version, welche PHP-Extensions oder welche AddOns und PlugIns benötigt werden (wird automatisch überprüft). Beispiel:

bc.. name: Dashboard
version: '1.3'
author: Markus Staab
supportpage: forum.redaxo.de
perm: be_dashboard[]
navigation:
  block: system
  
requires:
  redaxo:
    version: '5.0'
  php
    min-version: '5.3.4'
    extensions: [gd, xml]
  addons:
    structure:
      version: '1.0'
      plugins:
        content:
          min-version: '1.3'
    modules:
      min-version: '1.0'  
      max-version: '1.1'

p. Es können aber auch weiterhin Package-Informationen in der config.inc.php gesetzt werden, aber nicht mehr über $REX['ADDON'], sondern über die neue package api. Das aktuelle Objekt (rex_addon oder rex_plugin) ist in den Dateien (config.inc.php, install.inc.php, pages/index.inc.php etc.) über $this erreichbar.

Beispiel config.inc.php:

bc. $this->setProperty('author', 'Markus Staab');

Beispiel install.inc.php:

bc.. $error = '';

// Überprüfungen

if($error)
  $this->setProperty('installmsg', $error);
else
  $this->setProperty('install', true);

p. Innerhalb von Klassen und Funktionen, wo das Package nicht über $this zur Verfügung steht, kann so auf die Daten zugegriffen werden:

bc. $name = rex_addon::get('myaddon')->getProperty('name');

Alle Dateien (package.yml, config.inc.php, install.inc.php, uninstall.inc.php etc.) sind optional.

Dadurch, dass die Dateien aus den Objekten heraus eingebunden werden (damit $this zur Verfügung steht), sind globale Variablen nicht mehr automatisch verfügbar. 

Der Klassenordner ("classes") heißt jetzt "lib". Die Klassen in diesem Ordner (und Unterordnern) müssen nicht mehr manuell über include/require eingebunden werden, dies übernimmt das autoloading bei Bedarf automatisch.

Die Sprachdateien im "lang"-Ordner werden automatisch dem Sprachkatalog hinzugefügt.

Der "files"-Ordner in der REDAXO-Root-Ebene wurde aufgeteilt, die Dateien des Medienpools liegen nun im "media"-Ordner, für die Dateien der AddOns/PlugIns gibt es den "assets"-Ordner. Dementsprechend muss der ehemalige "files"-Ordner innerhalb der Packages nun "assets" heißen.

Die layout/top.php und layout/bottom.php werden automatisch eingebunden.

Die Dateien im AddOn-, bzw. PlugIn-Ordner sollten nicht mehr verändert werden, um automatische Updates zu ermöglichen. Konfigurationswerte können über die neue rex_config in der Datenbank gespeichert werden (werden gecacht):

bc.. rex_config::set($addon, $key, $value);
$value = rex_config::get($addon, $key);

// alternativ über das Package-Objekt:
rex_addon::get($addon)->setConfig($key, $value);
$value = rex_addon::get($addon)->getConfig($key);

// oder falls das Package-Objekt über $this erreichbar ist (config.inc.php etc.):
$this->setConfig($key, $value);
$value = $this->getConfig($key);

p. Des Weiteren können Daten im Ordner "redaxo/data/addons/$addonName" abgelegt werden, der Pfad ist über @rex_path::addonData($addon)@ und @rex_addon::get($addon)->getDataPath()@, bzw. @$this->getDataPath()@ erreichbar.

Wenn man seine AddOns nicht sofort anpassen möchte, bietet es sich an, zumindest die folgende package.yml hinzuzufügen. Dadurch kann das AddOn nur installiert werden, wenn REDAXO im Kompatibilitätsmodus läuft.

bc. requires:
  addons:
    compat:
      plugins:
        4.x:
          min-version: '1.0'