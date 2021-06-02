## Ausgangslage

Wir hatten bereits mit einer mehr oder weniger funktionierenden Version des normalen Asteroids, die Natalie mit einem Tutorial gebaut hatte, angefangen.
Die war als Referenz ganz nett und wir konnten auch einiges von dem `draw()`-Code am Anfang, bevor wir unsere Grafikassets benutzt haben, übernehmen, aber generell war klar, dass wir ein richtiges Grundgerüst brauchen, damit die einzelnen Features gut voneinander getrennt entwickelbar sind. Dafür hatte ich dann ein kleines Framework geschrieben.

# Layer

Die Grundstruktur sind die beiden Klassen `Layer` und `LayerManager` in [`Layers.pde`](https://www.github.com/benthillerkus/SpaceLovers/blob/master/Layer.pde).

Ein `Layer` kann im Kontext des _Layersystems_ folgende Dinge:
- Er kann über seine `.draw()`-Methode ein Aussehen festlegen
- Jeden Frame wird genau einmal seine `update()`-Methode aufgerufen
- Tastatureingaben behandeln. Jeden Frame wird für jede [Tastatureingabe](#input) `.input()` einmal aufgerufen
- Defaultwerte mit `.reset()` wieder einnehmen
- Mit `hidden` und `frozen` bestimmen, ob er gezeichnet und geupdatet werden will

Das **Layersystem** ist nichts Festes und keine Klasse, sondern einfach nur die Baumstruktur von Layern, die jeweils andere `Layer` beinhalten und Methodenaufrufe weiter nach unten geben. Ganz oben ist die `draw()`-Funktion in der Main-Klasse (in Processing immer der Projektname, hier [`SpaceLovers.pde`](https://www.github.com/benthillerkus/SpaceLovers/blob/master/SpaceLovers.pde)), aus der aus dann zuerst die Update-Methode und dann die Draw-Methode auf dem obersten Layer (hier `layerManager`), der Wurzel sozusagen, aufgerufen werden.

`Layer` ist als Basisklasse gedacht, das heißt, wenn eine Klasse vom Layersystem Gebrauch machen möchte, muss sie `Layer` (oder halt eine Subklasse von `Layer`) extenden.

Eine dieser Subklassen ist der `LayerManager`. Er hat eine Liste an Layern, deren `.draw()`, beziehungsweise `.update()` er jeweils aufruft, wenn seine aufgerufen wird.
Das löst zwei Probleme:
1. Es lassen sich so einfach `Layer` organisieren, ähnlich wie zum Beispiel bei den Ebenen in Photoshop.
2. `Layer` müssen nun bloß einem `LayerManager` hinzugefügt werden, ohne, dass man sich explizit darum kümmern muss, dass Methoden wie `update()` oder `draw()` auch immer korrekt in einem darüberliegenden Layer aufgerufen werden.

## GameObject

Eine andere Subklasse von `Layer` ist das `GameObject`, implementiert in [`GameObject.pde`](https://github.com/benthillerkus/SpaceLovers/blob/master/GameObject.pde).

Das `GameObject` ist unsere Basisklasse für alle Dinge, die in einer `GameWorld` (implementiert in [`GameWorld.pde`](https://github.com/benthillerkus/SpaceLovers/blob/master/GameObject.pde)) passieren.
Beide Klassen kümmern sich darum, dass die `position`-, `angle`-, `scale`- (und theoretisch auch `z`, aber das benutzen wir nicht; damit wollten wir so parallax-mäßig Planeten im Hintergrund machen) Attribute respektiert werden. Jemand, der `GameObject` extended, kann sich also darauf verlassen, dass sein `GameObject` an der richtigen Stelle mit den richtigen Dimensionen gezeichnet wird. Das vereinfacht den Code, der jeweils in `draw()` gebraucht wird deutlich und ermöglicht auch das standardisierte Verwenden von Attributen wie zum Beispiel `position` durch das [Kollisionssystem](#kollisionen).

Eine `GameWorld` ist nichts weiter als ein `LayerManager` für `GameObject` (auch wenn der generische Parameter `<Layer>` ist, aber dazu [später](#processing) mehr).
Ganz cool ist, dass wir der `GameWorld` eine Kamera geben können (in unserem Fall `Camera` aus [`Camera.pde`](https://github.com/benthillerkus/SpaceLovers/blob/master/Camera.pde), aber es würde jedes `GameObject` gehen). Mit der Kamera kann man dann zoomen, rotieren und verschieben. So haben wir zum Beispiel sehr einfach implementieren können, dass das Schiff nicht immer in der Mitte des Bildschirms ist, weil die Kamera beim _Verfolgen_ nicht hinterherkommt. Das ist gut für's Geschwindigkeitsgefühl.

Viel davon war für uns recht einfach umszusetzen, weil Processing mit `pushMatrix()` und `popMatrix()` im Grunde schon einen fertigen Szenegraphen liefert. Das einzige Problem daran ist nur, dass man selber nicht an die Matrizen kommt. Im Falle der [Kanone](https://github.com/benthillerkus/SpaceLovers/blob/master/Gun.pde#L50), sowie des [Schildes](https://github.com/benthillerkus/SpaceLovers/blob/master/Shield.pde) (für die Kollisionen), hätten wir aber genau die gebraucht, um an die _globalen_ Koordinaten zu kommen, um beispielsweise zu wissen, in welche Richtung das Schiff schießen soll (das Schiff und die Kanone können sich unabhängig voneinander drehen). Ich hatte mich dann dazu entschlossen, das Problem mit einer Methode [`getAbsolutePosition()`](https://github.com/benthillerkus/SpaceLovers/blob/master/GameObject.pde#L17) nur so weit wie nötig zu lösen. Mit mehr Zeit wäre es besser gewesen einen expliziten Szenegraphen zu erstellen und anstatt einzelner Attribute für loc, rot, scale nur eine Matrix zu benutzen, da aber auch sowas in Processing nicht vorgesehen scheint und Java selbst keine eigene Matrix-Klasse hat, war das definitiv out-of-scope.

# Systeme

Um möglichst viel auseinanderzuhalten haben wir die Setup-Funktionen in [`SpaceLovers.pde`](https://github.com/benthillerkus/SpaceLovers/blob/master/SpaceLovers.pde) und einigen Helferklassen gehalten und den Spielablauf in eine eigene Klasse [`Game`](https://github.com/benthillerkus/SpaceLovers/blob/master/Game.pde#L10) gezogen. In `Game` selbst werden dann viele der Spielsysteme als Attribute gespeichert, sodass diese untereinander darauf zugreifen können (die Game-Instanz `game` ist global erreichbar, weil sie in der Main-Klasse erstellt wurde).

Die Spielsysteme sind häufig selber `Layer`, weil es sie so sehr einfach mit `frozen` und `update` gesteuert werden können.

Hierdrunter sind zwei Beispiele für etwas kompliziertere Systeme, und wie sie funktionieren:

## Asteroiden

Die Spielwelt an sich ist unendlich groß, dementsprechend können wir natürlich nicht jeden Asteroiden (Klasse `SpaceRock` in [`AsteroidField.pde`](https://github.com/benthillerkus/SpaceLovers/blob/master/AsteroidField.pde#L54)) in eine Variable speichern. Stattdessen haben wir nur einen Pool aus 48 Asteroiden, die wir wiederverwerten können, sobald sie den Bildschirm verlassen.
Das ganze ist wie ein Raster auf dem im Abstand von allen `tileSize = 128` Pixeln ein Asteroid schwebt. Damit das nicht wie ein Raster aussieht, werden die Positionen mit `noise()`-Funktionen verschoben. Zusätzlich wird sich gemerkt, welche Asteroiden bereits abgeschossen wurden. Diese werden dann ausgelassen (ein Layer der sowohl `hidden`, als auch `frozen` ist, wird weder gezeichnet, noch kann er irgendwelche Sachen updaten. Zusätzlich wird ein solcher `Layer` auch im Kollisionssystem ignoriert).

## Kollisionen

Ähnlich wie im Asteroidenfeld, benutzt das Kollisionssystem auch einen Pool an Objekten, die nicht neu erstellt werden müssen. In diesem Fall sind es aber Listen mit einer vordefinierten Kapazität.
Insgesamt gibt es [1250 * 2](https://github.com/benthillerkus/SpaceLovers/blob/master/Collision.pde#L33) solcher Listen; jede repräsentiert ein Tile. In jedem Tile ist eine Liste mit den Objekten, die sich in diesem Tile befinden. Ein Objekt befindet sich immer in dem Tile in dem es gerade ist, sowie den 8 umliegenden (weil ein Objekt zwar in einem Tile sein kann, aber gleichzeitig so groß ist, dass es über die Kante des Tiles hinausgeht).

Von außen wird ein Objekt der Liste A oder der Liste B zugefügt. Nur Objekte aus unterschiedlichen Listen können kollidieren (so gehen wir von `n * n` nötigen Prüfungen auf `k * m` herunter, wobei `k, m <= n`).

Jeden Frame wird dann jedes Objekt, dass nicht `frozen` ist, den Tiles zugeordnet. Danach wird dann jeweils über die gleichen Tiles A und B iteriert und jedes Paar aus den beiden dann auf Kollisionen getestet.

Wir haben uns bewusst entschlossen nur kreisförmige Objekte zu benutzen, sodass wir bloß Position und Radius zur Kollisionsberechnung jeweils vergleichen brauchen. Bei einer Kollision wird auf beiden die Funktion [`.collision()`](https://github.com/benthillerkus/SpaceLovers/blob/master/GameObject.pde#L71) aufgerufen, sodass diese Objekte dann jeweils selbst bestimmen können, wie sie auf eine Kollision reagieren.

# Pro~~bleme~~cessing

Das Layersystem ist sehr simpel, und dementsprechend war die Grundform (`Layer`, `LayerManager`) davon auch fix geschrieben. An sich hatte ich auch damit eigentlich keine Probleme; was schwer war, war immer wenn Processing irgendwas weirdes macht, oder irgendwelche weirden edge-cases reinbringt. Viel von dem Design ist eigentlich nur der Versuch möglichst viel von Processing zu abstrahieren.

Hier eine kleine Liste von Dingen, die _problematisch_ waren:

## Java 7

Processing selbst benutzt zwar Java 8, aber die neuesten Features, die man haben kann sind aus Java 7. Dementsprechend konnte ich die eigentlich sehr verschiedenen Features von `Layer` nicht in unterschiedliche Interfaces verpacken, denn Java 7 hat keine Default-Methoden in Interfaces.

Als Konsequenz davon konnte ich häufig nicht die Klassen extenden, die ich wollte, da ich die eine Vererbung, die ich machen kann, schon für was anderes aufgeben muss. Zum Beispiel muss die `GameWorld` deswegen auch normale `Layer` annehmen, weil ich gerne darin auch `LayerManager<GameObject>` speichern würde. Diese selbst sind aber natürlich keine `GameObject`e. Könnte ich die einzelnen Dinge, die ich wirklich an der Stelle brauche in Interfaces definieren, wäre das alles kein Problem.

Zum Glück scheint wohl bald Processing 4 rauszukommen, was momentan in der Beta noch Java 11 benutzt, aber diesen Herbst auf ein neues Java 17 geupgraded werden soll.

## `PVector`

Die `PVector`-Klasse ist sehr unergonomisch. Weil Java weder Tupel, noch Operator-Overloading kennt, wird aus Sachen wie `(0, 4) * 3 + (1, 1)` schnell so Sachen wie `PVector.add(new PVector(0, 4).mult(3), new PVector(1, 1))` (Beispiel). Auch sehr irritierend ist, dass die die Vektoren nicht `copy` sind, wie in anderen Sprachen (es sind ja legit nur drei floats), sondern ein ganz normales Java-Objekt im Heap, auf das dann mit Referenzen zugegriffen wird. Daher mutiert man gerne ausversehen einen der Vektoren, den man addieren möchte (`.add()` mutiert **und** gibt das Ergebnis der Addition zurück, das heißt, unerwartetes Verhalten kann auch nicht beim Kompilieren gefangen werden). Das ist mir echt häufig passiert und die Fehler sind teilweise auch nicht leicht erkennbar, weil der Code ja an sich korrekt aussieht und das Verhalten am Anfang auch häufig noch normal wirkt. (Bonus dafür, dass die Lösung, die Methode `.copy()` aufzurufen, inkonsistent mit Java ist, wo man dafür eigentlich `.clone()` benutzt.)

Generell ist sehr weird, dass die `PVector`-Klasse in kaum einem API von Processing (wie zum Beispiel beim Zeichnen von Boxen oder Kreisen) zur Bestimmung eines Punktes direkt genutzt werden kann.

## Input

Processing hat kein richtiges System für Input-Events, wie man es eventuell aus dem Browser oder aus Spieleengines kennt. Stattdessen gibt es ein paar globale Variablen, die bei einer Eingabe mutiert werden (problematisch, wenn man ein Spiel macht, in dem man mehrere Tasten gleichzeitig drücken kann) oder einige Funktionen, die man in der Main-Klasse implementieren kann, die bei einer Eingabe aufgerufen werden. Letzteres ist an sich ganz nett, aber für uns nicht benutzbar, weil Processing Tastatureingaben nicht _normalisiert_ (idk ob das wirklich ein stehender Begriff dafür ist). Processing empfängt - und gibt weiter - Tastatureingaben wie ein Textfeld. Das heißt, wenn man eine Taste gedrückt hält, wird die Taste erst einmal gedrückt, und dann nach einer kurzen Pause dauerhaft wiederholt.

Daher sammeln wir jeweils die Events, wenn eine Taste gedrückt oder losgelassen wurde, überschreiben die globalen Variablen für einen Tastendruck, und rufen dann jeden für jede Taste, die momentan gedrückt sein müsste, die `input()`-Methode genau einmal auf.
In der alten Varianten, die nach dem Tutorial entstanden ist, wurde das nicht gemacht, was zur Konsequenz hatte, dass die Schussgeschwindigkeit von der Tastenwiederholrate in Windows abhing und sowohl flüssige Bewegung, als auch Dauerfeuer nicht wirklich möglich war (weil ja immer eine kurze Pause zwischen der ersten Tasteneingabe und der Wiederholen ist).
Das ganze ist in [`InputHelper.pde`](https://github.com/benthillerkus/SpaceLovers/blob/master/InputHelper.pde).

## Processing-IDE

War bestimmt mal ganz cool, bevor es so erweiterbare multiplattform GUI-Editoren wie Atom oder VSCode gab; aber heutzutage ist das ganze echt nicht gut, und es wäre besser ein offizielles Plugin für VSCode anzubieten (wie es bei Arduino gemacht wird). Die Processing-IDE braucht lange zu starten, der Debugger ist unübersichtlich, die Texte werden klein und rau gerendert, wenn man viele Dateien im Projekt hat, ist die Leiste mit Tabs nicht mehr zu gebrauchen, ...

Die Alternative, einen anderen Editor oder so zu benutzen ist auch nur so mittelangenehm, weil man dann selber einiges konfigurieren muss, um Processing außerhalb der IDE zum Laufen zu kriegen.

Insgesamt wäre es gut, wenn Processing keine eigene _Sprache_ wäre, sondern einfach eine Library und man das ganz normale Java-Tooling wie Language Server, Intellisense und Syntaxhighlighting benutzen könnte.
Vielleicht ist das ganze bei der JavaScript-Version oder der Python-Version von Processing auch besser gelöst.

## Ruckeln

Wir hatten eine lange Zeit, dass das Schiff irgendwie ruckelt. Aber nur das Schiff, nicht die Teile, die am Schiff dranhingen, wie der Schild oder die Kanone.
Das lag daran, dass Processing, wenn die momentante Transformation keine Drehung beinhaltet, versucht das Bild direkt auf dem Pixelraster auszurichten (also kp ob es das wirklich versucht, auf jeden Fall springt es diskret von Pixel zu Pixel, anstatt, dass sauber die Subpixel interpoliert werden). Um das zu verhindern kann man eine unbemerkbar kleine Drehung auf das Bild anwenden, wodurch Processing diese _Optimierug_ unterlässt.

```Processing
pushMatrix();
rotate(0.0001);
image(...);
popMatrix();
```

Dieser Fix ist unter anderem in der `Ship.draw()` in [`Ship.pde`](https://github.com/benthillerkus/SpaceLovers/blob/master/Ship.pde#L157) zu finden.

## Sound

Es gibt eine offizielle Library für Audio namens `Processing-Sound`. Leider fängt diese unweigerlich nach einer gewissen Anzahl an abgespielten Geräuschen zu glitchen. Aus irgendwelchen Gründen gibt es auch Probleme mit Bildschirmübertragungen mit der, wenn nur das Processing-Fenster übertragen wird (ganzen Desktop übertragen ist ok). Die Framerate bricht bei uns auf 20fps ein, und nach kurzer Zeit crasht die Anwendung.
`Processing-Sound` verlangsamt auch den Start der Anwendung massivst und kommt manchmal mit sehr langen, sehr komischen Fehlermeldungen auf manchen Rechnern bei manchen Starts an.

Nach der Präsentation haben wir die beiden Sounds, die am häufigsten abgespielt werden, auf die `Minim`-Library, die von dem Rythm-Game-Team benutzt wurde (danke Niclas für den Tipp und die Links zur Doku) umgezogen.
Wenn wir das Projekt neu anfangen müssten, würden wir die Library wahrscheinlich direkt für alle Geräusche nehmen.
