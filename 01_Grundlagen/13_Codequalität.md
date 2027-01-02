# 1.13 Codequalität

Die Qualität von Pulsar-Quellcode ist ein wesentliches Ziel der Sprach- und Werkzeugentwicklung. Gut strukturierter, verständlicher und konsistenter Code erleichtert die Zusammenarbeit, reduziert die Fehleranfälligkeit und verbessert die langfristige Wartbarkeit von Programmen.

Dieser Abschnitt beschreibt Grundsätze, Formatierungskonventionen und Empfehlungen für die Entwicklung qualitativ hochwertigen Pulsar-Codes. Dabei werden verbindliche Sprachregeln, empfohlene Konventionen und freiwillige Vorschläge voneinander unterschieden. Die Regeln bestimmen die sprachliche Konformität. Konventionen können durch [Compiler- oder Linterhinweise](../07_Ökosystem/01_Compilerarchitektur.md) unterstützt werden. Vorschläge dienen ausschließlich als Orientierung und haben keinen Einfluss auf die Kompilierung.

Codequalität ist dabei nicht mit Formatierung gleichzusetzen. Eine einheitliche Darstellung kann die Lesbarkeit fördern, sagt für sich genommen jedoch wenig über Korrektheit, Verständlichkeit, Wartbarkeit oder die Eignung einer Implementierung aus.

## 1.13.1 Einordnung und Grundsätze

Die in diesem Abschnitt beschriebenen Qualitätsmerkmale ergänzen die eigentlichen Sprachregeln. Sie sollen gute Implementierungen fördern, ohne zulässige Programmierweisen unnötig einzuschränken.

Dabei gelten folgende Grundsätze:

- **Korrektheit:** Das Programm soll die beabsichtigte Funktion zuverlässig und nachvollziehbar erfüllen.
- **Lesbarkeit:** Struktur, Namen und Kontrollfluss sollen möglichst leicht verständlich sein.
- **Einfachheit:** Unnötige Komplexität und überflüssige Abstraktionen sollen vermieden werden.
- **Konsistenz:** Zusammengehöriger Quellcode soll einheitlichen Konventionen folgen.
- **Wartbarkeit:** Änderungen und Erweiterungen sollen mit möglichst geringem Risiko möglich sein.
- **Nachvollziehbarkeit:** Entscheidungen und nicht offensichtliche Zusammenhänge sollen bei Bedarf erkennbar dokumentiert sein.
- **Angemessene Modularität:** Funktionalität soll sinnvoll abgegrenzt werden, ohne eine unnötig kleinteilige Struktur zu erzwingen.

Diese Grundsätze können miteinander in Konflikt stehen. Ihre Bewertung muss deshalb den jeweiligen Kontext berücksichtigen. Keine einzelne Kennzahl und keine isolierte Konvention kann die Qualität eines Programms vollständig bestimmen.
