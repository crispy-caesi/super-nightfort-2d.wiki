# Run.py
Das Spiel basiert auf Loops (Schleifen), diese werden in `Run.py` aufgerufen. 
```python
while True:

        if __currentloop == "mainmenu":
            __currentloop = __menuloop.mainMenuLoop()

        elif __currentloop == "levelmenu":
            __currentloop = __menuloop.levelMenuLoop()
        
        elif __currentloop == "charactermenu":
            __currentloop = __menuloop.characterMenuLoop()

        elif __currentloop == "gameloop":
            __currentloop = __menuloop.gameLoop()

        elif __currentloop == "charactermenu":
            __currentloop = __menuloop.characterMenuLoop()

        elif __currentloop == "quit":
            pygame.quit()
            sys.exit()
            
        __clock.tick(30)
```
Standartmäßig, startet das Programm erstmal in der Main-Menu-Loop, also dem Hauptmenü. Von da aus kann man dann entweder das Spiel schließen, oder spielen was zur [Menu.py](#menu.py) führt. 
```python
# loop preset
    __currentloop = "mainmenu"
```

Die `Run.py` dient also, wie ihr Name auch verrät nur dem Aufrufen von Spielabschnitten und dem Spiel selbst.

# Menu.py
In der `Menu.py` werden alle Menüs erstellt und sie leitet dann zum eigentlichen Spiel weiter.

Zunächst wird ein Fenster erstellt.
```python
self.__keyInput = KeyInput()
self.__screenSizeInfo = pygame.display.Info()
self.__screenResolution = pygame.math.Vector2(self.__screenSizeInfo.current_w, self.__screenSizeInfo.current_h)
self.__screen = pygame.display.set_mode((self.__screenResolution.x, self.__screenResolution.y))
```

Dann werden ein paar mehrmals verwendete Methoden definiert:

## Generelle Methoden

### Knöpfe

Eine Methode, um Knöpfe zu erstellen. 
Als Eingabeparameter nimmt sie: 
- **einen Dateipfad** für ein Bild, welches auf dem Knopf angezeigt wird (Bild statt Text für Bessere Designmöglichkeiten)
- **X und Y Koordinaten** ausgehend von der oberen Rechten Ecke (es wird positiv von da aus gezählt)

Sie zeichnet dann, den gewünschen Knopf auf den Bildschirm und gibt das `Rect`
```python
def drawButton(self, __buttonImagePath, __buttonOffsetX, __buttonOffsetY):
    """
    Function that uses a path and offset of the button to create the position and image on the screen.
    Returns the rect value of the button coordinates.
    """

    # uses the given path to load the image
    button = pygame.image.load(__buttonImagePath) 

    # creates an area _buttonrect with the coordinates we want the button to be in
    self.__buttonRect = button.get_rect()
    self.__leftBorder = self.__screenResolution.x // 2 - self.__buttonRect.width // 2 - __buttonOffsetY
    self.__topBorder = self.__screenResolution.y // 2 - self.__buttonRect.height // 2 - __buttonOffsetX
    self.__buttonRect = pygame.Rect(
        self.__leftBorder,
        self.__topBorder,
        self.__buttonRect.width,
        self.__buttonRect.height)

    # draws the image of the button onto the screen
    self.__screen.blit(button, (self.__leftBorder, self.__topBorder))

    # returns the coordinates of the rect to test for interactions
    return self.__buttonRect
```
### Menühintergründe

Eine Methode für das Hintergrundbild der verschiedenen Menüs.
Skaliert ein Bild eines angegebenes Dateipfades und gibt es an das [Display](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#display) weiter. 

```python
def drawBackground(self, __backgroundImagePath):
    """
    Method to blit a background image onto the screen with a given path.
    """

    # uses the given path to draw the background
    __background = pygame.image.load(__backgroundImagePath)
    __background = pygame.transform.scale(__background,(self.__screenResolution))
    self.__screen.blit(__background, (0, 0))
```


Eine Methode, um ein Bild auf ein anderes zu malen, für die Generation von er Bilder für die Knöpfe der Charakterauswahl benötigt.
Nimmt die Dateipfade der beiden Bilder entgegen, sowie einen Namen für das neue Bild.
```python
def mergeImage(self, __imageTopPath, __imageBottomPath, __newImageName):
    """
    Method to merge two images to create a single image
    """
    
    __imageTop = Image.open(__imageTopPath)
    __imageBottom = Image.open(__imageBottomPath)
    __imageBottom.paste(__imageTop, (0,0))#, mask = __imageTop)
    __imageBottom.save(__newImageName)
```

## Menüs

Die verschiedenen Menüs haben immer ein Hintergrundbild wie in [Menühintergründe](#Menühintergründe) beschrieben



