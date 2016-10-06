# Tooling
* Verwendung von **Shouldly** als Assertion Bibliothek.

# Namenskonventionen (Unittests)
Ziel:
- Einheitlichkeit von der Benamung von UnitTests (Konvention)
- hohe Lesbarkeit (auch unabhängig des Testrunners)
- hohe Verständlichkeit (Testintention, Eingabe, erwartete Ausgabe)
- auf das Wesentliche begrenzen

Konvention:
- keine Verwendung von Regions
- einfache Kommentare für AAA-Pattern (optional)
- Vermeiden von der Verwendung von SUT Variable
- fachliche Benamung von Variablen (orderService statt SUT)
- `<Classname>Tests`
- Zahlen als Ziffern, nicht als Wort
- Sprechender Satz mit folgenden Inhalten:
  - Erwartete Eingabe/zu testendes Verhalten
  - Erwartete Ausgabe/Verhalten
  - Keine Implementierungsdetails (Vorsicht vor Über-Sepzifikation)
  - Test-Intention ist gut erkennbar
  - Bei Theory sind die ersten beiden Punkte (Input & Output) bereits durch das Attribut definiert
  - Wort-Trennung mit Unterstrichen außer bei Eigennamen (Funktionen, etc.), die bereits in PascalCase geschrieben sind
