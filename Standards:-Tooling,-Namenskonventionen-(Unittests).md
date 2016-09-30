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
- Reihenfolge:
  1. ... (Noch zu definieren, entweder exakter MOethodenname oder feature-basiert, s. agenda)
  2. Eingabe
  3. Erwartete Ausgabe
- PascalCase für innerhalb Gruppe, diese wiederum trennen durch underscore
  - PascalCase_PascalCase_PascalCase
- Keine Verben wie Should, When, Given, Then, etc.
~~~
public interface ICalculator
{
  int SuperAdd(int a, int b);
  uint SuperSub(int a, int b);
}
~~~

~~~
public class CalculatorTests
{
JH: SuperAdd_5And5_Return10
CG: SuperAdd_5And5_Return10
DK: SuperAdd_5And5_Return10

<->

AT: Add_5And5_Return10
AM: Add_5And5_Return10
TK: Add_5And5_Return10

~~~

# Namen

## Theories
- NonLeapYearsShouldBeCorrectlyIdentified
- LeapYearsShouldBeCorrectlyIdentified
- IsLeapYear_ReturnTrue
- IsLeapYear_ReturnFalse

## Facts

- The_year_2000_should_be_a_leap_year
- Check_Year1900_IsNoLeapYear
- IsLeapYear_4_ReturnTrue
- IsLeapYear_400_ReturnFalse
