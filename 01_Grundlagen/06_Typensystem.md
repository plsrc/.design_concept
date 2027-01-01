# 1.6 Typensystem

## 1.6.1 Grundsätze

Pulsar verwendet ein streng statisches Typsystem. Typinformationen werden grundsätzlich zur [Compilezeit](../07_Ökosystem/02_Build.md) geprüft. Der Typ einer Variablen ist fest und kann sich während der [Laufzeit](../06_Umgebung/04_Programmausführung.md) nicht verändern.

Jeder Wert besitzt einen Typ. Dieser bestimmt, welche Werte einer [Variablen](../03_Funktionen/02_Variablen.md) zugewiesen werden dürfen und welche Operationen mit dem Wert zulässig sind.

Das Typsystem unterstützt explizite Typangaben, Typinferenz und Union-Typen. Der [Compiler](../07_Ökosystem/01_Compilerarchitektur.md) prüft die Typkompatibilität von Zuweisungen und Ausdrücken anhand der verfügbaren Typinformationen.

Dynamisch erst zur Laufzeit bekannte Typinformationen werden durch den speziellen Typ `unknown` repräsentiert. Auch in diesem Fall bleibt Pulsar streng typisiert.

Das Typsystem kennt keinen universellen Typ `any`, der eine uneingeschränkte Verwendung von Werten ohne Typprüfung ermöglicht.

## 1.6.2 Typangaben und Typinferenz

Typen werden innerhalb spitzer Klammern `<>` angegeben. Mehrere mögliche Typen können durch `|` zu einem Union-Typ zusammengefasst werden.

Eine Typangabe kann bei der Definition einer Variablen explizit erfolgen oder durch Typinferenz aus dem Initialisierungswert abgeleitet werden.

Folgende Schreibweisen sind zulässig:

```pulsar
x <int> : 42  -- Expliziter Typ mit Initialisierung
x : 42        -- Typinferenz aus dem Initialisierungswert
x <int>       -- Expliziter Typ ohne Initialisierung
```

Eine Definition ohne explizite Typangabe und ohne Initialisierungswert ist unzulässig, da der Typ nicht bestimmt werden kann.

Der Typ einer Variablen wird bei ihrer Definition festgelegt. Eine spätere Zuweisung verändert den deklarierten Typ nicht.

### 1.6.2.1 Grenzen der Typinferenz

Die Möglichkeiten der Typinferenz sind durch die Grenzen der statischen Analyse beschränkt. Insbesondere bei sehr komplexen oder tief verschachtelten Datenstrukturen kann der Compiler möglicherweise keinen hinreichend konkreten Typ ermitteln. Auch zirkuläre Abhängigkeiten und Referenzen können die Typinferenz erschweren oder verhindern.

Kann ein Typ nicht zuverlässig bestimmt werden, darf der Compiler auf `unknown` zurückfallen. Eine solche Typinferenz entbindet nicht von den regulären Typprüfungen. Werte vom Typ `unknown` müssen vor einer Verwendung als konkreter Typ entsprechend eingegrenzt werden.

## 1.6.3 Initialisierung und Zuweisung

Variablen und Konstanten dürfen zunächst ohne Initialisierungswert definiert werden. In diesem Fall befindet sich die Bindung im Initialisierungszustand `undefined`.

Dieser Initialisierungszustand ist unabhängig vom deklarierten Typ. Eine Variable mit dem Typ `int` kann daher zunächst `undefined` sein, ohne dass `undefined` Bestandteil ihres deklarierten Typs sein muss.

Die erste Initialisierung muss einen Wert liefern, der mit dem deklarierten Typ kompatibel ist. Nach der Initialisierung sind ausschließlich Zuweisungen zulässig, deren Werte mit dem deklarierten Typ kompatibel sind.

`undefined` darf nach der Initialisierung nur dann ausdrücklich zugewiesen werden, wenn es Bestandteil des deklarierten Typs ist.

Beispiele:

```pulsar
x <int>          -- Zunächst undefined
x : 42           -- Gültige Initialisierung
x : 100          -- Gültige Zuweisung
x : undefined    -- Fehler

y <int|null>     -- Zunächst undefined
y : null         -- Gültige Initialisierung
y : 42           -- Gültige Zuweisung
y : undefined    -- Fehler

z <int?>         -- Zunächst undefined
z : 42           -- Gültige Initialisierung
z : null         -- Gültige Zuweisung
z : undefined    -- Gültige Zuweisung
```

Der deklarierte Typ bleibt während der gesamten Lebensdauer einer Variablen unverändert.

### 1.6.3.1 Konstanten ohne Initialisierungswert

Auch Konstanten dürfen ohne Initialisierungswert definiert werden. Da Konstanten nach ihrer Definition nicht mehr zugewiesen werden können, bleibt eine solche Konstante dauerhaft `undefined`.

Folgende Definitionen sind gültig:

```pulsar
_EINE_KONSTANTE : undefined
UNDEF <undefined>
```

Die erste Konstante wird ausdrücklich mit dem Wert `undefined` initialisiert. Bei der zweiten wird der Typ `undefined` explizit angegeben; ein Initialisierungswert ist nicht erforderlich.

Bei folgender Definition muss der Compiler mindestens eine Warnung ausgeben:

```pulsar
PI <int>
```

Die Konstante besitzt den deklarierten Typ `int`, erhält jedoch keinen Initialisierungswert. Da eine nachträgliche Initialisierung nicht möglich ist, kann sie dauerhaft keinen gültigen `int`-Wert enthalten. Dies gilt für alle Typen abgesehen von `undefined`.

### 1.6.3.2 Mehrfachdeklaration

Mehrere Variablen können innerhalb einer gemeinsamen Deklaration definiert werden. Die Typangabe gilt dabei für alle aufgeführten Bezeichner.

```pulsar
x, y <int>
```

## 1.6.4 Primitive Typen

Pulsar stellt folgende primitive Grundtypen bereit: `bool`, `byte`, `int`, `bigint`, `float`, `decimal`, `char`, `string`, `null`, `void`, `undefined`, `unknown` und `never`.

Die primitiven Typen bilden die Grundlage für zusammengesetzte Typen und weiterführende Sprachkonstrukte.

### 1.6.4.1 Boolescher Typ

`bool` repräsentiert einen Wahrheitswert. Er besitzt genau zwei mögliche Werte:

```pulsar
true
false
```

### 1.6.4.2 Numerische Typen

Pulsar stellt fünf primitive numerische Typen bereit:

- `byte`: Vorzeichenlose Ganzzahl mit 8 Bit.
- `int`: Vorzeichenbehaftete Ganzzahl mit 64 Bit.
- `bigint`: Vorzeichenbehaftete Ganzzahl mit beliebiger Genauigkeit.
- `float`: Gleitkommazahl nach IEEE 754 Binary64.
- `decimal`: Dezimalgleitkommazahl nach IEEE 754 Decimal64.

Die Wertebereiche, Genauigkeiten und arithmetischen Eigenschaften der numerischen Typen werden in [Abschnitt 2.2](../02_Datenstrukturen/02_Zahlen.md) behandelt.

### 1.6.4.3 Zeichen und Zeichenketten

`char` repräsentiert einen einzelnen Unicode Scalar Value.

`string` repräsentiert eine geordnete Sequenz von Zeichen.

Die Verarbeitung und interne Repräsentation von Zeichen und Zeichenketten werden in [Abschnitt 1.8](./08_Zeichensatz.md) sowie für weiterführende Operationen in [Abschnitt 2.3](../02_Datenstrukturen/03_Zeichenketten.md) definiert.

### 1.6.4.4 Nullwert

`null` repräsentiert einen ausdrücklich vorhandenen Nullwert.

Es handelt sich um einen eigenständigen Wert, der weder mit `undefined` noch mit `void` identisch ist.

Eine Variable darf `null` nur dann als regulären Wert erhalten, wenn `null` Bestandteil ihres deklarierten Typs ist.

Beispiel:

```pulsar
x <int|null> : null
y <int> : null -- Typfehler
```

### 1.6.4.5 Void-Typ

`void` repräsentiert einen eigenständigen Wert, der insbesondere als Ergebnis eines Blocks auftreten kann, der keinen regulären Rückgabewert liefert.

Ein Block kann `void` als Ergebnis besitzen, wenn seine Auswertung nach den Regeln aus [Abschnitt 1.4](./04_Blockmodell.md) keinen regulären Rückgabewert ergibt. Das gilt gleichermaßen für gewöhnliche Blöcke und Funktionsblöcke.

`void` ist von `undefined` verschieden. Beide Werte sind jedoch im Sinne der nicht-strikten Gleichheitsprüfung gleichwertig. Eine strikte Gleichheitsprüfung unterscheidet sie.

`void` kann als Ergebnis einer Blockauswertung auftreten und entsprechend weiterverwendet werden. Seine Behandlung als Wert und Typ richtet sich nach den allgemeinen Regeln des Typsystems.

### 1.6.4.6 Undefined-Typ

`undefined` repräsentiert einen undefinierten Wert.

Der Typ `undefined` kann ausdrücklich angegeben und als Bestandteil eines anderen Typs verwendet werden.

Unabhängig davon kennzeichnet `undefined` den anfänglichen Initialisierungszustand einer Variablen, solange noch kein Initialisierungswert zugewiesen wurde. Dieser Zustand ist vom deklarierten Typ der Variablen unabhängig.

Eine noch nicht initialisierte Variable darf nicht wie eine regulär initialisierte Variable verwendet werden. Der Compiler muss eine Verwendung verhindern, wenn der nicht initialisierte Zustand zur Compilezeit feststeht.

### 1.6.4.7 Unbekannter Typ

`unknown` repräsentiert einen Wert, dessen konkreter Typ erst zur Laufzeit bekannt ist.

Es ist der oberste Typ des Typsystems und kann Werte beliebiger anderer Typen aufnehmen, einschließlich `null`, `void` und `undefined`.

Ein Wert vom Typ `unknown` darf nicht unmittelbar wie ein Wert eines konkreten Typs verwendet oder diesem zugewiesen werden. Vor einer solchen Verwendung muss sein tatsächlicher Typ durch Type Narrowing eingegrenzt werden.

[Type Narrowing](#168-type-narrowing) ist Bestandteil der nativen Sprachsemantik.

### 1.6.4.8 Typ ohne gültige Werte

`never` repräsentiert einen Typ ohne gültige Werte.

Ein Ausdruck vom Typ `never` liefert niemals einen regulären Wert und kann deshalb jeden erwarteten Typ erfüllen.

Funktionen mit dem Rückgabetyp `never` kehren niemals regulär zum Aufrufer zurück.

Beispiel:

```pulsar
error ( message <string> ) <never> : throw message
```

## 1.6.5 Union-Typen

Ein Union-Typ fasst mehrere mögliche Typen zu einem gemeinsamen Typ zusammen. Die einzelnen Bestandteile werden durch `|` getrennt.

Ein Wert kann einem Union-Typ zugewiesen werden, wenn sein tatsächlicher Typ mit mindestens einem Bestandteil der Union kompatibel ist.

Beispiel:

```pulsar
x <int|float>
x : 42
x : 3.14
```

Der deklarierte Typ bleibt auch bei einer Zuweisung unverändert. Eine Zuweisung eines Wertes aus einem anderen Bestandteil der Union ändert lediglich den enthaltenen Wert.

Die Verwendung eines Union-Wertes richtet sich nach den Operationen, die für seinen jeweils möglichen Typ zulässig sind. Ist eine Operation nicht für alle möglichen Typen gültig, muss der tatsächliche Typ zunächst durch [Type Narrowing](#168-type-narrowing) eingegrenzt werden.

## 1.6.6 Optionale Typen

Ein Fragezeichen `?` am Ende einer Typangabe erweitert den angegebenen Typ um `null` und `undefined`.

Die Schreibweise ist eine Kurzform für einen entsprechenden Union-Typ.

```pulsar
<int?>       -- Entspricht <int|null|undefined>
<int|float?> -- Entspricht <int|float|null|undefined>
```

Das Fragezeichen muss sich auf mindestens einen konkreten Typ beziehen. Eine alleinstehende Angabe `<?>` ist unzulässig.

Die optionale Erweiterung betrifft ausschließlich die Menge der zulässigen Werte. Sie verändert nicht den Initialisierungszustand einer Variablen.

## 1.6.7 Kontextabhängiger Typ

Das Schlüsselwort `this` bezeichnet innerhalb einer Typangabe den konkreten Typ der aktuellen Instanz. Es ermöglicht Typangaben, die sich auf den tatsächlichen Instanztyp beziehen, ohne diesen explizit benennen zu müssen.

Dies ist insbesondere bei Vererbung relevant, da `this` den konkreten Typ der Instanz bezeichnet und nicht zwangsläufig den Typ, in dem das betreffende Konstrukt definiert wurde.

`this` ist ausschließlich innerhalb eines gültigen Instanzkontexts verfügbar. Außerhalb dieses Kontexts ist die Verwendung unzulässig.

vgl. [3.7 Objektorientierte Programmierung](../03_Funktionen/07_OOP.md)

## 1.6.8 Type Narrowing

Type Narrowing bezeichnet die kontextabhängige Verengung eines bestehenden Typs anhand einer Typprüfung. Der deklarierte Typ einer Variablen bleibt dabei unverändert. Lediglich der für den jeweiligen Kontext bekannte mögliche Typ wird eingeschränkt.

Für explizite Typprüfungen stehen `is` und `is not` zur Verfügung. Beide Ausdrücke liefern einen booleschen Wert.

```pulsar
value <int|string>

if value is <int> :
  -- value ist hier int
else :
  -- value ist hier string
```

Auch mehrere Typen können gleichzeitig geprüft werden:

```pulsar
x <char|string|bool|int>

if x is <char|string> :
  -- x ist hier char|string

if x is not <int> :
  -- x ist hier char|string|bool
```

Ergibt eine Typenverengung keinen möglichen Typ, entspricht das Ergebnis `never`.

Type Narrowing kann unter anderem innerhalb von `if/else`, `switch` und `match` genutzt werden.

## 1.6.9 Type Casting

Typkonvertierungen erfolgen ausschließlich über entsprechende Funktionen der [Standardbibliothek](../07_Ökosystem/03_Standardbibliotheken.md). Eine eigene Casting-Syntax ist nicht vorgesehen.

Die Konvertierungsfunktionen erzeugen einen Wert des angeforderten Typs. Der Typ der ursprünglichen Bindung bleibt unverändert. Das Verhalten und die Fehlerbehandlung der einzelnen Konvertierungen werden durch die Standardbibliothek definiert.

vgl. [5.11 Casting](../05_Erweitert/11_Casting.md)

## 1.6.10 Type Assertion

Das Schlüsselwort `assert` ermöglicht die explizite Prüfung und Bestätigung des Typs eines Wertes zur Laufzeit. Bei erfolgreicher Prüfung liefert der Ausdruck den ursprünglichen Wert mit dem angegebenen Typ zurück. Der Typ der ursprünglichen Bindung bleibt unverändert.

Die Syntax lautet:

```pulsar
value assert <type>
```

Schlägt die Typprüfung fehl, wird eine [Exception](../04_Kontrollfluss/06_Exceptions.md) ausgelöst. Mit `throw` kann eine eigene Exception angegeben werden. Ohne explizite Angabe wird eine standardisierte Exception ausgelöst.

```pulsar
x <unknown>

y <int> : x assert <int> throw "Kein Integer"
```

Eine Type Assertion kann eine explizite Typprüfung mit anschließender Zuweisung ersetzen:

```pulsar
y <int>

if x is not <int> :
  throw "Kein Integer"
else :
  y : x
```

Im Gegensatz zur Typenverengung bestätigt eine Type Assertion den Typ des zurückgegebenen Wertes unabhängig vom umgebenden [Kontrollfluss](../04_Kontrollfluss/01_Kontrollfluss.md).

## 1.6.11 Komplexe Typen

Neben den primitiven Typen unterstützt Pulsar native komplexe Typen. Sie ermöglichen die Darstellung strukturierter Daten und verschiedener Arten von Sammlungen, ohne dafür auf externe Bibliotheken angewiesen zu sein.

Die folgenden Typen sind Bestandteil der Sprache. Ihre konkreten Eigenschaften, Zugriffsmöglichkeiten und Operationen werden in den jeweils angegebenen Abschnitten beschrieben.

### 1.6.11.1 Geordnete Sammlungen

Pulsar unterstützt sprachinterne Typen für geordnete Sammlungen:

- `arr<T>` – geordnete Sammlung von Elementen eines einheitlichen Typs, vgl. [2.4 Arrays, Maps und Sets](../02_Datenstrukturen/04_Arrays.md).
- `tuple<T1, T2, ...>` – geordnete, strukturell definierte Sammlung, deren Elemente unterschiedliche Typen besitzen können, vgl. [2.5 Tupel und Paare](../02_Datenstrukturen/05_Tupel.md).
- `pair<A, B>` – spezieller Tupeltyp mit genau zwei Elementen.

### 1.6.11.2 Assoziative und eindeutige Sammlungen

Für assoziative und eindeutige Sammlungen sieht Pulsar folgende Typen vor, die in [Abschnitt 2.4](../02_Datenstrukturen/04_Arrays.md) weiterführend erläutert werden:

- `map<K, V>` – Sammlung von Schlüssel-Wert-Paaren mit festgelegten Schlüssel- und Werttypen.
- `set<T>` – Sammlung eindeutiger Werte eines einheitlichen Typs.

### 1.6.11.3 Objekttypen

`obj<{...}>` ist ein strukturierter Typ mit benannten Eigenschaften und jeweils festgelegten Typen. Details in [Abschnitt 2.6](../02_Datenstrukturen/06_Objekte.md).

### 1.6.11.4 Tensoren

Tensoren werden in Pulsar nativ unterstützt, ihre Typen werden in [Abschnitt 2.7](../02_Datenstrukturen/07_Tensoren.md) erläutert:

- `tensor<T>` – mehrdimensionale numerische Datenstruktur mit Elementen eines festgelegten Typs.
- `vector<T>` – eindimensionale Ausprägung eines Tensors.
- `matrix<T>` – zweidimensionale Ausprägung eines Tensors.

`vector<T>` und `matrix<T>` sind spezialisierte Formen von `tensor<T>` und keine unabhängigen Typfamilien.

## 1.6.12 Besondere Typen

Pulsar stellt neben den allgemeinen primitiven und komplexen Typen weitere native Typen für spezielle Aufgabenbereiche bereit. Diese besitzen eigene Sprach- und Laufzeitunterstützung und sind nicht lediglich durch Bibliotheken definierte Datentypen.

- `regex` – Typ zur Darstellung und Verarbeitung regulärer Ausdrücke, vgl. [2.8 Reguläre Ausdrücke](../02_Datenstrukturen/08_Regex.md).
- `process` – Typ zur Repräsentation und Verwaltung von Prozessen. Er bildet insbesondere die Grundlage für das Starten und Verwalten von Subprozessen und unterstützt damit die Parallelitätskonzepte der Sprache. Details im Zusammenhang mit [Nebenläufigkeit](../05_Erweitert/05_Nebenläufigkeit.md) und [Runtime](../05_Erweitert/08_Runtime.md).
- `buf` – Typ zur Darstellung und Verarbeitung von Byte-Puffern, vgl. [2.9 Byte-Puffer](../02_Datenstrukturen/09_Puffer.md).

### 1.6.12.1 Aufrufbare Werte

`callable` bezeichnet Werte, die aufgerufen werden können. Der Typ ermöglicht es, aufrufbare Werte unabhängig von ihrer konkreten Implementierung zu beschreiben und beispielsweise als Parameter an andere Funktionen zu übergeben.

Ein Wert vom Typ `callable` kann mit der Aufrufsyntax verwendet werden. Die konkreten Aufrufregeln sowie die Definition und Übergabe von Funktionen werden in [Abschnitt 3.3](../03_Funktionen/03_Funktionen.md) behandelt.

### 1.6.12.2 Ergebniswerte

`result<T, E>` repräsentiert das Ergebnis einer Operation, die entweder erfolgreich abgeschlossen wird oder einen Fehler hervorbringt. `T` bezeichnet den Typ des Erfolgswertes, `E` den Typ des Fehlerwertes.

Der Typ ermöglicht es, Erfolg und Fehler als reguläre, statisch typisierte Ergebnisse darzustellen und explizit weiterzuverarbeiten, ohne dafür ausschließlich auf Exceptions angewiesen zu sein. Die konkrete Verwendung und das Zusammenspiel mit der Fehlerbehandlung werden in [Abschnitt 4.6](../04_Kontrollfluss/06_Exceptions.md) behandelt.

### 1.6.12.3 Iteration

`iter<T>` bezeichnet den sprachintegrierten Typ für Iteratoren, die Werte des Typs `T` bereitstellen, während `generator<T>` den Typ für Generatoren bezeichnet, die solche Werte erzeugen. Die Details beider Typen werden in [Abschnitt 4.5](../04_Kontrollfluss/05_Iteratoren.md) behandelt.

### 1.6.12.4 Asynchrone Aufgaben

`task<T>` bezeichnet den sprachintegrierten Typ zur Repräsentation einer asynchronen Aufgabe, deren Ergebnis den Typ `T` besitzt, vgl. [5.5 Nebenläufigkeit und Parallelität](../05_Erweitert/05_Nebenläufigkeit.md).

## 1.6.13 Pointertypen

Pulsar unterstützt Pointer als eigenständige Typen. Ein Pointer referenziert einen Speicherbereich beziehungsweise einen Wert eines bestimmten Typs.

Die Typnotation verwendet das Präfix `@` vor dem referenzierten Typ:

```pulsar
ptr1 <@int>
ptr2 <@Something>
```

Die Adressoperator- und Dereferenzierungsnotation verwendet ebenfalls `@`:

```pulsar
a : 42
p <@int> : @a
value : @p
```

Dabei bezeichnet `@a` die Adresse von `a`, während `@p` den über `p` referenzierten Wert auswertet.

Pointertypen ermöglichen den expliziten Zugriff auf Speicheradressen und bilden eine Grundlage für systemnahe Programmierung. Ihre genaue Semantik, Verwendung und Einbindung in das [Speichermodell](../05_Erweitert/04_Speicherverwaltung.md) werden in [Abschnitt 5.2](../05_Erweitert/02_Pointer.md) behandelt.

## 1.6.14 Generics und eigene Typen

Pulsar unterstützt generische Typen. Diese ermöglichen Typdefinitionen, die über Typparameter an unterschiedliche konkrete Typen angepasst werden können. Dadurch lassen sich wiederverwendbare Datenstrukturen und Abstraktionen mit statischer Typprüfung realisieren.

Auch die nativen komplexen Typen können generische Parameter verwenden, beispielsweise `arr<T>`, `map<K, V>` und `tensor<T>`.

Die Definition generischer Typen, Typparameter und Constraints wird in [Abschnitt 3.6](../03_Funktionen/06_Generics.md) behandelt.

Darüber hinaus unterstützt Pulsar die Definition eigener Typen und die programmatische Beschreibung ihrer Eigenschaften und Beziehungen zu anderen Typen. Dazu gehören insbesondere die Konzepte `extends` und `implements`, mit denen Typbeziehungen und die Erfüllung definierter Schnittstellen beziehungsweise Anforderungen beschrieben werden können.

Die vollständige Semantik der Definition und Erweiterung eigener Typen sowie der zugehörigen Metaprogrammierung wird in [Abschnitt 5.10](../05_Erweitert/10_Typensystem.md) behandelt.
