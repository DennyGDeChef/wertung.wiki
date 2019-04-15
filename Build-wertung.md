# Build wertung

Es wird ein Webserver, ein SQL- oder MariaDB-Server und eine PHP-Installation benötigt. Um stets die aktuelle Version zu erhalten, ist ein funktionsfähiges GIT von Vorteil. 

1. Repository "wertung" mit dem Link https://github.com/DennyGDeChef/wertung.git in den htdocs (bzw. html unter Apache2 Linux) clonen. Es entsteht ein Ordner "wertung".
2. In die bestehende, leere Datenbank muss das SQL-Schema `wertung_with_user_management.sql` importiert werden. Läuft das System auf einem Raspberry-Pi, kann dieser Vorgang einige Zeit in Anspruch nehmen. Um die Datenbankadministration zu erleichtern, ist ein Tool wie z.B. phpMyAdmin oder Adminer empfehlenswert. 
3. `db_secrets.php` in `db_secrets.local.php` umbenennen und mit den DB-Zugangsdaten anpassen. 

### Mögliche Fehler: 
* Beim Aufrufen der index.php erscheint eine leere Seite.
  * Unter Linux liegt unter `/var/log/apache/error_log` der Fehler-log des Webservers. Daraus lässt sich erahnen, warum es nicht funktioniert. 
