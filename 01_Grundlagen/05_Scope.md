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
