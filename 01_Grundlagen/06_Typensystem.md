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
