# 1.5 Scope und Namensauflösung

## 1.5.1 Grundlagen

Ein Scope (Gültigkeitsbereich) bestimmt, innerhalb welchen Bereichs Definitionen sichtbar und verwendbar sind. Jeder [Block](./04_Blockmodell.md) eröffnet einen eigenen Scope. Auch Klammerungen mit `()` definieren grundsätzlich einen eigenständigen, in sich geschlossenen Scope.

Scopes können ineinander verschachtelt sein. Ein innerer Scope kann auf Definitionen aus übergeordneten Scopes zugreifen. Umgekehrt sind Definitionen eines inneren Scopes außerhalb dieses Scopes nicht sichtbar.

Die Namensauflösung erfolgt lexikalisch anhand der syntaktischen Verschachtelung und des jeweiligen Definitionskontexts. Der Ort, an dem eine Funktion oder ein anderer verzögert ausgewerteter Block aufgerufen wird, verändert dessen ursprünglichen Namenskontext nicht.

Die Existenz eines eigenen Scopes ist unabhängig davon, ob der zugehörige Block einen Wert bildet oder ausschließlich der Steuerung des [Kontrollflusses](../04_Kontrollfluss/01_Kontrollfluss.md) dient. Wertbildende Blöcke und Kontrollflussblöcke folgen daher denselben grundsätzlichen Regeln der Scope-Verschachtelung.
