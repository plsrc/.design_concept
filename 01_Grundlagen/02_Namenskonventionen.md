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

## 1.2.3 Reservierte Schlüsselwörter

Schlüsselwörter sind reservierte Namen und dürfen nicht als gewöhnliche Bezeichner verwendet werden.

Ihre Reservierung gilt unabhängig von der Groß- und Kleinschreibung. Beispielsweise sind `if`, `If` und `IF` gleichermaßen reserviert.

Folgende Schlüsselwörter sind reserviert:

```text
and, as, asserts, async, await, break, case, catch,
const, continue, def, default, defer, delete, do, each,
elif, else, exit, export, extends, fail, fall, false,
finally, for, global, if, implements, import, in, is,
kill, lazy, match, nand, namespace, new, nor, not,
null, of, or, pause, private, protected, pure, readonly,
resume, return, self, spawn, strict, super, switch,
task, this, throw, true, try, type, undefined, use,
void, while, xor, xnor, yield
```

Die Liste der reservierten Schlüsselwörter kann im Zuge der Sprachentwicklung ergänzt oder angepasst werden.
