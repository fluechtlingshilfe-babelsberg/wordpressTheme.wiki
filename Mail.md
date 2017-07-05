info-AG@fluechtlingshilfe-babelsberg.de wird direkt von Postfix behandelt. Die Weiterleitung steht in `/etc/postfix/virtual`.

Syntax ist dabei `adresse@fluechtlingshilfe-babelsberg.de: empfaenger1@abc.de empfaenger2@abc.de`

Wenn ihr da etwas ändert, müsst ihr danach `postmap /etc/postfix/virtual`  aufrufen.

## Accounts erstellen und verändern

Um mit den Accounts rumzuspielen, kann man sich mit dem schreibberechtigten Nutzer in der `mail` Datenbank anmelden.

Um dann einen Account zu erstellen kann man ihn in die `user` Tabelle Eintragen. Dafür nimmt man den [NAME]@fluechtlingshilfe-babelsberg.de für die `email` Spalte und für das `password` nimmt man `make_password('PASSWORD')`. Entsprechend kann man mit `make_password` das Password eines Accounts aktualisieren.