# 1.13 Codequalität

Die Qualität von Pulsar-Quellcode ist ein wesentliches Ziel der Sprach- und Werkzeugentwicklung. Gut strukturierter, verständlicher und konsistenter Code erleichtert die Zusammenarbeit, reduziert die Fehleranfälligkeit und verbessert die langfristige Wartbarkeit von Programmen.

Dieser Abschnitt beschreibt Grundsätze, Formatierungskonventionen und Empfehlungen für die Entwicklung qualitativ hochwertigen Pulsar-Codes. Dabei werden verbindliche Sprachregeln, empfohlene Konventionen und freiwillige Vorschläge voneinander unterschieden. Die Regeln bestimmen die sprachliche Konformität. Konventionen können durch [Compiler- oder Linterhinweise](../07_Ökosystem/01_Compilerarchitektur.md) unterstützt werden. Vorschläge dienen ausschließlich als Orientierung und haben keinen Einfluss auf die Kompilierung.

Codequalität ist dabei nicht mit Formatierung gleichzusetzen. Eine einheitliche Darstellung kann die Lesbarkeit fördern, sagt für sich genommen jedoch wenig über Korrektheit, Verständlichkeit, Wartbarkeit oder die Eignung einer Implementierung aus.

## 1.13.1 Einordnung und Grundsätze

Die in diesem Abschnitt beschriebenen Qualitätsmerkmale ergänzen die eigentlichen Sprachregeln. Sie sollen gute Implementierungen fördern, ohne zulässige Programmierweisen unnötig einzuschränken.

Dabei gelten folgende Grundsätze:

- **Korrektheit:** Das Programm soll die beabsichtigte Funktion zuverlässig und nachvollziehbar erfüllen.
- **Lesbarkeit:** Struktur, Namen und Kontrollfluss sollen möglichst leicht verständlich sein.
- **Einfachheit:** Unnötige Komplexität und überflüssige Abstraktionen sollen vermieden werden.
- **Konsistenz:** Zusammengehöriger Quellcode soll einheitlichen Konventionen folgen.
- **Wartbarkeit:** Änderungen und Erweiterungen sollen mit möglichst geringem Risiko möglich sein.
- **Nachvollziehbarkeit:** Entscheidungen und nicht offensichtliche Zusammenhänge sollen bei Bedarf erkennbar dokumentiert sein.
- **Angemessene Modularität:** Funktionalität soll sinnvoll abgegrenzt werden, ohne eine unnötig kleinteilige Struktur zu erzwingen.

Diese Grundsätze können miteinander in Konflikt stehen. Ihre Bewertung muss deshalb den jeweiligen Kontext berücksichtigen. Keine einzelne Kennzahl und keine isolierte Konvention kann die Qualität eines Programms vollständig bestimmen.

## 1.13.2 Verbindliche Formatierungsregeln

Verbindliche Formatierungsregeln sind Bestandteil der sprachlichen Konformität, sofern sie ausdrücklich durch die Sprachspezifikation festgelegt sind. Ihre Verletzung wird entsprechend der jeweils geltenden lexikalischen und syntaktischen Regeln diagnostiziert.

Dieser Abschnitt führt solche Regeln nicht unabhängig von den dafür zuständigen Sprachkapiteln erneut ein. Insbesondere gelten die dort festgelegten Vorgaben zur Zeilenstruktur, Einrückung, Blockbildung und Fortsetzung von Ausdrücken unverändert.

Für die Formatierung gelten insbesondere folgende Anforderungen:

- Leerzeilen enthalten keine Leerzeichen oder sonstigen Whitespace-Zeichen.
- Am Ende einer Quelltextzeile befinden sich keine überflüssigen Leerzeichen oder Whitespace-Zeichen.
- Tabulatorzeichen sind außerhalb von Stringliteralen unzulässig, soweit keine ausdrücklich definierte Ausnahme besteht.
- Die Trennung von Elementen zusammengesetzter Konstruktionen richtet sich nach den jeweiligen syntaktischen Regeln. Ein abschließendes Komma ist nur zulässig, wenn die betreffende Sprachkonstruktion es ausdrücklich erlaubt.

Die verbindlichen Regeln zur Block- und Zeilenstruktur sind in [Abschnitt 1.4](./1.4_Blockmodell.md) festgelegt.

## 1.13.3 Konventionen

Konventionen beschreiben empfohlene Schreibweisen und Formatierungsmuster, die einen einheitlichen und gut lesbaren Quellcode fördern. Ihre Nichteinhaltung verhindert die Kompilierung nicht. Ein Compiler oder Linter kann jedoch entsprechende Hinweise ausgeben.

### 1.13.3.1 Namensschreibweise

Für Namen und Bezeichner sollten die in den dafür vorgesehenen Abschnitten festgelegten [Schreibkonventionen](./02_Namenskonventionen.md) eingehalten werden. Abweichungen können durch statische Prüfungen erkannt werden, sofern eine eindeutige Bewertung möglich ist.

Die Schreibweise eines Namens sollte insbesondere dessen Zweck und Rolle im jeweiligen Kontext erkennen lassen. Abkürzungen und sehr allgemeine Bezeichnungen sollten nur verwendet werden, wenn ihre Bedeutung im Kontext eindeutig ist.

### 1.13.3.2 Zeilenumbrüche und Leerzeilen

Eine Quelldatei sollte mit einem Zeilenumbruch enden und nicht mit einer Leerzeile beginnen.

Zwischen eigenständigen Definitionen sollten Leerzeilen stehen, sofern dies die Abgrenzung und Lesbarkeit verbessert. Dies betrifft insbesondere [Funktionen](../03_Funktionen/03_Funktionen.md), [Namespaces](../05_Erweitert/01_Namensräume.md), [Klassen](../03_Funktionen/07_OOP.md) und andere umfangreichere Definitionen. Innerhalb längerer Funktionen können Leerzeilen verwendet werden, um unterschiedliche Verarbeitungsschritte optisch voneinander zu trennen.

Zusammengehörige Anweisungen sollten dagegen nicht durch unnötige Leerzeilen auseinandergerissen werden.

### 1.13.3.3 Zeilenlänge

Eine Zeilenlänge von ungefähr 100 Zeichen sollte im Normalfall eingehalten werden. Längere Zeilen sind zulässig, wenn eine kompakte Darstellung im jeweiligen Kontext die bessere Lesbarkeit ermöglicht.

Erst bei deutlich längeren Zeilen, beispielsweise ab ungefähr 140 Zeichen, sollte ein Compiler oder Linter einen Hinweis ausgeben. Solche Grenzwerte sind konfigurierbare Prüfparameter und keine Sprachregeln.

Lange Ausdrücke und Verkettungen sollten an syntaktisch sinnvollen Stellen umgebrochen werden. Zusammengehörige Bestandteile sollten dabei möglichst nicht unnötig voneinander getrennt werden.

### 1.13.3.4 Einrückung

Für jede Einrückungsebene sollten zwei Leerzeichen verwendet werden. Die Einrückung sollte innerhalb zusammengehöriger Codebereiche konsistent sein.

Abweichende Einrückungsschritte können durch einen Compiler oder Linter angezeigt werden. Die strukturelle Bedeutung der Einrückung und die zulässigen Fortsetzungen richten sich ausschließlich nach den [Regeln des Blockmodells](./04_Blockmodell.md).

### 1.13.3.5 Verschachtelungstiefe

Pulsar erlaubt beliebige Verschachtelungstiefen, soweit keine andere Sprachregel entgegensteht. Dennoch sollte eine übermäßig tiefe Verschachtelung vermieden werden, da sie die Übersichtlichkeit und Verständlichkeit des Quellcodes beeinträchtigen kann.

Ab ungefähr 10 bis 12 Verschachtelungsebenen kann ein Compiler oder Linter einen Hinweis ausgeben. Die konkrete Bewertung sollte die Art der Verschachtelung berücksichtigen. Eine tiefe Datenstruktur ist beispielsweise nicht ohne Weiteres mit einer tief verschachtelten [Kontrollflussstruktur](../04_Kontrollfluss/01_Kontrollfluss.md) gleichzusetzen.

### 1.13.3.6 Dateilänge

Quelldateien sollten eine überschaubare Länge behalten. Dateien mit mehr als ungefähr 1.000 Zeilen können Anlass sein, ihre Aufteilung und Strukturierung zu überprüfen.

Die tatsächliche Dateilänge allein ist jedoch kein Qualitätsmaßstab. Umfangreiche Datendefinitionen, generierter Quellcode oder andere besondere Anwendungsfälle können größere Dateien rechtfertigen. Ein entsprechender Hinweis sollte daher nicht automatisch eine Aufteilung verlangen.

### 1.13.3.7 Funktionsargumente

[Funktionssignaturen](../03_Funktionen/04_Argumente.md) sollten eine überschaubare Anzahl an Parametern besitzen. Eine übermäßig große Anzahl kann die Verwendung und Verständlichkeit einer Funktion erschweren.

Ein Compiler oder Linter kann bei auffällig umfangreichen Parameterlisten einen Hinweis ausgeben. Die Bewertung sollte nicht ausschließlich anhand einer festen Grenze erfolgen, sondern auch den jeweiligen Kontext berücksichtigen. Zusammengehörige Parameter können beispielsweise eine eigene zusammengesetzte Datenstruktur rechtfertigen, sofern diese dadurch tatsächlich verständlicher wird.

### 1.13.3.8 Leerzeichen und Abstände

Leerzeichen sollten entsprechend der vorgesehenen Schreibweise der jeweiligen Sprachkonstruktionen verwendet werden. Insbesondere sollten Funktionsdefinitionen, Funktionsaufrufe, Doppelpunkte, [Operatoren](./09_Operatoren.md) und Klammern einheitlich formatiert sein.

Zwischen dem Funktionsschlüsselwort und der öffnenden Klammer einer Funktionsdefinition sollte ein Leerzeichen stehen. Auch um Doppelpunkte und binäre Operatoren sollten die vorgesehenen Abstände eingehalten werden.

Innerhalb von Klammern sollten öffnende und schließende Begrenzungen durch die vorgesehenen Leerzeichen vom jeweiligen Inhalt getrennt werden. Dies betrifft insbesondere runde, eckige und geschweifte Klammern, jedoch nicht die [Typangaben](./06_Typensystem.md).

Binäre Operatoren sollten auf beiden Seiten von Leerzeichen umgeben sein. Bei unären Operatoren sollte dagegen kein zusätzliches Leerzeichen zwischen Operator und Operand stehen.

Beispiele:

```pulsar
fn ( x <int> ) : x + 10

result : calculate( a, b )

value : condition ? first : second

counter++

result : a + b * c
```

Der Compiler oder Linter sollte auf fehlende oder inkonsistente Abstände hinweisen. Die konkreten Abstandsregeln können für einzelne syntaktische Konstruktionen präzisiert werden.

### 1.13.3.9 Kompakte Schreibweise

Kürzere Ausdrucksformen sollten bevorzugt werden, wenn sie dieselbe Bedeutung verständlich und übersichtlich ausdrücken. Insbesondere einfache Bedingungen und Rückgabewerte sollten nicht unnötig in mehrere [Anweisungen](./10_Ausdrücke.md) aufgeteilt werden.

Ein Ausdruck sollte möglichst direkt verwendet oder zurückgegeben werden, wenn er bereits den benötigten Wert und Typ liefert. Zusätzliche Vergleiche, [ternäre Ausdrücke](../04_Kontrollfluss/02_Bedingungen.md), Konvertierungen oder Zwischenschritte sind zu vermeiden, wenn sie weder die Semantik noch die Verständlichkeit verbessern.

Beispielsweise liefert ein Vergleich bereits einen booleschen Wert. Ein ternärer Ausdruck, der diesen Wert lediglich erneut auf `true` oder `false` abbildet, ist daher überflüssig.

Bevorzugt:

```pulsar
fn ( x <int> ) : x > 10
```

Unnötig umständlich:

```pulsar
fn ( x <int> ) : x > 10 ? true : false

fn ( x <int> ) :
  if x > 10 : return true
  return false
```

Eine vergleichbare Vereinfachung gilt für [Rückgabewerte](../03_Funktionen/01_Auswertung.md): Wenn ein einzelner Ausdruck bereits das gewünschte Ergebnis liefert, sollte er nicht ohne zusätzlichen Nutzen in eine mehrzeilige [Kontrollflussstruktur](../04_Kontrollfluss/01_Kontrollfluss.md) aufgeteilt werden.

Die kompakte Schreibweise ist jedoch nicht grundsätzlich vorzuziehen, wenn eine ausführlichere Darstellung die Verständlichkeit verbessert oder wenn einzelne Schritte bewusst sichtbar gemacht werden sollen. Lesbarkeit und semantische Eindeutigkeit haben Vorrang vor einer möglichst geringen Anzahl an Zeilen oder Zeichen. Eine Vereinfachung darf insbesondere keine Änderung des Ergebnistyps, des Auswertungsverhaltens oder möglicher [Seiteneffekte](../05_Erweitert/06_Seiteneffekte.md) verursachen.

### 1.13.3.10 Einzeilige und mehrzeilige Blöcke

[Blöcke](./05_Scope.md) mit wenigen und übersichtlichen Anweisungen sollten möglichst kompakt dargestellt werden. Umfangreichere Blöcke sollten mehrzeilig formatiert werden, damit ihre Struktur und Verarbeitungsschritte gut erkennbar bleiben.

Die Entscheidung zwischen einzeiliger und mehrzeiliger Darstellung sollte sich an der tatsächlichen Komplexität und Lesbarkeit orientieren. Einzeilige und mehrzeilige Schreibweisen bleiben semantisch gleichwertig, sofern die Sprachregeln nichts anderes bestimmen.

### 1.13.3.11 Funktionssignaturen und Parameterlisten

Umfangreiche [Funktionssignaturen und Parameterlisten](../03_Funktionen/04_Argumente.md) können zur besseren Lesbarkeit über mehrere Zeilen verteilt werden. Dabei sollten die einzelnen Parameter übersichtlich angeordnet und einheitlich eingerückt werden.

Eine Aufteilung ist insbesondere dann sinnvoll, wenn die Signatur andernfalls die empfohlene Zeilenlänge deutlich überschreiten würde oder ihre Bestandteile nur schwer zu unterscheiden wären.

Im Allgemeinen sollten die Parameter einer Funktion jedoch nicht unnötig auf mehrere Zeilen verteilt werden.

### 1.13.3.12 Verkettungen und Ausdrücke

Lange [Aufruf- und Member-Verkettungen](../03_Funktionen/09_Funktionsverkettung.md) sollten bei Bedarf über mehrere Zeilen verteilt werden. Zeilenumbrüche sollten dabei an Stellen erfolgen, an denen die logische Zusammengehörigkeit der einzelnen Bestandteile erhalten bleibt.

Auch längere zusammengesetzte Ausdrücke sollten so formatiert werden, dass ihre Struktur und Verschachtelung unmittelbar nachvollziehbar sind. Die dabei zulässigen Zeilenumbrüche richten sich nach den Regeln zur Ausdrucksfortsetzung.

### 1.13.3.13 Klammerung

Überflüssige Klammern sollten vermieden werden, sofern sie keinen zusätzlichen Beitrag zur Lesbarkeit leisten. Klammern, die der eindeutigen Gruppierung oder der besseren Verständlichkeit eines Ausdrucks dienen, können dagegen bewusst verwendet werden.

Insbesondere sollten Klammern nicht allein deshalb entfernt werden, weil die [Operatorpriorität](./09_Operatoren.md#192-priorität-der-operatoren) die Auswertung bereits eindeutig festlegt. Eine explizite Gruppierung kann das Verständnis erleichtern.

### 1.13.3.14 Gruppierung von Definitionen und Imports

Zusammengehörige Definitionen und [Imports](../06_Umgebung/02_Import_Export.md) sollten möglichst gruppiert angeordnet werden. Unabhängige Definitionen sollten nicht unnötig in einer einzigen Zeile zusammengefasst werden.

Imports sollten übersichtlich gegliedert und innerhalb zusammengehöriger Gruppen möglichst einheitlich angeordnet werden. Die Gruppierung darf die festgelegte Ausführungs- und Namensauflösungssemantik nicht verändern.

### 1.13.3.15 Kommentare

[Kommentare](./12_Kommentare.md) sollten vor allem zusätzliche Informationen vermitteln, die sich nicht unmittelbar aus dem Quellcode ergeben. Sie sollten insbesondere den Zweck, die Hintergründe oder besondere Entscheidungen einer Implementierung erläutern, statt lediglich den unmittelbar erkennbaren Ablauf zu wiederholen.

Kommentare sollten durch geeignete Abstände klar vom umgebenden Quellcode und voneinander unterscheidbar sein. Veraltete oder irreführende Kommentare sollten entfernt oder angepasst werden.

### 1.13.3.16 Zahlenliterale

Große [Zahlen](../02_Datenstrukturen/02_Zahlen.md) sollten möglichst gut lesbar dargestellt werden. Pulsar unterstützt für die jeweiligen Zahlentypen eine geeignete Schreibweise zur Gruppierung von Ziffern. Die dafür geltenden Schreibweisen sind im [Abschnitt zu Zahlensystemen](./07_Zahlensysteme.md) festgelegt.

### 1.13.3.17 Redundante Anweisungen

Anweisungen und Ausdrücke, deren Wirkung bereits durch die umgebende Konstruktion abgedeckt ist, sollten vermieden werden. Ein Compiler oder Linter kann auf solche Redundanzen hinweisen.

Beispiele:

```pulsar
return void
```

Eine solche Rückgabe ist zulässig, aber redundant, sofern `return` ohne expliziten Wert bereits `void` liefert.

Auch bei [Kontrollflusskonstruktionen](../04_Kontrollfluss/01_Kontrollfluss.md) können überflüssige Anweisungen auftreten:

```pulsar
while condition :
  process()
  continue
```

Das `continue` ist hier redundant, da die [Schleife](../04_Kontrollfluss/03_Schleifen.md) ohnehin mit der nächsten Iteration fortgesetzt wird.

Ein weiteres Beispiel ist ein nicht benötigter `else`-Zweig, wenn der vorangegangene Kontrollfluss bereits sicherstellt, dass dieser Zweig nur unter einer bestimmten [Bedingung](../04_Kontrollfluss/02_Bedingungen.md) erreicht werden kann.

Die Erkennung solcher Fälle muss die tatsächliche Kontrollfluss- und Rückgabesemantik berücksichtigen. Ein Hinweis darf nicht allein aufgrund einer oberflächlichen syntaktischen Ähnlichkeit ausgegeben werden.

### 1.13.3.18 Weitere statische Prüfungen

Neben den Formatierungs- und Schreibkonventionen können weitere potenziell problematische oder vermeidbare Konstruktionen durch statische Analyse erkannt werden. Dazu gehören insbesondere:

- Nicht verwendete Variablen, Funktionen und andere Definitionen.
- Nicht verwendete Imports.
- Unerreichbarer Quellcode, der aufgrund des Kontrollflusses niemals ausgeführt werden kann.
- Zuweisungen, deren Werte unmittelbar überschrieben werden, ohne zuvor verwendet zu werden.
- Doppelte oder offensichtlich redundante Bedingungen innerhalb derselben Kontrollflussstruktur.
- Bedingungen, deren Ergebnis bereits zur Compilezeit feststeht.
- Unnötig tief verschachtelte Kontrollflussstrukturen, die sich durch eine einfachere Konstruktion ersetzen lassen.

Die Erkennung und Bewertung solcher Fälle sollte berücksichtigen, ob die jeweilige Konstruktion tatsächlich redundant oder lediglich ungewöhnlich ist. Insbesondere dürfen dynamische Eigenschaften, [Seiteneffekte](../05_Erweitert/06_Seiteneffekte.md) und bewusst nicht [ausgewertete Werte](../03_Funktionen/01_Auswertung.md) nicht ohne ausreichende Grundlage als überflüssig eingestuft werden.

## 1.13.4 Empfehlungen für die Implementierung

Die folgenden Empfehlungen dienen als allgemeine Orientierung für die Entwicklung gut strukturierter und wartbarer Pulsar-Programme. Ihre Einhaltung ist freiwillig und wird vom Compiler nicht als Konformitätsanforderung bewertet.

### 1.13.4.1 Englische Sprache

Namen, Bezeichner und Kommentare sollten vorzugsweise in englischer Sprache formuliert werden. Dies gilt insbesondere für [Pakete und Bibliotheken](../07_Ökosystem/05_Paketverwaltung.md), die von anderen Entwicklern verwendet oder in unterschiedlichen Sprachräumen eingesetzt werden.

Eine einheitliche englische Schreibweise erleichtert die Zusammenarbeit und verbessert die allgemeine Verständlichkeit gemeinsam genutzten Quellcodes.

### 1.13.4.2 Thematische Gruppierung

Semantisch zusammengehörige Definitionen und Anweisungen sollten möglichst gruppiert angeordnet werden. Dadurch lassen sich funktionale Zusammenhänge leichter erkennen und zusammengehörige Bestandteile einfacher warten.

### 1.13.4.3 Single Responsibility Principle und Modularisierung

Funktionen, Typen und Namespaces sollten möglichst klar abgegrenzte Verantwortlichkeiten besitzen. Zusammengehörige Funktionalität sollte sinnvoll gruppiert und voneinander unabhängige Funktionalität angemessen getrennt werden.

Bei der [Modularisierung](../06_Umgebung/03_Dateimodule.md) sollte ein ausgewogenes Verhältnis zwischen Wiederverwendbarkeit, Übersichtlichkeit und tatsächlicher Komplexität angestrebt werden. Eine übermäßige Aufteilung in sehr kleine Dateien und Namespaces sollte vermieden werden, wenn dadurch lediglich zusätzliche Struktur ohne erkennbaren Nutzen entsteht.

### 1.13.4.4 Vermeidung von Redundanz

Doppelte Implementierungen, unnötige Definitionen und nicht benötigter Quellcode sollten vermieden werden. Dazu gehören insbesondere ungenutzte Variablen, Funktionen, Imports und andere nicht verwendete Definitionen.

Gemeinsame Funktionalität sollte nach Möglichkeit an geeigneter Stelle zusammengefasst werden, anstatt sie mehrfach unabhängig voneinander zu implementieren. Eine Zusammenfassung ist jedoch nur dann sinnvoll, wenn dadurch tatsächlich eine gemeinsame Verantwortung oder ein wiederverwendbarer Zusammenhang entsteht.

### 1.13.4.5 Angemessene Abstraktion

Abstraktionen sollten eingesetzt werden, wenn sie Komplexität reduzieren, Wiederverwendung ermöglichen oder eine fachlich sinnvolle Grenze ausdrücken. Abstraktionen ohne erkennbaren Nutzen und unnötig generische Lösungen sollten vermieden werden.

Die Anzahl der Abstraktionsebenen ist kein eigenständiges Qualitätsmerkmal. Entscheidend ist, ob eine Struktur das Verständnis und die Weiterentwicklung des Programms erleichtert.

### 1.13.4.6 Fehlerbehandlung

[Fehler](../04_Kontrollfluss/06_Exceptions.md) sollten möglichst dort behandelt werden, wo eine sinnvolle Reaktion auf sie möglich ist. Fehler dürfen nicht ohne nachvollziehbaren Grund verschluckt oder durch unpassende Ersatzwerte verdeckt werden.

Die konkrete Fehlerbehandlung richtet sich nach den dafür vorgesehenen Sprach- und Bibliotheksmechanismen. Qualitätsprüfungen sollten insbesondere auf offensichtlich unbehandelte oder unnötig verworfene Fehlerzustände aufmerksam machen können.

## 1.13.5 Linter und statische Codeanalyse

Die Überprüfung von Formatierungsregeln, Konventionen und weiteren Qualitätsmerkmalen kann durch einen Linter erfolgen. Dieser kann Bestandteil des Pulsar-Compilers sein oder als eigenständiges Werkzeug bereitgestellt werden.

### 1.13.5.1 Prüfungen

Ein Linter kann die in diesem Abschnitt beschriebenen Konventionen automatisiert überprüfen. Darüber hinaus können weitere statische Qualitätsprüfungen bereitgestellt werden, um potenzielle Probleme und Verbesserungsmöglichkeiten im Quellcode zu erkennen.

Die Prüfungen sollten möglichst einheitlich definiert sein, sodass sie sowohl durch den Compiler als auch durch ein eigenständiges Werkzeug ausgeführt werden können. Eine Prüfung darf nur dann als verbindliche Sprachregel behandelt werden, wenn sie ausdrücklich in der Sprachspezifikation festgelegt ist.

### 1.13.5.2 Konfiguration

Die Prüfungen und ihre Bewertung sollten konfigurierbar sein. [Projekte](./03_Struktur.md) können dadurch eigene Schwerpunkte setzen und beispielsweise bestimmte Konventionen strenger oder weniger streng bewerten.

Auch das Aktivieren und Deaktivieren einzelner Prüfungen sowie die Festlegung von Grenzwerten sollte möglich sein. Die Konfiguration darf jedoch keine verbindlichen Sprachregeln außer Kraft setzen oder die Bedeutung eines Programms verändern.

### 1.13.5.3 Bewertungssystem

Zur zusätzlichen Bewertung der Codequalität kann ein Punktesystem eingesetzt werden, das sich konzeptionell an Werkzeugen wie `pylint` orientiert.

Dabei können unterschiedliche Auffälligkeiten mit unterschiedlich hohen Gewichtungen bewertet werden. Schwerwiegendere Probleme erhalten eine höhere Gewichtung als geringfügige Abweichungen von empfohlenen Konventionen.

Eine solche Bewertung kann sowohl für einzelne Dateien als auch für ein vollständiges Projekt ermittelt werden. Projekte können außerdem Grenzwerte festlegen, ab denen eine bestimmte Bewertung als nicht mehr ausreichend gilt.

Eine numerische Bewertung ist jedoch nur eine Orientierungshilfe. Sie stellt weder einen vollständigen Qualitätsnachweis dar noch erlaubt sie einen zuverlässigen Vergleich unterschiedlicher Projekte ohne Berücksichtigung ihrer jeweiligen Anforderungen und Kontexte.

### 1.13.5.4 Trennung von Sprachkonformität und Qualitätsbewertung

Ein Bewertungssystem dient ausschließlich der zusätzlichen Einschätzung von Codequalität und Stil. Es ersetzt nicht die verbindlichen Regeln der Sprache.

Compilerfehler bleiben unabhängig von einer solchen Bewertung bestehen. Ebenso werden Warnungen und Hinweise entsprechend ihrer jeweiligen Bedeutung behandelt. Projekte können zusätzliche Qualitätsprüfungen aktivieren, ohne dadurch die sprachliche Konformität eines Programms neu zu definieren.

Das Linter-System soll Programmierer dabei unterstützen, einheitlichen, verständlichen und wartbaren Quellcode zu erstellen, ohne die individuelle Gestaltung innerhalb der zulässigen Sprachregeln unnötig einzuschränken.
