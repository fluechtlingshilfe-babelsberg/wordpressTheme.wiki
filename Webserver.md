login mit `ssh NAME@fluechtlingshilfe-babelsberg.de`

Passwort ändern:
`passwd`

## E-Mails
### Weiterleitungen:
Datei bearbeiten:
`nano /etc/postfix/virtual`

Syntax ist dabei `adresse@fluechtlingshilfe-babelsberg.de: empfaenger1@abc.de empfaenger2@abc.de`

danach ausführen:
`postmap /etc/postfix/virtual`