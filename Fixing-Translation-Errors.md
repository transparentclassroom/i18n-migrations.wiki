Sometimes Google Translate messes up our terms in ways that could break our applications, causing errors. 

i18n-migrations is able to detect errors the translation is missing variables the original term had. For example:

```
Invoice for %{date} - %{school}
```  

Might be translated into Spanish as:

```
Factura de %{fecha} - %{escuela}
```

i18n-migrations knows that this is an error, but doesn't know how to fix it.

You _could_ go ahead and push this change to CrowdTranslate or Google Spreadsheets and fix it there, using the translator interface. But
then your code would temporarily be broken. It would be better to fix it inside of your migration.

To do this, you could change your migration from:

```
add('invoice.title', 'Invoice for %{date} - %{school}')
```

to: 

```
add('invoice.title', 'Invoice for %{date} - %{school}'
    es: 'Factura de %{date} - %{school}')
```

You'll need to do a bit of work as a developer to make these changes, but the benefit is that you won't be surprised by a page blowing up in Russian at 3am :).
