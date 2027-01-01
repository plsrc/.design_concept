# 6.1 Magische Konstanten

## 6.1.1 Grundlagen

Magische Konstanten sind vordefinierte, unmittelbar verfügbare Werte, die Informationen über den aktuellen Quelltext, den [Ausführungskontext](../05_Erweitert/08_Runtime.md), das Programm und dessen Umgebung bereitstellen.

Sie müssen weder importiert noch explizit deklariert werden. Der Zugriff erfolgt direkt über ihren jeweiligen Namen. Die Konstanten stehen nach den Präambeldefinitionen in sämtlichen [Namenskontexten](../01_Grundlagen/05_Scope.md) zur Verfügung. Ihre Verfügbarkeit ist unabhängig davon, ob der Zugriff auf [Modulebene](../06_Umgebung/03_Dateimodule.md), innerhalb eines [Namespace](../05_Erweitert/01_Namensräume.md) oder innerhalb einer [Klasse](../03_Funktionen/07_OOP.md) erfolgt.

Alle magischen Konstanten sind unveränderlich. Bei zusammengesetzten Werten gilt dies rekursiv für sämtliche enthaltenen Elemente und Eigenschaften. Ein Objekt kann somit weder verändert noch durch das Hinzufügen, Entfernen oder Ersetzen einzelner Eigenschaften modifiziert werden. Entsprechendes gilt für Arrays und andere zusammengesetzte Datentypen.

Magische Konstanten stellen ausschließlich lesbare Werte bereit. Sie enthalten keine Funktionen oder Methoden.

Die bereitgestellten Werte unterscheiden sich hinsichtlich ihrer Ermittlung:

- **Statisch:** Der Wert steht bereits zur [Compilezeit](../07_Ökosystem/01_Compilerarchitektur.md) fest.
- **Kontextabhängig:** Der Wert ergibt sich aus dem jeweiligen Quelltext- oder Ausführungskontext.
- **Laufzeit:** Der Wert wird aus der tatsächlichen Ausführungsumgebung ermittelt.
