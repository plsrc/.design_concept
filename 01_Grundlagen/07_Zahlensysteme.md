# 1.7 Zahlensysteme

## 1.7.1 Allgemeines

Pulsar unterstützt mehrere Zahlensysteme und Zahlenschreibweisen, damit [Zahlen](../02_Datenstrukturen/02_Zahlen.md) sowohl in gewöhnlichem Anwendungscode als auch in technischen, mathematischen und hardwarenahen Kontexten kompakt und eindeutig dargestellt werden können.

Für ganzzahlige Zahlenliterale werden das Dezimal-, Hexadezimal-, Binär- und Oktalsystem unterstützt. Fließkommazahlen können dezimal oder hexadezimal dargestellt werden.

## 1.7.2 Ganzzahlige Zahlensysteme

Ganzzahlige Zahlenliterale können in vier verschiedenen Zahlensystemen angegeben werden.

### 1.7.2.1 Dezimalsystem

Das Dezimalsystem ist die Standardschreibweise für Zahlen und benötigt kein zusätzliches Präfix.

```pulsar
a : 255
b : 1000
c : -42
```

### 1.7.2.2 Hexadezimalsystem

Hexadezimale Zahlen werden durch das Präfix `0x` eingeleitet. Die Ziffern `A` bis `F` können sowohl in Groß- als auch in Kleinschreibung verwendet werden.

```pulsar
a : 0xff
b : 0xFF
c : 0xDEADBEEF
```

### 1.7.2.3 Binärsystem

Binäre Zahlen werden durch das Präfix `0b` eingeleitet. Als Ziffern sind ausschließlich `0` und `1` zulässig.

```pulsar
a : 0b11111111
b : 0b1010
```

### 1.7.2.4 Oktalsystem

Oktale Zahlen werden durch das Präfix `0o` eingeleitet. Als Ziffern sind ausschließlich die Werte `0` bis `7` zulässig.

```pulsar
a : 0o377
b : 0o755
```

## 1.7.3 Zahlengruppierung

Zur besseren Lesbarkeit dürfen innerhalb von Zahlenliteralen Unterstriche als Trennzeichen verwendet werden. Sie haben keinen Einfluss auf den Zahlenwert.

Unterstriche dürfen ausschließlich zwischen zwei gültigen Ziffern stehen. Sie dürfen insbesondere nicht am Anfang oder Ende eines Zahlenliterals, unmittelbar hinter einem Zahlensystempräfix oder unmittelbar vor beziehungsweise nach einem Dezimalpunkt oder Exponentenkennzeichen stehen.

Diese Regel gilt einheitlich für alle unterstützten Zahlensysteme und Zahlenschreibweisen.

```pulsar
a : 1_000_000
b : 0b1111_1111
c : 0xff_ff
d : 0o755_644
e : 1_234.567_890
f : 1.234_567e+10
g : 0xDEAD_BEEF
h : 0x1.8p+1_0
```

Die Gruppierung ist optional und dient ausschließlich der Lesbarkeit. Position und Anzahl der Unterstriche haben keinen Einfluss auf den dargestellten Zahlenwert.

## 1.7.4 Dezimale Fließkommazahlen

Dezimale Fließkommazahlen werden durch einen Dezimalpunkt dargestellt.

```pulsar
a : 2.5
b : 0.1
c : -3.14159
```

Der Dezimalpunkt muss dabei nicht zwingend auf beiden Seiten von Ziffern umgeben sein. Sowohl eine Schreibweise ohne vorangestellte Ziffern als auch eine Schreibweise ohne nachfolgende Ziffern ist zulässig.

```pulsar
a : .5
b : 1.
c : -.25
```

## 1.7.5 Exponentialschreibweise

Dezimale Fließkommazahlen können in Exponentialschreibweise angegeben werden. Dabei wird der Exponent durch `e` eingeleitet.

Der Exponent kann ein optionales positives oder negatives Vorzeichen enthalten. Die Mantisse kann sowohl mit als auch ohne Dezimalpunkt angegeben werden.

```pulsar
a : 1e10
b : 1.5e10
c : 2.5e-3
d : 6.02214076e23
e : 1E+6
```

Die Exponentialschreibweise ist uneingeschränkt zulässig und eignet sich insbesondere zur Darstellung sehr großer oder sehr kleiner Zahlen.

## 1.7.6 Hexadezimale Fließkommazahlen

Hexadezimale Fließkommazahlen verwenden eine hexadezimale Mantisse und einen binären Exponenten, der durch `p` eingeleitet wird.

Der Exponent kann ein optionales positives oder negatives Vorzeichen enthalten. Die Mantisse kann einen Dezimalpunkt enthalten.

```pulsar
a : 0x1.8p+2
b : 0x1p4
c : 0x1.fp-3
```

Das erste Beispiel entspricht dem Dezimalwert `6.0`. Die hexadezimale Mantisse `1.8` entspricht dem Wert `1.5`. Multipliziert mit der Zweierpotenz `2^2` ergibt sich `6.0`.

Der Exponent beschreibt stets eine Potenz zur Basis 2 und ermöglicht dadurch eine eindeutige Darstellung des Zahlenwerts.

Für hexadezimale Fließkommaliterale ist ein Exponent mit `p` erforderlich. Dadurch lassen sie sich eindeutig von ganzzahligen hexadezimalen Literalen unterscheiden.

## 1.7.7 Vorzeichen

Ein vorangestelltes positives oder negatives Vorzeichen ist nicht Bestandteil des Zahlenliterals selbst, sondern wird als entsprechender [unärer Operator](./09_Operatoren.md) verarbeitet.

Vorzeichen können sowohl bei ganzzahligen als auch bei Fließkommaliteralen verwendet werden.

```pulsar
a : -42
b : +255
c : -1.5e-3
d : -0x1.8p+2
```

## 1.7.8 Allgemeine Regeln

Die Schreibweise eines Zahlenliterals bestimmt dessen dargestellten Zahlenwert. Sie legt keine zusätzlichen Eigenschaften für dessen Verwendung oder Verarbeitung fest.

Die unterstützten Zahlensysteme und Zahlenschreibweisen sind unabhängig voneinander definiert. Zahlen können somit entsprechend ihrem jeweiligen Anwendungsfall in der geeigneten Darstellung angegeben werden.
