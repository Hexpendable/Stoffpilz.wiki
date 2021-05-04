Zuerst muss die aktuelle Version auf die Zielversion updated werden, damit die DB-Struktur zur späteren Neuinstallation kompatibel ist.
Dazu wird das entsprechende Update-Paket von [[https://www.gambio-support.de/de/version-updates/updates]] geladen und lokal entpackt.

Der Test-Shop muss "Offline" sein.

Den gesamten Inhalt des Verzeichnisses Dateien aus dem Verzeichnis Shopsystem mit WinSCP oder FileZilla per sFTP in das Hauptverzeichnis des Shops laden.
(Vorhandene Dateien überschreiben)

Update-Vorgang mit [[https://testshop.waginet.ch/gambio_updater]] starten.
Es wird nur der erste Schritt durchgeführt (PDF Creator, Filemanager etc. werden nicht installiert).

Zum Schluss neue DB Struktur und Filesystem erneut sichern
* ssh ipavixos@waginet.ch
* cd www/waginet.ch/sp
* mysqldump --host ipavixos.mysql.db.internal -u ipavixos_gambio -pP@ss4GambioDB ipavixos_gambio > ShopDB.sql
* tar cvzf Shop.tar.gz *

Alle Files, ausser "Shop.tar.gz" löschen und Verzeichnis leeren
* shopt -s extglob
* rm -rf !("Shop.tar.gz")

Datenbank leeren (löschen und neu anlegen)






