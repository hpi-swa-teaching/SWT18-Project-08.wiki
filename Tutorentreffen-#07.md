# Fragen:
## 1. coveralls.io
Wir haben helper functions in den Tests, welche nicht viel machen. Diese sind aber logischerweise ungetestet, da wir keine Tests für Tests schreiben sollten. Kann man die irgendwie ausschließen, sodass Funktion in der Kategorie `RichText-Tests` welche keine Tests sind nicht betrachtet werden? Oder gibt es eine bessere practice?
![image](https://user-images.githubusercontent.com/22987140/41319163-33cb3532-6e9b-11e8-8ffe-b4938a01070e.png)

**Antwort:**
Functions werden nicht gecovered wenn Tests. Aktuell nur eine Methode nicht gecovered, evtl nicht benutzt

## 2. Klassendiagramm
Worauf liegt der Fokus? Gesamtarchitektur, wie funktioniert es grundlegend? oder komplett bis ins letzte Details wie jedes Detail aufgebaut ist und wer mit wem kommuniziert?
Wie darstellen? In Bereiche aufspalten und einzeln vorstellen? Alles auf einmal, dafür gröber? ...

**Antwort:**
Überblick, nicht vollständig sondern verständlich.

## 3. maxWidth:
Scheint nicht wirklich zu funktionieren. Siehe: https://github.com/hpi-swa-teaching/SWT18-Project-08/pull/65 Geht das mit Pheno so?

**Antwort:**
...

## 4. Code Critics

> Apps > SwaLint Code Critics > Error

Wie zu fixen? @malte du hattest den Fehler doch auch oder? Ohne kann ich die Statistik für den Vortrag nicht machen :/
![image](https://user-images.githubusercontent.com/22987140/41372887-e7728ece-6f4e-11e8-983c-18afd6aed0ef.png)

**Antwort => neue SwaLint Version laden !**
```smalltalk
Metacello new
    baseline: 'SwaLint';
    repository: 'github://hpi-swa-teaching/SwaLint:develop/packages';
    onConflict: [:ex | ex allow];
    load
```