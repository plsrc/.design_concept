# 1.1 Grundlagen

## 1.1.1 Zweck und Anspruch

Pulsar ist eine allgemeine Programmiersprache mit dem Anspruch, eine vollumfänglich nutzbare und praxistaugliche Sprache für die Entwicklung realer Software zu sein. Sie ist nicht als rein akademisches Projekt oder als Experimentierfeld für neue Sprachkonzepte gedacht. Sprachdesign und Implementierung verfolgen einen konkreten praktischen Nutzen und sollen eine langfristig sinnvolle Verwendung ermöglichen.

Pulsar soll ein breites Spektrum an Anwendungsgebieten abdecken. Dazu zählen insbesondere die allgemeine Softwareentwicklung, systemnahe Programmierung sowie mathematische und wissenschaftliche Anwendungen. Physik, numerische Berechnungen und Simulationen bilden dabei wichtige Anwendungsgebiete.

Ein wesentliches Ziel ist es, Ausdrucksstärke und Leistungsfähigkeit mit einer verständlichen, konsistenten und möglichst kompakten Sprache zu verbinden.

## 1.1.2 Leitziele

Die Entwicklung von Pulsar orientiert sich an folgenden Leitzielen:

- **Lesbarkeit:** Code soll schnell und eindeutig verständlich sein.
- **Wartbarkeit:** Code soll langfristig leicht zu verändern und zu erweitern sein.
- **Ausdrucksstärke:** Komplexe Sachverhalte sollen sich natürlich und präzise ausdrücken lassen.
- **Kompaktheit:** Häufige und einfache Konstrukte sollen möglichst wenig Schreibaufwand erfordern.
- **Vorhersagbarkeit:** Sprachregeln und Ausführungsverhalten sollen konsistent und nachvollziehbar sein.
- **Eleganz:** Syntax und Semantik sollen harmonisch zusammenpassen.
- **Einheitlichkeit:** Ähnliche Sachverhalte sollen möglichst einheitlich behandelt werden.
- **Einfachheit:** Sprachkonzepte sollen möglichst leicht verständlich und miteinander vereinbar sein.
- **Eigenständigkeit:** Pulsar ist eine eigenständige Programmiersprache mit eigenen Konzepten und Regeln.

Kompaktheit ist ein ausdrücklich angestrebtes Ziel. Sprachkonstrukte sollen möglichst prägnant und ohne unnötigen syntaktischen Aufwand formuliert werden können. Kompakte Schreibweisen sind zu bevorzugen, sofern sie die Lesbarkeit, Verständlichkeit und Eindeutigkeit nicht beeinträchtigen. Eine größere Ausführlichkeit ist dann sinnvoll, wenn sie einen tatsächlichen Mehrwert für die Verständlichkeit oder Strukturierung des Codes bietet.

Darüber hinaus verfolgt Pulsar das Ziel, wiederkehrenden Boilerplate-Code zu reduzieren, typische Programmierfehler durch geeignete Sprachregeln und Syntax möglichst früh zu vermeiden und die Entwicklung sauberen, strukturierten Codes zu fördern.

## 1.1.3 Allgemeine Spracheigenschaften

Pulsar ist eine allgemeine, kompilierte Multiparadigmensprache mit folgenden Eigenschaften:

- Strenges, statisches Typsystem.
- Typprüfung und Prüfung weiterer statisch überprüfbarer Eigenschaften zur Compilezeit.
- Unterstützung imperativer, deklarativer, prozeduraler und funktionaler Programmierkonzepte.
- Eignung für systemnahe Programmierung.
- Direkte Kontrolle über Speicher und Ressourcen.
- Unterstützung echter paralleler Ausführung.
- Unterstützung nebenläufiger und asynchroner Ausführung.
- Native Unterstützung zusammengesetzter Datentypen.
- Native Unterstützung von Tensoren und skalarer sowie tensorbasierter Operationen.
- Leistungsstarkes, Tree-Shakeable Im- und Export-System.
- Integriertes Konfigurationssystem mit Unterstützung für das Zusammenführen mehrerer Konfigurationen und die Verarbeitung von CLI-Argumenten.
- Plattform- und implementierungsunabhängige Sprachdefinition.

Die statische Typisierung und Compilezeitprüfung sollen Fehler möglichst früh erkennbar machen. Die Sprache soll gleichzeitig genügend Kontrolle und Ausdrucksmöglichkeiten bieten, um sowohl anwendungsnahe als auch systemnahe Aufgaben bewältigen zu können.

## 1.1.4 Native Tensorunterstützung

Tensoren sind ein integraler Bestandteil der Sprache und werden nicht ausschließlich durch externe Bibliotheken oder nachträgliche Erweiterungen bereitgestellt.

Pulsar unterstützt grundsätzlich Operationen zwischen Skalaren und Tensoren in allen Kombinationen:

- Skalar mit Skalar
- Skalar mit Tensor
- Tensor mit Skalar
- Tensor mit Tensor

## 1.1.5 Einheitliches Blockmodell

Pulsar implementiert ein einheitliches Modell zur Definition und Auswertung von Blöcken.

## 1.1.6 Compiler und Implementierungsunabhängigkeit

Die Referenzimplementierung des Pulsar-Compilers wird in LLVM entwickelt.

Die Sprache selbst ist unabhängig von dieser Implementierung. Weitere Compilerimplementierungen und Übersetzungsziele sind ausdrücklich möglich, sofern sie die festgelegte Sprachspezifikation einhalten.

Die Sprachdefinition beschreibt somit die verbindliche Semantik und Syntax von Pulsar, nicht die technischen Einzelheiten einer bestimmten Compilerimplementierung.

## 1.1.7 Quelldateien und Module

Jede Quelldatei kann eine eigenständige Bibliothek beziehungsweise ein Modul darstellen.
