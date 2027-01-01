# 1.12 Kommentare

## 1.12.1 Grundlagen

Kommentare dienen der Dokumentation, Erläuterung und Ergänzung des Quellcodes. Sie sind vollständig optional und können unabhängig voneinander eingesetzt werden. Es besteht keinerlei Verpflichtung, Definitionen, Argumente, Rückgabewerte oder andere Bestandteile vollständig zu dokumentieren.

Kommentare können sowohl freien Text als auch strukturierte Dokumentationsdirektiven enthalten. Die Direktiven ermöglichen eine maschinelle Auswertung, beispielsweise durch IDEs, Dokumentationsgeneratoren oder andere Entwicklungswerkzeuge.

Kommentare sind grundsätzlich nicht Bestandteil der Programmausführung und beeinflussen weder den Programmablauf noch die Auswertungsreihenfolge.

Dokumentationsdirektiven dienen der Ergänzung und Erläuterung des Quellcodes. Informationen, die bereits aus einer Definition hervorgehen, müssen nicht redundant dokumentiert werden. Optionale Angaben, insbesondere Typinformationen, dürfen dennoch ausdrücklich angegeben werden.

## 1.12.2 Kommentarsyntax

Einzeilige Kommentare beginnen mit `--` und erstrecken sich bis zum Ende der jeweiligen Zeile.

```pulsar
-- Dies ist ein Kommentar
a : 42 -- Ein Kommentar hinter einem Ausdruck
```

Ein weiterer Kommentarbeginn innerhalb derselben Zeile hat keine zusätzliche Bedeutung.

Ein Kommentarblock besteht aus einer oder mehreren unmittelbar aufeinanderfolgenden Kommentarzeilen. Eine vollständig leere Zeile beendet den bisherigen Kommentarblock. Ein neuer Kommentarblock beginnt anschließend unabhängig davon.

Leerzeilen zwischen einem Kommentarblock und einer nachfolgenden Definition unterbrechen die Zuordnung nicht.

```pulsar
-- Addiert zwei Integer
-- @arg a <int> Erster Wert
-- @arg b <int> Zweiter Wert
-- @ret <int> Ergebnis

add ( a <int>, b <int> ) : a + b
```

Ein Kommentarblock wird einer nachfolgenden Definition auf derselben Einrückungsebene zugeordnet. Dabei wird ausschließlich der unmittelbar vorausgehende Kommentarblock berücksichtigt. Ist keine entsprechende Definition vorhanden, handelt es sich um einen gewöhnlichen, eigenständigen Kommentar.

```pulsar
-- Hilfsmethoden

-- Addiert zwei Integer
add ( a <int>, b <int> ) : a + b

-- Multipliziert zwei Integer
mul ( a <int>, b <int> ) : a * b
```

Der Kommentar `Hilfsmethoden` ist eigenständig. Die beiden folgenden Kommentarblöcke dokumentieren jeweils die nachfolgende Funktion.

Die allgemeinen Einrückungsregeln der Sprache gelten auch für Kommentare. Kommentarzeilen können keine Blockebenen eröffnen oder beenden.
