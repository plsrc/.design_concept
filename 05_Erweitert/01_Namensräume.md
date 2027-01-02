# 5.1 Namensräume

## 5.1.1 Grundlagen

Namensräume (Namespaces) bilden eigenständige, [qualifizierte Namenskontexte](../01_Grundlagen/05_Scope.md), in denen zusammengehörige Definitionen unter einem gemeinsamen Namen organisiert und über qualifizierte Namen eindeutig angesprochen werden können. Dadurch lassen sich Namenskonflikte zwischen unterschiedlichen Kontexten vermeiden.

Beispielsweise:

```pulsar
namespace math :
  PI : 3.14159
```

Die Definition `PI` gehört zum Namenskontext von `math` und kann über den qualifizierten Namen `math.PI` angesprochen werden.

Namespaces sind eigenständige Namenskontexte und keine gewöhnlichen lexikalischen Scopes. Die allgemeinen Grundlagen zu Scopes und Namensauflösung sind in [Abschnitt 1.5](../01_Grundlagen/05_Scope.md) beschrieben. Insbesondere begründet die Verschachtelung von Namespaces keine gewöhnliche lexikalische Sichtbarkeit zwischen ihren Namenskontexten.

## 5.1.2 Deklaration

Ein Namespace wird mit dem Schlüsselwort `namespace` und einem Namen deklariert. Der anschließende Block enthält die zugehörigen Definitionen.

Namespace-Deklarationen sind auf [Modulebene](../06_Umgebung/03_Dateimodule.md) sowie innerhalb anderer Namespaces zulässig. Sie können nicht innerhalb gewöhnlicher lexikalischer Scopes deklariert werden.

Der Name des Namespace bezeichnet seinen Namenskontext und dient als Bestandteil qualifizierter Namen.

Ein Namespace kann innerhalb seines unmittelbar übergeordneten Namenskontexts nur einmal deklariert werden. Eine nachträgliche Erweiterung durch eine weitere Deklaration desselben Namespace ist nicht zulässig.

## 5.1.3 Verschachtelung

Namespaces können beliebig tief ineinander verschachtelt werden. Jeder verschachtelte Namespace eröffnet einen eigenen Namenskontext.

Beispielsweise:

```pulsar
namespace graphics :
  namespace color :
    namespace rgb :
      red : 0xFF0000
      green : 0x00FF00
      blue : 0x0000FF
```

Die Definitionen können über ihren vollständigen Namenspfad angesprochen werden:

```pulsar
graphics.color.rgb.red
graphics.color.rgb.green
graphics.color.rgb.blue
```

Jeder Namespace besitzt seinen eigenen Namenskontext. Bei einem Wechsel in einen untergeordneten Namespace bezieht sich `self` auf diesen neuen Kontext.

Die Verschachtelung dient ausschließlich der Organisation von Namenskontexten. Sie begründet keine Vererbungshierarchie und führt insbesondere nicht dazu, dass Definitionen übergeordneter Namespaces automatisch im untergeordneten Namenskontext sichtbar werden.

## 5.1.4 Namensauflösung

Die Namensauflösung innerhalb von Namespaces erfolgt über Namenspfade. Die einzelnen Bestandteile eines Pfades werden durch Punkte voneinander getrennt. Dabei wird zwischen relativen und absoluten Pfaden unterschieden.

### 5.1.4.1 Absolute Pfade

Ein absoluter Namenspfad beginnt beim globalen Namenskontext des Moduls. Er kann unabhängig vom aktuellen Namespace verwendet werden.

Beispielsweise:

```pulsar
namespace math :
  PI : 3.14159

namespace graphics :
  namespace color :
    value : math.PI
```

Der Pfad `math.PI` wird vom globalen Namenskontext des Moduls aus aufgelöst und verweist daher unabhängig vom aktuellen Namespace auf `math.PI`.

### 5.1.4.2 Relative Pfade

Ein relativer Namenspfad beginnt beim aktuellen Namespace. `self` dient dabei als ausdrücklicher Ausgangspunkt des Pfades.

Beispielsweise:

```pulsar
namespace graphics :
  namespace color :
    RED : 0xFF0000

  fn () :
    self.color.RED
```

Relative Pfade ermöglichen den Zugriff auf Definitionen des aktuellen und untergeordneter Namenskontexte. Für den Zugriff auf übergeordnete oder andere Namenskontexte muss dagegen der vollständige absolute Pfad angegeben werden. Ein Wechsel in einen übergeordneten Namenskontext über relative Pfadbestandteile ist nicht vorgesehen.

Die Verwendung von `self` innerhalb lexikalischer Scopes ermöglicht außerdem den ausdrücklichen Zugriff auf Definitionen des umschließenden Namespace:

```pulsar
namespace math :
  PI : 3.14159

  circle_area ( radius <float> ) :
    area : self.PI * radius * radius
    return area
```

`self.PI` greift auf die Definition `PI` im Namenskontext von `math` zu. `radius` und `area` sind dagegen lokale Definitionen der Funktion und werden ohne Qualifizierung angesprochen.

### 5.1.4.3 Bevorzugung relativer Namenspfade

Der Compiler gibt einen Hinweis, wenn innerhalb eines Namespace ein absoluter Pfad verwendet wird, obwohl derselbe Zugriff über einen kürzeren relativen Pfad möglich ist.

Beispielsweise:

```pulsar
namespace math :
  PI : 3.14159

  namespace integer :
    max_value : 2147483647

    fn () :
      math.integer.max_value
      math.PI
```

Im obigen Beispiel würde für `math.integer.max_value` die kürzere Schreibweise `self.max_value` vorgeschlagen.

## 5.1.5 Sichtbarkeit

Definitionen innerhalb von Namespaces sind standardmäßig öffentlich zugänglich. Sie können auch außerhalb ihres eigenen Namespace über ihren qualifizierten Namen verwendet werden.

Für die [Einschränkung der Sichtbarkeit](../03_Funktionen/10_Sichtbarkeit.md) stehen die Zugriffsmodifikatoren `private` und `protected` zur Verfügung. Sie legen fest, aus welchen Namenskontexten eine Definition verwendet werden darf:

- `private`: Eine Definition ist ausschließlich innerhalb des unmittelbar umschließenden Namespace zugänglich.
- `protected`: Eine Definition ist innerhalb des unmittelbar umschließenden Namespace sowie dessen untergeordneter Namespaces zugänglich.

Ein qualifizierter Namenspfad allein hebt eine bestehende Zugriffsbeschränkung nicht auf.

## 5.1.6 Namenskonflikte

Innerhalb desselben Namenskontexts darf ein Name nicht mehrfach definiert werden. Das gilt sowohl für gewöhnliche Definitionen als auch für Namespace-Namen.

Das Shadowing-Verbot aus [Abschnitt 1.5](../01_Grundlagen/05_Scope.md) gilt weiterhin innerhalb der lexikalischen Scopes eines Namespace. Eine bereits sichtbare Definition darf nicht durch eine weitere Definition gleichen Namens verdeckt werden.

Gleichlautende Namen in unterschiedlichen Namenskontexten sind dagegen zulässig. Sie werden über ihre jeweiligen qualifizierten Namenspfade eindeutig unterschieden und stehen nicht in einem Shadowing-Verhältnis.

Beispielsweise:

```pulsar
namespace a :
  x <int>

namespace b :
  x <string>
```

Die beiden Definitionen `x` gehören zu unterschiedlichen Namenskontexten. Sie stehen deshalb nicht in einem Shadowing-Verhältnis.

## 5.1.7 Globaler Namenskontext

Innerhalb eines Namespace müssen Definitionen des globalen Namenskontexts über die Referenz `global` angesprochen werden. Ein unqualifizierter Zugriff auf solche Definitionen ist innerhalb eines Namespace nicht zulässig.

`global` bildet dabei den festen Bezugspunkt zum globalen Namenskontext des Moduls und bleibt auch innerhalb verschachtelter Namespaces und lexikalischer Scopes erhalten.

Beispielsweise:

```pulsar
x <int>

namespace a :
  fn () :
    global.x++
    print( global.x )
```

Die Referenz `global` bleibt auch innerhalb verschachtelter Namespaces und lexikalischer Scopes auf den globalen Namenskontext des Moduls bezogen. Ihre allgemeine Bedeutung ist in [Abschnitt 1.5](../01_Grundlagen/05_Scope.md) beschrieben.
