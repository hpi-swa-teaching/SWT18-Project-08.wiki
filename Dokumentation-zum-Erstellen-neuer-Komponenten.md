Bei der Architektur unseres RichTextEditors haben wir darauf geachtet, besonders komponentenbasiert zu arbeiten, damit es später einfach ist, einfach neue Komponenten hinzufügen. Somit können sich Entwickler, die unseren Editor weiterentwickeln, sich einfach an diesem Leitfaden orientieren.
Die folgende Dokumentation soll zeigen, worauf man achten muss, wenn man eine neue Komponente in unserem RichTextEditor erstellen will. 
Als erstes muss jede neue Komponente von der RTEComponent erben.

Desweiteren gibt es einige Methoden, welche jede Komponente enthalten muss:

### createMenu

Die createMenu Methode gibt das Menü der Komponente zurück. Ein Beispiel dafür wäre die ImageComponent, bei der die Funktion wie folgt aussieht:

```
createMenu

	^ RTEImageComponentMenu newWith: self
```

Hieran erkennt man, dass für jede Komponente auch ein neues Menü erstellt werden muss. Statt des RTEImage sollte dann dort der Name der neuen Komponente stehen.
Das neue Menü muss von RTEComponentMenu erben.

### exportMarkdownOn: aStream

Die exportMarkdown Methode ist bei jeder Komponente individuell zu erstellen. Dafür muss man sich einfach über die Syntax informieren, mit der die Eingaben in der neuen Komponente in Markdown repräsentiert werden (Hier ein kleines [Cheat Sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) zur Übersicht). Als Beispiel verweisen wir wieder auf die RTEImageComponent:

```
exportMarkdownOn: aStream

	aStream nextPutAll: '![](',(self filename),')'
```

Da die neue Komponente wie zu Beginn beschrieben von RTEComponent erben soll, wird das MarkdownExport nach oben weitergeleitet.
![Diagramm](https://user-images.githubusercontent.com/38948382/42042428-778d97e6-7af4-11e8-89a5-fc0d1c3f42a9.JPG)
