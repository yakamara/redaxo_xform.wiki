

* [eigenes option Element in select_sql einschleusen](https://gist.github.com/tbaddade/8932602)
* [Sprachnavigation innerhalb einer XForm Tabelle](https://gist.github.com/tbaddade/4f61b3b324191b0d2eb4)

# E-Mail mit X-Form und E-Mail-Template verschicken:

    $tpl = rex_xform_emailtemplate::getTemplate('mein_template');
    $tpl['mail_to'] = 'info@example.com';
    $tpl['mail_to_name'] = 'Mein Name';
    $tpl = rex_xform_emailtemplate::replaceVars($tpl);
    rex_xform_emailtemplate::sendMail($tpl);
  
# Formular-Werte in eine Datenbank schreiben, ohne die Tabelle im Table Manager angelegt zu haben.

Eignet sich bspw. darum, um rohe Formulardaten in einer Datenbank zu sichern, bspw. für Anmeldungen, Buchungen, Kontakt-Nachrichten, etc.:

```php
$xform->setActionField('createdb', array('rex_tablename'));
$xform->setActionField('db', array('rex_tablename'));
```

```
action|createdb|rex_tablename
action|db|rex_tablename
```