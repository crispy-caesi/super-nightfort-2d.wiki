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
