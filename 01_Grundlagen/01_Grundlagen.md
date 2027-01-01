# 1.1 Grundlagen

## 1.1.1 Zweck und Anspruch

Pulsar ist eine allgemeine Programmiersprache mit dem Anspruch, eine vollumfänglich nutzbare und praxistaugliche Sprache für die Entwicklung realer Software bereitzustellen. Sie ist weder als rein akademisches Projekt noch als Experimentierfeld für neue Sprachkonzepte gedacht. Sprachdesign und Implementierung verfolgen einen konkreten praktischen Nutzen und sollen eine langfristig sinnvolle Verwendung ermöglichen.

Pulsar soll ein breites Spektrum an Anwendungsgebieten abdecken. Dazu zählen insbesondere die allgemeine Softwareentwicklung, die systemnahe Programmierung sowie mathematische und wissenschaftliche Anwendungen. Physik, numerische Berechnungen und Simulationen bilden dabei wichtige Anwendungsgebiete.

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

Kompaktheit ist ein ausdrücklich angestrebtes Ziel. Sprachkonstrukte sollen möglichst prägnant und ohne unnötigen syntaktischen Aufwand formuliert werden können. Kompakte Schreibweisen sind zu bevorzugen, sofern sie die Lesbarkeit, Verständlichkeit und Eindeutigkeit nicht beeinträchtigen. Eine größere Ausführlichkeit ist dann sinnvoll, wenn sie einen tatsächlichen Mehrwert für die Verständlichkeit oder Strukturierung des Codes bietet, siehe [Codeformatierung](./13_Codeformatierung.md).

Darüber hinaus soll Pulsar wiederkehrenden Boilerplate-Code reduzieren, typische Programmierfehler durch geeignete Sprachregeln und Syntax möglichst früh vermeiden und die Entwicklung sauberen, strukturierten Codes fördern.

## 1.1.3 Allgemeine Spracheigenschaften

Pulsar ist eine allgemeine, kompilierte Multiparadigmensprache. Sie unterstützt imperative, deklarative, prozedurale und funktionale Programmierkonzepte und soll sowohl für die allgemeine Anwendungsentwicklung als auch für systemnahe Aufgaben geeignet sein.

Die Sprache bietet direkte Kontrolle über [Speicher und Ressourcen](../05_Erweitert/04_Speicherverwaltung.md). Gleichzeitig unterstützt sie echte [parallele Ausführung sowie nebenläufige und asynchrone Ausführung](../05_Erweitert/05_Nebenläufigkeit.md).

Die Sprachdefinition ist plattform- und implementierungsunabhängig. Ihre Eigenschaften und Regeln gelten unabhängig von einer konkreten [Compilerimplementierung](../07_Ökosystem/01_Compilerarchitektur.md) oder einem bestimmten Übersetzungsziel.

## 1.1.4 Typsystem und Compilezeitprüfung

Pulsar verfügt über ein [strenges, statisches Typsystem](./06_Typensystem.md). Typprüfungen und weitere statisch überprüfbare Eigenschaften werden bereits zur Compilezeit geprüft.

Die statische Typisierung und Compilezeitprüfung sollen dazu beitragen, Programmierfehler möglichst früh erkennbar zu machen.

## 1.1.5 Zusammengesetzte Datentypen und Tensoren

Pulsar bietet native Unterstützung für zusammengesetzte Datentypen und [Tensoren](../02_Datenstrukturen/07_Tensoren.md).

Tensoren sind ein integraler Bestandteil der Sprache und werden nicht ausschließlich durch externe Bibliotheken oder nachträgliche Erweiterungen bereitgestellt.

Pulsar unterstützt grundsätzlich [Operationen](./09_Operatoren.md) zwischen Skalaren und Tensoren in allen Kombinationen:

- Skalar mit Skalar
- Skalar mit Tensor
- Tensor mit Skalar
- Tensor mit Tensor

## 1.1.6 Blockmodell und Scope

Pulsar implementiert ein einheitliches Modell zur Definition und Auswertung von [Blöcken](./04_Blockmodell.md), [Scopes](./05_Scope.md) und zur Namensauflösung.

## 1.1.7 Quelldateien, Module und Bibliotheken

Jede Quelldatei kann eine eigenständige Bibliothek beziehungsweise ein [eigenständiges Modul](../06_Umgebung/03_Dateimodule.md) darstellen.

Pulsar verfügt über ein leistungsfähiges, Tree-Shakeable [Im- und Exportsystem](../06_Umgebung/02_Import_Export.md).

## 1.1.8 Konfigurationssystem

Pulsar verfügt über ein integriertes [Konfigurationssystem](../06_Umgebung/05_Konfiguration.md). Dieses unterstützt das Zusammenführen mehrerer Konfigurationen sowie die Verarbeitung von CLI-Argumenten.

## 1.1.9 Compiler und Implementierungsunabhängigkeit

Die [Referenzimplementierung](../07_Ökosystem/01_Compilerarchitektur.md) des Pulsar-Compilers wird auf Basis von LLVM entwickelt.

Die Sprache selbst ist unabhängig von dieser Implementierung. Weitere Compilerimplementierungen und Übersetzungsziele sind ausdrücklich möglich, sofern sie die festgelegte Sprachspezifikation einhalten.

Die Sprachdefinition beschreibt die verbindliche Semantik und Syntax von Pulsar, nicht die technischen Einzelheiten einer bestimmten Compilerimplementierung.
