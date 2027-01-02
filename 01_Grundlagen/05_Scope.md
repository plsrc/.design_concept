# 1.5 Scope und Namensauflösung

## 1.5.1 Grundlagen

Ein Scope (Gültigkeitsbereich) bestimmt, innerhalb welchen Bereichs Definitionen sichtbar und verwendbar sind. Jeder [Block](./04_Blockmodell.md) eröffnet einen eigenen Scope. Auch Klammerungen mit `()` definieren grundsätzlich einen eigenständigen, in sich geschlossenen Scope.

Scopes können ineinander verschachtelt sein. Ein innerer Scope kann auf Definitionen aus übergeordneten Scopes zugreifen. Umgekehrt sind Definitionen eines inneren Scopes außerhalb dieses Scopes nicht sichtbar.

Die Namensauflösung erfolgt lexikalisch anhand der syntaktischen Verschachtelung und des jeweiligen Definitionskontexts. Der Ort, an dem eine Funktion oder ein anderer verzögert ausgewerteter Block aufgerufen wird, verändert dessen ursprünglichen Namenskontext nicht.

Die Existenz eines eigenen Scopes ist unabhängig davon, ob der zugehörige Block einen Wert bildet oder ausschließlich der Steuerung des [Kontrollflusses](../04_Kontrollfluss/01_Kontrollfluss.md) dient. Wertbildende Blöcke und Kontrollflussblöcke folgen daher denselben grundsätzlichen Regeln der Scope-Verschachtelung.

## 1.5.2 Block-Scopes und Klammer-Scopes

Jeder durch einen Doppelpunkt eröffnete Block besitzt einen eigenen Scope. Dies gilt unabhängig davon, ob der Block zu einer [Funktionsdefinition](../03_Funktionen/03_Funktionen.md), einer [Variablendefinition](../03_Funktionen/02_Variablen.md), einer Kontrollflussstruktur oder einem anderen Sprachkonstrukt gehört.

Klammerungen mit `()` eröffnen ebenfalls grundsätzlich einen eigenen Scope. Gehören eine oder mehrere Klammerungen zum Ausdruck vor einem Blockdoppelpunkt, werden die betreffenden Klammer-Scopes in den zugehörigen Block übernommen.

Diese Regel gilt unabhängig davon, zu welchem Sprachkonstrukt der Block gehört. Sie betrifft insbesondere Funktionsdefinitionen, Variablen- und andere Definitionen, Kontrollflussstrukturen sowie wertbildende Konstrukte.

Die Übernahme ermöglicht es, auf Definitionen aus den betreffenden Klammer-Scopes innerhalb des zugehörigen Blocks zuzugreifen. Die Klammer-Scopes behalten dabei ihre Eigenständigkeit und werden nicht mit dem Scope des Blockkörpers zusammengelegt.

Beispielsweise:

```pulsar
fn ( a <int>, b <int> ) : a + b
```

Auch ein Block innerhalb der Parameterklammer kann auf diese Weise einen Wert und seinen Scope einbringen:

```pulsar
fn ( a <int>, b <int> : 42 ) : a + b
```

Verschachtelte Klammer-Scopes werden dagegen nicht automatisch übernommen:

```pulsar
fn ( a <int>, ( b : 42 ) ) : a + b
```

Diese Schreibweise ist syntaktisch unzulässig.

Die Übernahme gilt ebenso für Kontrollflussstrukturen und zusammengesetzte Ausdrücke. Auch mehrere Klammer-Scopes innerhalb eines solchen Ausdrucks können übernommen werden, sofern sie zum jeweiligen Block gehören:

```pulsar
if ( a : 10 ) + ( b : 20 ) > 42 : print( a + b )
```

Beide Klammer-Scopes gehören zum Ausdruck der Kontrollflussstruktur. Die darin definierten Variablen sind deshalb im Kontrollflussblock sichtbar.

Entsprechendes gilt für wertbildende Konstrukte:

```pulsar
res : match ( x : 42 ) :
  is <int> : x
  default : 0
```

Die Scope-Übernahme setzt einen zugehörigen Block voraus. Eine gewöhnliche Klammerung ohne einen solchen Block bleibt ein eigenständiger, geschlossener Scope.

Die Übernahme gilt nicht für `::`. Dieser Operator gehört zu den [besonderen Operatoren für Variablenzuweisungen mit Berechnung](./09_Operatoren.md#191114-bedingte-zusammengesetzte-zuweisungen) und stellt keine eigenständige Konstruktion mit einem vorangestellten Klammer-Scope und zugehörigem Block dar.

## 1.5.3 Sichtbarkeit und lexikalische Namensauflösung

Ein Name ist innerhalb seines Definitions-Scopes und aller darin liegenden, untergeordneten Scopes sichtbar, soweit keine andere Regel den Zugriff einschränkt.

Ein innerer Scope kann somit auf Variablen und andere Definitionen äußerer Scopes zugreifen. Die Sichtbarkeit reicht über sämtliche Verschachtelungsebenen hinweg.

Beispielsweise:

```pulsar
x : 42

fn () :
  print( x )
```

Der Funktionsblock kann auf `x` zugreifen, da die Variable in einem übergeordneten Scope definiert wurde.

Die Sichtbarkeit richtet sich ausschließlich nach dem lexikalischen Definitionskontext. Ein Aufruf innerhalb eines anderen Scopes erweitert diesen Kontext nicht:

```pulsar
add () : x++

namespace a :
  x : 0
  fn () : add()
```

Der Zugriff auf `x` innerhalb von `add` ist unzulässig, sofern im Definitionskontext von `add` kein entsprechendes `x` existiert. Dass `add` innerhalb eines Scopes aufgerufen wird, in dem `x` definiert ist, ändert daran nichts.

Definitionen innerhalb eines Scopes werden außerhalb dieses Scopes nicht sichtbar. Insbesondere können äußere Scopes nicht auf Namen zugreifen, die ausschließlich in untergeordneten Scopes definiert wurden.

## 1.5.4 Definitionen, Bindungen und Shadowing

Shadowing bezeichnet das Verdecken einer bereits sichtbaren Definition durch eine weitere Definition gleichen Namens in einem untergeordneten Scope.

Shadowing ist in Pulsar grundsätzlich nicht zulässig.

Existiert ein Name bereits im aktuellen Scope, wird eine erneute Definition mit `:` als Zuweisung behandelt. Eine solche Zuweisung ist ausschließlich bei veränderlichen Variablen zulässig. Andere Definitionen können nicht überschrieben werden.

Auch die Definition eines bereits sichtbaren Namens in einem untergeordneten Scope ist unzulässig. Das Verbot gilt unabhängig davon, ob die bestehende Definition eine Variable, Konstante oder eine andere Art von Definition ist.

Eine neue Variable wird erst nach vollständiger Auswertung ihres Definitionsblocks gebunden. Innerhalb des eigenen Definitionsblocks ist sie daher noch nicht sichtbar.

Beispielsweise ist folgende Schreibweise unzulässig:

```pulsar
x :
  y : x
```

Sofern kein bereits vorhandenes `x` in einem übergeordneten Scope existiert, kann innerhalb des Definitionsblocks nicht auf die gerade definierte Variable zugegriffen werden.

Dagegen ist folgende Verschachtelung zulässig:

```pulsar
x : x : x : x : 42
```

Die inneren Blöcke werden jeweils vollständig ausgewertet, bevor die zugehörige äußere Bindung entsteht. Es liegt daher kein Shadowing vor.

Das Shadowing-Verbot betrifft lexikalisch überlappende Sichtbarkeitsbereiche. Gleichlautende Namen in unterschiedlichen, ausdrücklich qualifizierten Namenskontexten sind davon nicht betroffen.

## 1.5.5 Äußere Variablen und Seiteneffekte

Ein untergeordneter Scope darf auf bereits definierte veränderliche Variablen äußerer Scopes zugreifen und diese verändern.

Die Zuweisung erfolgt dabei an die bereits vorhandene Bindung. Es entsteht keine neue Variable im untergeordneten Scope.

Beispielsweise:

```pulsar
x <int>

fn () :
  x : 42
```

Die Zuweisung verändert die äußere Variable `x`.

[Seiteneffekte](../05_Erweitert/06_Seiteneffekte.md) sind unabhängig vom Rückgabewert eines Blocks. Ein untergeordneter Block kann somit eine äußere Variable verändern und gleichzeitig einen eigenen Blockwert an den umgebenden [Ausdruck](./10_Ausdrücke.md) zurückgeben.

Das gilt auch innerhalb zusammengesetzter Ausdrücke wie Tupeln und Arrays:

```pulsar
x <int>
a : ( x : 42, true )
```

Nach der Auswertung enthält `x` den Wert `42` und `a` das Tupel `( 42, true )`.

Ebenso:

```pulsar
x <int>
a : [ x : 42, true ]
```

Hier enthält `x` ebenfalls den Wert `42` und `a` das Array `[ 42, true ]`.

Der untergeordnete Block besitzt dabei weiterhin seinen eigenen Scope. Sein Ergebnis wird als Bestandteil des umgebenden Ausdrucks verwendet.

## 1.5.6 Verzögerte Blockauswertung und Rekursion

Bei Konstruktionen mit vorangestellten `()` wird ein Block zunächst definiert und an den zugehörigen Namen gebunden. Seine Auswertung erfolgt erst durch einen entsprechenden Aufruf.

Der Name ist dadurch bereits gebunden, wenn der Funktionsblock später [ausgewertet](../03_Funktionen/01_Auswertung.md) wird. Rekursive Aufrufe können deshalb nach den gewöhnlichen Regeln der lexikalischen Namensauflösung erfolgen.

Beispielsweise:

```pulsar
factorial ( n <int> ) <int> :
  if n <= 1 : return 1
  else : return n * factorial( n - 1 )
```

Der rekursive Aufruf von `factorial` kann auf die bereits bestehende Funktionsbindung zugreifen.

Die expliziten Rückgaben sind erforderlich, weil `if` und `else` [Kontrollflussstrukturen](../04_Kontrollfluss/02_Bedingungen.md) sind und selbst keine implizite Rückgabe auslösen. Die Rückgaben durchlaufen die Kontrollflussblöcke und beenden den umschließenden wertbildenden Funktionsblock, siehe [Abschnitt 1.4](./04_Blockmodell.md).

Rekursion erfordert somit keine besondere Selbstreferenzregel und kein implizites `this` oder `self`. Sie ergibt sich unmittelbar aus der verzögerten Auswertung und der gewöhnlichen Namensauflösung.

Diese Eigenschaft gilt für entsprechend verzögert definierte Blöcke. Kontrollflussstrukturen werden dagegen unmittelbar ausgewertet und folgen nicht diesem Modell.

## 1.5.7 Qualifizierte Namenskontexte

Neben gewöhnlichen lexikalischen Scopes existieren eigenständige Namenskontexte. Auch der Top-Level-Scope eines Moduls bildet einen solchen Namenskontext. Weitere Namenskontexte können innerhalb eines Moduls entstehen und jeweils eigene Definitionen enthalten.

Definitionen innerhalb eines Namenskontexts können über einen qualifizierten Namenspfad angesprochen werden. Dabei werden die Namen der beteiligten Kontexte durch Punkte voneinander getrennt.

Beispielsweise:

```pulsar
a.b.c.add()
```

Gleichlautende Namen in unterschiedlichen Namenskontexten stellen kein Shadowing dar, da sie über ihre jeweiligen Kontexte eindeutig unterschieden werden.

Auch [Dateimodule](../06_Umgebung/03_Dateimodule.md) besitzen jeweils einen eigenen Top-Level-Namenskontext. Beim gewöhnlichen [Modulimport](../06_Umgebung/02_Import_Export.md) wird dieser Namenskontext unter dem lokalen Importnamen im TL-Scope des importierenden Moduls eingebunden. Die exportierten Definitionen werden anschließend über diesen lokalen Importnamen angesprochen. Der lokale Name ergibt sich aus dem letzten Bestandteil der Importquelle oder wird ausdrücklich über einen Alias festgelegt.

Bei einem Elementimport werden ausschließlich die ausdrücklich ausgewählten Definitionen als eigenständige Namen im TL-Scope eingebunden. Der Name des übergeordneten Moduls wird dabei nicht reserviert. Ein globaler Import bindet dagegen sämtliche exportierten Definitionen unmittelbar unter ihren jeweiligen Namen im TL-Scope ein.

Die konkreten Regeln für Modulimporte, Elementimporte, globale Importe und die daraus entstehende Namensreservierung sind in [Abschnitt 6.2](../06_Umgebung/02_Import_Export.md) festgelegt. Die Regeln für die Entstehung, Verschachtelung und Sichtbarkeit von Namenskontexten werden in [Abschnitt 5.1](../05_Erweitert/01_Namensräume.md) näher beschrieben.

## 1.5.8 Globale und aktuelle Namenskontexte

Für den expliziten Zugriff auf bestimmte Namenskontexte stehen die reservierten Schlüsselwörter `global` und `self` zur Verfügung.

`global` referenziert den globalen Namenskontext des aktuellen Moduls. Damit können Definitionen des Top-Level-Scopes unabhängig vom aktuellen Scope ausdrücklich angesprochen werden.

Beispielsweise:

```pulsar
x <int>

namespace a :
  x <bool>

  fn () :
    global.x++
    print( self.x )
```

`global` referenziert den globalen Namenskontext des aktuellen Moduls. Die Referenz steht in sämtlichen Scopes zur Verfügung und ermöglicht den expliziten Zugriff auf Definitionen des Top-Level-Scopes. Direkt im Top-Level-Scope ist ihre Verwendung redundant, da dort ohnehin der globale Namenskontext gilt.

`self` referenziert den Namenskontext des jeweils umschließenden [Namespace](../05_Erweitert/01_Namensräume.md). Die Referenz steht ausschließlich innerhalb eines Namespace zur Verfügung und bleibt auch in dessen untergeordneten lexikalischen Scopes erhalten. Dadurch können Definitionen des Namespace unabhängig von der aktuellen lexikalischen Verschachtelung ausdrücklich angesprochen werden.

Beispielsweise:

```pulsar
namespace a :
  x : 42
  out () : print( self.x )
```

Gewöhnliche, nicht qualifizierte Namen werden weiterhin anhand der lexikalischen Namensauflösung aufgelöst. `self` und `global` ermöglichen dagegen den gezielten Zugriff auf einen bestimmten Namenskontext.
