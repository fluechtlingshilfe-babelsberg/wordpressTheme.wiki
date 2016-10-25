info-AG@fluechtlingshilfe-babelsberg.de wird direkt von Postfix behandelt. Die Weiterleitung steht in `/etc/postfix/virtual`.

Syntax ist dabei `adresse@fluechtlingshilfe-babelsberg.de: empfaenger1@abc.de empfaenger2@abc.de`

Wenn ihr da etwas ändert, müsst ihr danach `postmap /etc/postfix/virtual`  aufrufen.