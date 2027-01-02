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
