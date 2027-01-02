# 1.14 Glossar

Dieses Glossar erklärt Begriffe im Umfeld von Pulsar und enthält vorgesehene reservierte einzelstehende und zusammengesetzte Funktionswörter, [Operatoren](./09_Operatoren.md), [Typen](./06_Typensystem.md) und [magische Konstanten](../06_Umgebung/01_Magische_Konstanten.md) der Programmiersprache.

## 1.14.1 Begriffe

- **[Ausdruck](./10_Ausdrücke.md#1101-ausdrücke-und-anweisungen):** Syntaktisches Konstrukt, dessen Auswertung ein typisiertes Ergebnis liefert.
- **[Anweisung](./10_Ausdrücke.md#1101-ausdrücke-und-anweisungen):** Syntaktische Einheit, die einen Verarbeitungsschritt oder eine auszuführende Aktion festlegt und selbst keinen Ausdruckswert bildet.
- **[Ausdrucksanweisung](./10_Ausdrücke.md#1103-anweisungen-und-ausdrucksanweisungen):** Eigenständig ausgeführter Ausdruck, dessen Ergebnis verworfen wird. Zulässig ist dies nur bei vorhandenem Seiteneffektpotenzial.
- **[Block](./04_Blockmodell.md#141-allgemeines-blockmodell):** Syntaktische Einheit, die durch einen Doppelpunkt oder einen entsprechenden Operator eröffnet wird und mindestens einen zulässigen Ausdruck oder eine Anweisung enthält.
- **[Scope](./05_Scope.md#151-grundlagen) (Gültigkeitsbereich):** Bereich, innerhalb dessen Definitionen sichtbar und verwendbar sind. Jeder Block und jede eigenständige Klammerung mit `()` eröffnet grundsätzlich einen eigenen Scope.
- **[Namenskontext](../05_Erweitert/01_Namensräume.md):** Eigenständiger Kontext, in dem Definitionen unter einem gemeinsamen Namen organisiert und qualifiziert angesprochen werden. Namenskontexte sind von lexikalischen Scopes zu unterscheiden.
- **[Definition und Bindung](./05_Scope.md#154-definitionen-bindungen-und-shadowing):** Eine Definition führt einen Namen ein und bindet ihn an die definierte Variable oder einen anderen Inhalt.
- **[Shadowing](./05_Scope.md#154-definitionen-bindungen-und-shadowing):** Verdecken einer bereits sichtbaren Definition durch eine gleichnamige Definition in einem untergeordneten Scope. Shadowing ist in Pulsar grundsätzlich unzulässig.
- **[Wertbildende Konstruktion](./04_Blockmodell.md#1411-blockarten):** Sprachkonstruktion, die einen Wert aus ihrem Block übernimmt oder hervorbringt, beispielsweise eine Variablen- oder Funktionsdefinition.
- **[Kontrollflusskonstruktion](./04_Blockmodell.md#1411-blockarten):** Sprachkonstruktion, die den Ausführungsablauf steuert, aber selbst keine implizite Rückgabe bildet.
- **[Rückgabegrenze](./04_Blockmodell.md#1433-rückgabegrenzen-und-kontrollfluss):** Grenze eines wertbildenden Blocks, an der eine explizite Rückgabe abgeschlossen wird. Kontrollflusskonstruktionen bilden keine eigenen Rückgabegrenzen.
- **[Implizite Rückgabe](./04_Blockmodell.md#1431-implizite-rückgabe):** Übernahme des Ergebnisses der einzigen geeigneten Anweisung eines wertbildenden Blocks, ohne dass ein ausdrückliches `return` erforderlich ist.
- **[Seiteneffekt](./04_Blockmodell.md#144-seiteneffekte):** Wirkung einer Auswertung, die den Zustand des Programms oder seiner Umgebung verändert. Seiteneffekte sind unabhängig vom Rückgabewert eines Blocks.
- **[Seiteneffektpotenzial](./10_Ausdrücke.md#11031-seiteneffektpotenzial):** Möglichkeit, dass ein Ausdruck bei seiner Auswertung einen Seiteneffekt verursacht. Für die Zulässigkeit einer Ausdrucksanweisung ist das Potenzial entscheidend, nicht das tatsächliche Eintreten einer Zustandsänderung.
- **[Auswertung](./10_Ausdrücke.md#1105-auswertung-von-ausdrücken):** Verarbeitung eines Ausdrucks oder Blocks gemäß seiner syntaktischen Struktur und semantischen Regeln.
- **[Operatorpriorität](./09_Operatoren.md#192-priorität-der-operatoren):** Regel, die festlegt, wie Bestandteile eines Ausdrucks durch Operatoren gruppiert werden. Sie bestimmt nicht automatisch deren zeitliche Auswertungsreihenfolge.

## 1.14.2 Funktionswörter

Schlüssel- und Funktionswörter sind in Pulsar reserviert und können bei der Benennung von Bezeichnern nicht verwendet werden, vgl. [Abschnitt 1.2](./02_Namenskonventionen.md).

### 1.14.2.1 Werte und Zustände

Details werden in den Abschnitten [1.10](./10_Ausdrücke.md), [2.1](../02_Datenstrukturen/01_Primitive.md) und [3.1](../03_Funktionen/01_Auswertung.md) beschrieben.

| Funktionswort | Beschreibung |
|:-:|---|
| `true` | Wahrheitswert für wahr |
| `false` | Wahrheitswert für falsch |
| `null` | Ausdrücklich vorhandener Nullwert |
| `undefined` | Nicht definierter Wert |
| `void` | Fehlender regulärer Rückgabewert |

### 1.14.2.2 Kontrollfluss

Die genannten Funktionswörter werden in [4.1](../04_Kontrollfluss/01_Kontrollfluss.md) bis [4.5](../04_Kontrollfluss/05_Iteratoren.md) erläutert.

| Funktionswort | Beschreibung |
|:-:|---|
| `if` | Bedingte Ausführung |
| `elif` | Weitere Bedingung |
| `else` | Alternativer Ausführungszweig |
| `switch` | Mehrfachverzweigung anhand eines Wertes |
| `case` | Einzelfall einer Mehrfachverzweigung |
| `default` | Standardfall einer Mehrfachverzweigung |
| `match` | Musterbasierte Verzweigung |
| `while` | Bedingungsgesteuerte Schleife |
| `do while` | Nachbedingungsgesteuerte Schleife |
| `for` | Zählschleife oder Iteration |
| `for of` | Iteration über Werte |
| `for in` | Iteration über Schlüssel |
| `by` | Schrittweite für Schleifen |
| `each` | Elementweise Iteration |
| `break` | Vorzeitiger Schleifenabbruch |
| `continue` | Fortsetzung mit nächster Iteration |
| `return` | Rückkehr aus einer Funktion |
| `yield` | Übergabe eines Generatorwertes |

### 1.14.2.3 Fehlerbehandlung und Beendigung

Weiterführende Informationen finden sich in den Abschnitten [4.6](../04_Kontrollfluss/06_Exceptions.md) und [6.4](../06_Umgebung/04_Programmausführung.md).

| Funktionswort | Beschreibung |
|:-:|---|
| `try` | Beginn eines überwachten Ausführungsbereichs |
| `catch` | Behandlung eines Fehlers |
| `finally` | Abschließende Ausführung |
| `throw` | Auslösen eines Fehlers |
| `fail` | Signalisieren eines Fehlschlags |
| `exit` | Beenden der Programmausführung |
| `defer` | Verzögerte Ausführung |

### 1.14.2.4 Definitionen und Namensräume

Weitere Informationen zu Klassen in [Abschnitt 3.7](../03_Funktionen/07_OOP.md), zu Namensräumen in [5.1](../05_Erweitert/01_Namensräume.md), -kontexten in [1.5](../01_Grundlagen/05_Scope.md), Enums in [2.10](../02_Datenstrukturen/10_Enums.md) und Typen in [5.10](../05_Erweitert/10_Typensystem.md).

| Funktionswort | Beschreibung |
|:-:|---|
| `class` | Deklaration einer Klasse |
| `this` | Referenz auf die aktuelle Instanz |
| `super` | Referenz auf die übergeordnete Implementierung |
| `abstract` | Deklaration einer abstrakten Definition |
| `extends` | Erweiterung einer bestehenden Definition |
| `implements` | Implementierung eines Typs |
| `namespace` | Deklaration eines Namensraums |
| `self` | Aktueller Namensraum (bzw. Namenskontext) |
| `global` | Globaler Namenskontext |
| `enum` | Deklaration eines Aufzählungstyps |
| `type` | Deklaration eines Alias-Typs |

### 1.14.2.5 Importe und Exporte

Das Im- und Export-Modell wird in [Abschnitt 6.2](../06_Umgebung/02_Import_Export.md) behandelt, für Verwendung eines Modules ohne Importierung siehe [6.3](../06_Umgebung/03_Dateimodule.md).

| Funktionswort | Beschreibung |
|:-:|---|
| `import` | Einbinden externer Definitionen |
| `export` | Freigeben eigener Definitionen |
| `as` | Vergabe eines Aliasnamens |
| `use` | Verwendung eines Modules ohne Importierung |

### 1.14.2.6 Sichtbarkeit und Modifikatoren

Weiter Informationen finden sich u.a. in den Abschnitten [3.7](../03_Funktionen/07_OOP.md), [3.8](../03_Funktionen/08_Lazy.md), [3.10](../03_Funktionen/10_Sichtbarkeit.md) und [5.1](../05_Erweitert/01_Namensräume.md).

| Funktionswort | Beschreibung |
|:-:|---|
| `private` | Ausschließlich intern zugänglich |
| `protected` | Für abgeleitete Definitionen zugänglich |
| `readonly` | Schreibgeschützter Zugriff |
| `lazy` | Verzögerte Auswertung |
| `delete` | Entfernen einer Definition oder Eigenschaft |

### 1.14.2.7 Funktionsmodifikatoren

Für weiterführende Informationen, vgl. [Abschnitt 3.3](../03_Funktionen/03_Funktionen.md).

| Funktionswort | Beschreibung |
|:-:|---|
| `pure` | Seiteneffektfreie, deterministische Funktion |
| `const` | Compile-Time-fähige Funktion |
| `async` | Asynchrone Funktionsausführung |

### 1.14.2.8 Nebenläufigkeit

Konzepte der Nebenläufigkeit und Parallelität werden in [Abschnitt 5.5](../05_Erweitert/05_Nebenläufigkeit.md) behandelt.

| Funktionswort | Beschreibung |
|:-:|---|
| `await` | Warten auf ein asynchrones Ergebnis |
| `task` | Asynchrone Ausführungseinheit |
| `spawn` | Starten einer nebenläufigen Ausführung |
| `pause` | Unterbrechen einer laufenden Ausführung |
| `resume` | Fortsetzen einer unterbrochenen Ausführung |
| `kill` | Beenden einer laufenden Ausführung |

### 1.14.2.9 Vorerst ungenutzte Reservierungen

Die folgenden Funktionswörter sind reserviert, besitzen derzeit jedoch keine festgelegte Sprachfunktion. Die Reservierung hält eine spätere Verwendung offen und verhindert Konflikte mit bereits verwendeten Bezeichnern:

```text
def, new, strict
```

## 1.14.3 Operatoren

Die folgenden Operatoren werden in [Abschnitt 1.9](./09_Operatoren.md) behandelt.

### 1.14.3.1 Logische Operatoren

| Operator | Beschreibung |
|:-:|---|
| `not` | Logische Negation |
| `and` | Logisches UND |
| `nand` | Negiertes logisches UND |
| `or` | Logisches ODER |
| `nor` | Negiertes logisches ODER |
| `xor` | Exklusives logisches ODER |
| `xnor` | Negiertes exklusives logisches ODER |

### 1.14.3.2 Zugehörigkeits- und Typprüfungsoperatoren

Weiterführende Informationen finden sich in den Abschnitten [1.6](./06_Typensystem.md) und [1.9](./09_Operatoren.md).

| Operator | Beschreibung |
|:-:|---|
| `in` | Prüft die Zugehörigkeit zu einer Menge |
| `not in` | Prüft die Nichtzugehörigkeit zu einer Menge |
| `is` | Prüft die Übereinstimmung mit einem Typ |
| `is not` | Prüft die Nichtübereinstimmung mit einem Typ |
| `assert` |	Erzwingt eine Typprüfung mit Fehlerauslösung |

## 1.14.4 Typen

Das allgemeine Typensystem ist in [Abschnitt 1.6](./06_Typensystem.md) beschrieben.

| Typ | Beschreibung |
|:-:|---|
| `bool` | Wahrheitswert mit `true` und `false` |
| `byte` | Vorzeichenlose Ganzzahl mit 8 Bit |
| `int` | Vorzeichenbehaftete Ganzzahl mit 64 Bit |
| `bigint` | Ganzzahl mit beliebiger Genauigkeit |
| `float` | Gleitkommazahl nach IEEE 754 Binary64 |
| `decimal` | Dezimalgleitkommazahl nach IEEE 754 Decimal64 |
| `char` | Einzelner Unicode Scalar Value |
| `string` | Geordnete Sequenz von Zeichen |
| `null` | Ausdrücklich vorhandener Nullwert |
| `void` | Wert eines Blocks ohne regulären Rückgabewert |
| `undefined` | Undefinierter Wert oder Initialisierungszustand |
| `unknown` | Wert mit erst zur Laufzeit bekanntem Typ |
| `never` | Typ ohne gültige Werte |
| `this` | Typ der aktuellen Instanz |
| `arr` | Geordnete Sammlung gleichartiger Elemente |
| `tuple` | Geordnete Sammlung unterschiedlich typisierter Elemente |
| `pair` | Tupel mit genau zwei Elementen |
| `map` | Sammlung von Schlüssel-Wert-Paaren |
| `set` | Sammlung eindeutiger Werte |
| `obj` | Strukturierter Typ mit benannten Eigenschaften |
| `tensor` | Mehrdimensionale numerische Datenstruktur |
| `vector` | Eindimensionale Ausprägung eines Tensors |
| `matrix` | Zweidimensionale Ausprägung eines Tensors |
| `regex` | Darstellung und Verarbeitung regulärer Ausdrücke |
| `process` | Repräsentation und Verwaltung von Prozessen |
| `buf` | Darstellung und Verarbeitung von Byte-Puffern |
| `callable` | Aufrufbarer Wert |
| `result` | Ergebnis mit Erfolgs- oder Fehlerwert |
| `iter` | Iterator für bereitgestellte Werte |
| `generator` | Generator für erzeugte Werte |
| `task` | Asynchrone Aufgabe mit Ergebniswert |

## 1.14.5 Magische Konstanten

Magische Konstanten werden in [Abschnitt 6.1](../06_Umgebung/01_Magische_Konstanten.md) erläutert.

| Konstante | Beschreibung |
|:-:|---|
| `__dir__` | Verzeichnis der aktuellen Quelldatei |
| `__file__` | Pfad der aktuellen Quelldatei |
| `__line__` | Aktuelle Quelltextzeile |
| `__cwd__` | Aktuelles Arbeitsverzeichnis |
| `__exe__` | Pfad der ausführbaren Programmdatei |
| `__ns__` | Aktueller Namespace |
| `__class__` | Name der aktuellen Klasse |
| `__fnc__` | Name der aktuellen Funktion |
| `__argc__` | Anzahl der Kommandozeilenargumente |
| `__argv__` | Kommandozeilenargumente |
| `__pid__` | Prozess-ID |
| `__ppid__` | Elternprozess-ID |
| `__task__` | Aktuelle Task-ID |
| `__tid__` | Aktuelle Thread-ID |
| `__vers__` | Pulsar-Version |
| `__build__` | Buildinformationen des Programms |
| `__os__` | Betriebssystem |
| `__arch__` | Prozessorarchitektur |
| `__host__` | Hostname |
| `__path__` | Suchpfade für ausführbare Programme |
| `__platform__` | Plattformkennung |
| `__endian__` | Byte-Reihenfolge |
| `__ptrbits__` | Pointerbreite in Bit |
| `__env__` | Deklarierte Runtime-Konfiguration |
| `__cfg__` | Aufgelöste Konfigurationsinhalte |
| `__pkg__` | Manifest des aktuellen Pakets |
| `__meta__` | Projekt-, Paket- und Runtime-Metadaten |
