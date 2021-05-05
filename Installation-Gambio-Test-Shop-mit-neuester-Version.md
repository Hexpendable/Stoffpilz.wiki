Installations-Archiv (Vollversion) von [[https://www.gambio-support.de/de/version-updates/updates]] laden und lokal entpacken.

Installation gemäss Installationsanleitung (PDF) aus dem Archiv durchführen.
(Komplette Installation, inkl. PDF Creator und Filkemanager)

Kontrolle: [[https://testshop.waginet.ch]]

Testshop _**Offline**_ setzen.

### 1. SSH-Session zum Testshop öffnen und ins Hauptverzeichnis wechseln
<code>ssh ipavixos@waginet.ch</code><br>
<code>cd www/waginet.ch/sp</code><br>

### 2. Installationsverzeichnis löschen
<code>rm -rf gambio_installer</code><br>

### 3. Datenbank Sicherung entpacken und DB restoren
<code>tar xvzf Shop.tar.gz ShopDB.sql</code><br>
<code>mysql --host ipavixos.mysql.db.internal -u ipavixos_gambio -pP@ss4GambioDB ipavixos_gambio < ShopDB.sql</code><br>

### 4. Bilder und Shopdaten restoren
_Shop-Bilder: _<code>tar xvzf Shop.tar.gz images/</code><br>
_Aktuelle AGB's: _<code>tar xvzf Shop.tar.gz media/content/AGB.pdf</code><br>
_E-Mail Attachments: _<code>tar xvzf Shop.tar.gz uploads/attachments/\*.pdf</code><br>
_Rechnungen: _<code>tar xvzf Shop.tar.gz export/invoice/\*.pdf</code><br>
_Lieferscheine: _<code>tar xvzf Shop.tar.gz export/packingslip/\*.pdf</code><br>

### 5. Konfigurationsdateien auf ReadOnly setzen
<code>chmod 444 admin/includes/configure.org.php</code><br>
<code>chmod 444 admin/includes/configure.php</code><br>
<code>chmod 444 includes/configure.org.php</code><br>
<code>chmod 444 includes/configure.php</code><br>
