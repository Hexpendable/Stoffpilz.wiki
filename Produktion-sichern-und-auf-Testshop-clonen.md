### 1. Start SSH-Terminal Verbindung (PUTTY)
<code>ssh stoffp3@stoffpilz.ch</code>
(Passwort in Dashlane)<br>
Verzeichnis wechseln:<code>cd www/stoffpilz.ch</code>

### 2. Datenbank sichern
<code>mysqldump --host stoffp3.mysql.db.internal -u stoffp3_g4mbio -pEI7EUEMQ<br>
stoffp3_g4mbio > ShopDB.sql</code> 

### 3. Shopdaten sichern
<code>tar cvzf Shop.tar.gz *</code>

### 4. Alte Daten im Testsystem löschen
<code>ssh ipavixos@waginet.ch rm -rf www/waginet.ch/sp/*</code><br>
(Verzeichnis wird komplett geleert)

### 5. Sicherungen ins Testsystem kopieren
<code>scp Shop.tar.gz ipavixos@waginet.ch:www/waginet.ch/sp</code><br>
(ShopDB.sql ist im Archiv enthalten und muss nicht separat kopiert werden)

### 6. SSH-Terminal Verbindung wechseln zum Testsystem
Produktion verlassen:<code>exit</code><br>
Login im Testsystem:<code>ssh ipavixos@waginet.ch</code><br>
Verzeichnis wechseln:<code>cd www/waginet.ch/sp</code>

### 7. Sicherung entpacken und DB restoren
<code>tar xvzf Shop.tar.gz</code><br>
<code>mysql --host ipavixos.mysql.db.internal -u ipavixos_gambio -pP@ss4GambioDB ipavixos_gambio < ShopDB.sql</code>

### 8. Cache leeren und Konfiguration anpassen
Verzeichnis wechseln: <code>cd ..</code><br>
Cache leeren:<code>./cc.sh</code><br>
Konfigurationsfiles anpassen:<code>./configupdate.sh</code>

### 9. Webshop für weitere Arbeiten anch Testshop kopiert
[[https://www.testshop.waginet.ch]]
