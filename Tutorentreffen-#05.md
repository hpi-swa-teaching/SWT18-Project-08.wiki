Pheno kann jetzt Tooltips! `addTooltip: aString` oder so

# CodeComponent
Schriftart auf `CodeFont` oder `defaultFixedFont` ändern

# other

`resizeToPrefered` aufrufen um Card wieder kleiner zu machen. Ist aber vermutlich sinnlos, sobald wir scrolling haben.

Statt + bei der Add-Component die Buttons direkt anzeigen. Auf nur "Icons" ändern.

`Squit Browser` Class Side `registerInWorldMenu` (&unregister!) um RichTextEditor in Squeak Menü hinzuzufügen

# nicht funktionale Anforderungen festhalten !!!
 - [ ] keine externen Ressourcen verwenden (festgelegt)
    - [ ] sollte 1 Folie in Präsentation sein. Mind. 4 Stück
 - [ ] UI ?

```smalltalk
Metacello new
  baseline: 'RichText';
  repository: 'github://hpi-swa-teaching/SWT18-Project-08:master/packages';
  load.
```