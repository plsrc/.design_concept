# 1.2 Namenskonventionen

## 1.2.1 Zeichen und Aufbau von Bezeichnern

Gewöhnliche Bezeichner dürfen ausschließlich folgende ASCII-Zeichen enthalten:

- Großbuchstaben `A-Z`
- Kleinbuchstaben `a-z`
- Ziffern `0-9`
- Unterstrich `_`

Ein Bezeichner muss mit einem Buchstaben oder einem Unterstrich beginnen und mindestens einen Buchstaben enthalten.

Ein einzelner Unterstrich am Anfang ist zulässig. Mehrere unmittelbar aufeinanderfolgende Unterstriche am Anfang sind nicht erlaubt. Der alleinstehende Unterstrich `_` ist ebenfalls unzulässig.

Unicode-Zeichen und sonstige Sonderzeichen sind in gewöhnlichen Bezeichnern nicht zulässig.

Für Bezeichner ist keine maximale Länge festgelegt.

## 1.2.2 Groß- und Kleinschreibung

Pulsar unterscheidet bei Bezeichnern zwischen Groß- und Kleinschreibung (case-sensitive).

Bezeichner, die sich ausschließlich durch ihre Groß- und Kleinschreibung unterscheiden, gelten als unterschiedliche Namen.

Beispielsweise sind folgende Bezeichner voneinander verschieden:

```text
test
Test
tEst
teSt
tesT
TEst
TEST
```
