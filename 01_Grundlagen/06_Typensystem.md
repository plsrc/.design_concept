# 1.6 Typensystem

## 1.6.1 Grundsätze

Pulsar verwendet ein streng statisches Typsystem. Typinformationen werden grundsätzlich zur [Compilezeit](../07_Ökosystem/02_Build.md) geprüft. Der Typ einer Variablen ist fest und kann sich während der [Laufzeit](../06_Umgebung/04_Programmausführung.md) nicht verändern.

Jeder Wert besitzt einen Typ. Dieser bestimmt, welche Werte einer [Variablen](../03_Funktionen/02_Variablen.md) zugewiesen werden dürfen und welche Operationen mit dem Wert zulässig sind.

Das Typsystem unterstützt explizite Typangaben, Typinferenz und Union-Typen. Der [Compiler](../07_Ökosystem/01_Compilerarchitektur.md) prüft die Typkompatibilität von Zuweisungen und Ausdrücken anhand der verfügbaren Typinformationen.

Dynamisch erst zur Laufzeit bekannte Typinformationen werden durch den speziellen Typ `unknown` repräsentiert. Auch in diesem Fall bleibt Pulsar streng typisiert.

Das Typsystem kennt keinen universellen Typ `any`, der eine uneingeschränkte Verwendung von Werten ohne Typprüfung ermöglicht.
