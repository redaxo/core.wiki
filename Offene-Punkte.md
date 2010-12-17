* Javascript-Dateien (jquery, standard.js) von REDAXO-Version abhängig machen
* Mediapool/Linkmap-Funktionen aus standard.js in Addon verschieben
* Problem: Abhängigkeiten von mediapool / linkmap in rex_form
* Problem: Abhängigkeiten von strucure / linkmap in der Systempage (desweitern sind $REX['START_ARTICLE_ID'], $REX['NOTFOUND_ARTICLE_ID'] und $REX['DEFAULT_TEMPLATE_ID'] jetzt eigentlich Addonspezifisch... )
* Abhängigkeiten checken: Wenn man Setup erneut durchführt will REX zuerst die Addons deinstallieren, was gegen die Abhängigkeitsregeln verstößt. Ggf. muss dies auch in 2 Phasen passieren (Alle Addons zuerst in umgekehrter Reihenfolge deinstallieren und danach in regulärer Reihenfolge wieder installieren... (fixed in 9bced2263a37f96bb274bd52253ffff720f7b2a9 )
* Uebersetzungen fuer Rechte/Optionen einpflegen