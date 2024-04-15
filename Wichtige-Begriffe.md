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
