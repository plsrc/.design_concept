# 1.7 Zahlensysteme

## 1.7.1 Allgemeines

Pulsar unterstützt mehrere Zahlensysteme und Zahlenschreibweisen, damit Zahlen sowohl in gewöhnlichem Anwendungscode als auch in technischen, mathematischen und hardwarenahen Kontexten kompakt und eindeutig dargestellt werden können.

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
