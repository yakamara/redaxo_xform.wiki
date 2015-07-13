

* [eigenes option Element in select_sql einschleusen](https://gist.github.com/tbaddade/8932602)
* [Sprachnavigation innerhalb einer XForm Tabelle](https://gist.github.com/tbaddade/4f61b3b324191b0d2eb4)

E-Mail mit X-Form und E-Mail-Template verschicken:

    $tpl = rex_xform_emailtemplate::getTemplate('mein_template');
    $tpl['mail_to'] = 'info@example.com';
    $tpl['mail_to_name'] = 'Mein Name';
    $tpl = rex_xform_emailtemplate::replaceVars($tpl);
    rex_xform_emailtemplate::sendMail($tpl);
  
