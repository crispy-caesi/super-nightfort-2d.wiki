# Properties
`Properties` sind ein alternativer Weg, getter und setter zu machen.
Statt
```python
getVariable()->type:
   return self.__variable
setVariable(variable :type):
   self.__variable = variable
```
schreibt man
```python
@property
def variable()->type:
   return self.__variable
@variable.setter
def variable(variable :type):
   self.__variable = variable
```

Der Unterschied ist, dass man auf `Properties` ohne Klammern zugreifen kann, also einfach `class.value` zum getten und `class.value = value` zum setten.

# Rect
Rect - Rectangle (Rechteck)

Sehr oft verwendetes Objekt, welches die Koordinaten und Dimension eines Rechtecks speichert

```python
Rect(left, top, width, height) -> Rect
Rect((left, top), (width, height)) -> Rect
```

[pygame docs](https://www.pygame.org/docs/ref/rect.html)

# Surface
Surface (Oberfläche)

Objekt, auf mit welchem Bilder dargestellt werden können.

**Wichtige Methoden**:

- **blit** zeichnet ein Bild oder eine `Surface` auf eine andere

[pygame docs](https://www.pygame.org/docs/ref/surface.html)

# Display
Ein Pygame Modul, um das Fenster und seine Eigenschaften zu kontrollieren. Hat den Bildschirm, ähnlich einer [Surface](#Surface), welcher angezeigt wird

**Wichtige Methoden**:

- **set_mode** initialisiert ein Fenster, nimmt Bildschirmauflösung als Argument entgegen
- **flip** aktualisiert den angezeigten Bildschirm des Fensters

[pygame docs](https://www.pygame.org/docs/ref/display.html)

# Character States
Character State (Charakterzustand)

Der `Character State` beschreibt in unserem Fall, in welchem Zustand der Charakter sich befindet. Also ob er läuft, springt, steht oder stirbt. Je nachdem in welchem Zustand der sich momentan befindet sollen, die entsprechenden Sprites geladen werden.

**Character States:**
|State|Image Name|
|---|---|
|Stehen|`character`_image.gif|
|Laufen|`character`_walk.gif|
|Springen|`character`_jump.gif|
|Sterben|`character`_death.gif|

# Sprite
## Sprite-Begriff
Ein `Sprite` ist einfach ein Bild für einen bestimmten Teil von einem Spiel, zum Beispiel ein Block, oder eine [Character State](#character-states).

# TileMap
Eine `TileMap` (Plattenkarte) ist ein Prinzip, um Spiellevel bei 2D Spielen effizienter zu speichern.
Hierbei wird das Level in eine Art Gitter oder verschiedene Raster aufgeteilt. So kann man speichereffizienter arbeiten, indem man nicht unbedingt gleich ein riesiges Bild laden muss, sondern viele kleine Teile hat, auch kann man so mit den einzelnen `Tiles` interagieren, statt nur ein großes Objekt zu haben.

In unserem Fall ist ein Tile ein Block, z.B. ein Grasblock, für jedes `Tile` Gras wird einmal dieses Bild eingefügt:

![Grasblock](https://github.com/crispy-caesi/super-nightfort-2d/blob/main/sprites/blocks/grassland/sprite_0.png)

# Mask

Masks (Masken) werden für Kollision verwendet, in unserem Fall wird das in [verticalCollisionCheck()](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Funktionsweise#verticalcollisioncheck) getan. Dabei benutzen wir die Funktion [collide_mask](https://www.pygame.org/docs/ref/sprite.html#pygame.sprite.collide_mask), diese gibt `None` zurück, wenn keine Kollision vorliegt, sonst einen Punkt, so können wir erkennen, ob der Spieler mit etwas kollidiert.

# Branches

Eine Branch (Zweig) ist eine alternative Version der Codebase, welche zur gleichen Zeit mit einer anderen Branch existieren kann.
Das kann man verschieden anwenden, man kann Versionen mit verschiedenen Features gleichzeitig haben. Man kann auch eine Branch haben, auf der nur stabile und getestete Features sind, während man auf einer anderen entwickelt.

# Branch Protection Rules

Man kann auf Github verschiedene `Branch Protection Rules` (Zweig Beschützungs Regeln) einrichten. So kann es zum Beispiel Sinn machen, niemanden direkt auf die `main` [Branch](#branch) pushen zu lassen, und nur Merges von anderen Branches, welche mindestens ein Review benötigen zuzulassen. So muss jeder eine neue Branch auf machen, wenn er ein neues Feature entwickeln will, und wenn er diese in `main` mergen will, muss zuerst mindestens eine andere Person sich den Code angucken, und den Merge zulassen. So kann man sicher gehen, dass nur geprüfter Code in der `main` [Branch](#branch) landet.

# Merge Conflicts
Wenn, seit dem man seinen Branch vom `main` erstellt hat, sich der Code im `main` geändert hat, kann es zu `Merge Conflicts` kommen.

![Jason erstellt Branch, nachdem Frederick eine erstellt hat, nachdem Jason nach Fredericks Merge mergen will, kommt es zu einem Merge Konflikt](images/MergeConflict.svg)

Wenn Jasons Branch einfach gemerged werden würde, würden Frederick's Änderungen einfach wieder überschrieben werden. Jetzt weiß git also nicht, welche Änderungen übernommen werden sollen, an diesem Punkt muss man manuell den einen Code in den anderen hineinarbeiten.
