Zuerst muss die aktuelle Version auf die Zielversion updated werden, damit die DB-Struktur zur späteren Neuinstallation kompatibel ist.
Dazu wird das entsprechende Update-Paket von [[https://www.gambio-support.de/de/version-updates/updates]] geladen und lokal entpackt.

**_Der Test-Shop muss "Offline" sein._**

Den gesamten Inhalt des Verzeichnisses Dateien aus dem Verzeichnis Shopsystem mit WinSCP oder FileZilla per sFTP in das Hauptverzeichnis des Shops laden.
(Vorhandene Dateien überschreiben)

Update-Vorgang mit [[https://testshop.waginet.ch/gambio_updater]] starten.

[https://testshop.waginet.ch/gambio_updater](https://testshop.waginet.ch/gambio_updater{:target="_blank"})

[Text to display](link){:target="_blank"}

Es wird nur der erste Schritt aus der Installationsanleitung durchgeführt.<br>
(PDF Creator, Filemanager etc. werden nicht installiert).

Zum Schluss neue DB Struktur und Filesystem erneut sichern
* <code>ssh ipavixos@waginet.ch</code>
* <code>rm -f Shop.tar.gz ShopDB.sql</code>
* <code>cd www/waginet.ch/sp</code>
* <code>mysqldump --host ipavixos.mysql.db.internal -u ipavixos_gambio -pP@ss4GambioDB ipavixos_gambio > ShopDB.sql</code>
* <code>tar cvzf Shop.tar.gz *</code>

Alle Files (ausser _Shop.tar.gz_) löschen und Verzeichnis leeren
* <code>shopt -s extglob</code>
* <code>rm -rf !("Shop.tar.gz")</code>

Datenbank leeren (löschen und neu anlegen)
* <code>mysql --host ipavixos.mysql.db.internal -u ipavixos_gambio -pP@ss4GambioDB</code><br>
* <code>DROP DATABASE ipavixos_gambio;</code><br>
* <code>CREATE DATABASE ipavixos_gambio;</CODE><br>
* <code>exit;</code><br>





