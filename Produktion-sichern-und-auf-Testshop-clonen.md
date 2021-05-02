### 1. Start SSH-Terminal Verbindung (PUTTY)
<code>ssh stoffp3@stoffpilz.ch</code>
(Passwort in Dashlane)<br>
Verzeichnis wechseln:<code>cd www/stoffpilz.ch</code>

### 2. Datenbank sichern
<code>mysqldump --host stoffp3.mysql.db.internal -u stoffp3_g4mbio -pEI7EUEMQ<br>
stoffp3 _g4mbio > test/stoffpilz.sql</code> 

### 3. Shopdaten sichern
<code>tar cvzf Archiv.tar.gz *</code>
