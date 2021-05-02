### 1. Start SSH-Terminal Verbindung (PUTTY)
* <code>ssh stoffp3@stoffpilz.ch</code>
  (Passwort in Dashlane)
* Verzeichnis wechseln: <code>cd www/stoffpilz.ch</code>

### 2. Datenbank mit PHPmyAdmin sichern
<code>mysqldump --host stoffp3.mysql.db.internal -u stoffp3_g4mbio -pEI7EUEMQ<br>
stoffp3 _g4mbio > test/stoffpilz.sql</code> 

### 3. Shopdaten mittels SSH-Terminal (PUTTY) sichern
* Im Verzeichnis <code>www/stoffpilz.ch/</code>: >> <code>tar cvzf Archiv.tar.gz *</code>
* Archiv.tar.gz downloaden oder in Verzeichnis <code>www/test/</code> verschieben.