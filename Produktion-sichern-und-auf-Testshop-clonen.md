### 1. Shop(s) offline setzen
Web-Shop im Gambio Admin Bereich ''offline'' setzen.<br>
(DB-Updates während Kopiervorgang verhindern)

### 2. Start SSH-Terminal Verbindung (PUTTY)
<code>ssh stoffp3@stoffpilz.ch</code>
(Passwort in Dashlane)<br>
Verzeichnis wechseln:<code>cd www/stoffpilz.ch</code>

### 3. Datenbank sichern
<code>mysqldump --host stoffp3.mysql.db.internal -u stoffp3_g4mbio -pEI7EUEMQ<br>
stoffp3_g4mbio > ShopDB.sql</code> 

### 4. Shopdaten sichern
<code>tar cvzf Shop.tar.gz *</code>

### 5. Alte Daten im Testsystem löschen
<code>ssh ipavixos@waginet.ch rm -rf www/waginet.ch/sp/*</code><br>
(Verzeichnis wird komplett geleert)

### 6. Sicherungen ins Testsystem kopieren
<code>scp Shop.tar.gz ipavixos@waginet.ch:www/waginet.ch/sp</code><br>
(ShopDB.sql ist im Archiv enthalten und muss nicht separat kopiert werden)

### 7. SSH-Terminal Verbindung wechseln zum Testsystem
Produktion verlassen:<code>exit</code><br>
Login im Testsystem:<code>ssh ipavixos@waginet.ch</code><br>
Verzeichnis wechseln:<code>cd www/waginet.ch/sp</code>

### 8. Sicherung entpacken und DB restoren
Sicherung entpacken<br>
<code>tar xvzf Shop.tar.gz</code><br>

Datenbank leeren und neu anlegen<br>
<code>mysql --host ipavixos.mysql.db.internal -u ipavixos_gambio -pP@ss4GambioDB ipavixos_gambio</code><br>
<code>DROP DATABASE ipavixos_gambio;</code><br>
<code>CREATE DATABASE ipavixos_gambio;</CODE><br>
<code>exit;</code><br>

Datenbank restoren<br>
<code>mysql --host ipavixos.mysql.db.internal -u ipavixos_gambio -pP@ss4GambioDB ipavixos_gambio < ShopDB.sql</code>

### 9. Cache leeren und Konfiguration anpassen
Verzeichnis wechseln: <code>cd ..</code><br>
Cache leeren:<code>./cc.sh</code><br>
Konfigurationsfiles anpassen:<code>./configupdate.sh</code>

### 10. Webshop nach Testshop kopieren beendet
[[https://www.testshop.waginet.ch]]<br>
Produktiver Web-Shop im Gambio Admin Bereich wieder ''online'' setzen.
