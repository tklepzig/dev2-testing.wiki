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

~~~
public interface ICalculator
{
  int Add(int a, int b);
  uint Sub(int a, int b);
}

