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

Sie zeichnet dann, den gewünschen Knopf auf den Bildschirm und gibt das [Rect](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#rect)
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

### Bildkombination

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
Jedes Menü besteht aus einer `drawMenu` Prozedur und einer `MenuLoop` Funktion. In der `drawMenu` Prozedur werden jeweils der [Hintergrund](#Menühintergründe) und die [Knöpfe](#Knöpfe) auf den Bildschirm gemalt und angezeigt. Die `MenuLoop` behandelt alle Mausklicks und Tastaturinputs via [Inputs.py](#Inputs.py).

Die 3 Menüs die es gibt sind:

- [Main Menu](#main-menu)
- [Level Menu](#level-menu)
- [Character Menu](#character-menu)

### Main Menu
Das Hauptmenü hat zwei Knöpfe:
- einen Knopf, um das Spiel zu Schließen
- einen Knopf, um das Spiel zu spielen -> als nächstes das Level auszuwählen

Außerdem kann man man `Esc` auf der Tastatur drücken, um das Spiel zu verlassen. Da man in allen anderen Menüs und dem Spiel selbst mit Esc zurück kommt, ermöglicht dies mit dem Spammen von `Esc` das Spiel gänzlich zu verlassen.

```python
def drawMainMenu(self):
    """
    Method to fully initate the creation of the main menu.
    """

    pygame.display.set_caption("super main menu")

    # loads in the objects and draws the main menu
    self.drawBackground("sprites/placeholder/mainmenu.png")
    self.__buttonPlayRect = self.drawButton("sprites/placeholder/buttonplay.png", 150, 0)
    self.__buttonQuitRect = self.drawButton("sprites/placeholder/buttonquit.png", -150, 0)
    pygame.display.flip()

def mainMenuLoop(self):
    """
    Loop used for the main menu. Returns "levelmenu" or "quit" on specific input, otherwise returns "mainmenu".
    """

    # frame and input update
    self.drawMainMenu()
    self.__keyInput.getInput()
    self.__mousePosition = pygame.mouse.get_pos()

    # input check
    if self.__keyInput.keymouseleft:

        if self.__buttonPlayRect.collidepoint(self.__mousePosition):
            self.__keyInput.keymouseleft = False
            return "levelmenu"
    
        if self.__buttonQuitRect.collidepoint(self.__mousePosition):
            return "quit"
        
    if self.__keyInput.keyescape: # thats the RAGEQUIT button :D
        return "quit"

    # no input --> reinitialises own loop
    self.__clock.tick(30)
    return "mainmenu"
```

### Level Menu

Das Levelmenu kann soviele Knöpfe haben, wie man Level hinzufügt. Die jeweiligen Knöpfe werden die Variablen für die Dateipfade der Leveldatei sowie dessen Hintergrundbild auf das entsprechende Level setzen. Anschließend wird man in das [Character Menu](#character-menu) geleitet.

Außerdem kann man man `Esc` auf der Tastatur drücken, zurück zum [Main Menu](#main-menu) zu kommen. Da man in allen anderen Menüs und dem Spiel selbst mit Esc zurück kommt, ermöglicht dies mit dem Spammen von `Esc` das Spiel gänzlich zu verlassen.


```python
def drawLevelMenu(self):
    """
    Method to fully initate the creation of the level menu.
    """

    pygame.display.set_caption("super level menu")

    # loads in the objects and draws the level menu
    self.drawBackground("sprites/placeholder/levelmenu.png")
    self.__level_1_Rect = self.drawButton("sprites/placeholder/level1.png", 250, 500)
    pygame.display.flip()

def levelMenuLoop(self):
    """
    Loop used for the level menu. Returns "levelmenu" or "mainmenu" on specific input, otherwise returns "levelmenu".
    """

    # frame and input update
    self.drawLevelMenu()
    self.__keyInput.getInput()
    self.__mousePosition = pygame.mouse.get_pos()

    # input check
    if self.__keyInput.keyescape:
        self.__keyInput.keyescape = False
        return "mainmenu"

    if self.__keyInput.keymouseleft and self.__level_1_Rect.collidepoint(self.__mousePosition):
        self.__currentLevel = "sprites/placeholder/level2.csv"
        self.__currentLevelBackground = "sprites/placeholder/level1background.png"
        self.__keyInput.keymouseleft = False
        return "charactermenu"
    
    # no input --> reinitialises own loop
    self.__clock.tick(30)
    return "levelmenu"
```


### Character Menu

Das Charaktermenu kann soviele Knöpfe haben, wie man Charaktere hinzufügt. In diesem Fall wird auch noch die [Bildkombinationsfunkton](#Bildkombination) angewendet, um das Charakter Bild auf ein [Knopfhintergrundbild](https://github.com/crispy-caesi/super-nightfort-2d/blob/main/sprites/icons/character_background.gif) zu Malen. Die jeweiligen Knöpfe werden die Variablen für die Dateipfade der verschiedenen Sprites für die [Character States](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#character-states) des entsprechenden Charakters setzen. Anschließend wird man in das [Spiel](#game-loop) geleitet.


Außerdem kann man man `Esc` auf der Tastatur drücken, zurück zum [Level Menu](#level-menu) zu kommen. Da man in allen anderen Menüs und dem Spiel selbst mit Esc zurück kommt, ermöglicht dies mit dem Spammen von `Esc` das Spiel gänzlich zu verlassen.

```python
def drawCharacterMenu(self):
    """
    Method to fully initate the creation of the character menu.
    """

    pygame.display.set_caption("super character menu")

    # loads in the objects and draws the level menu
    self.drawBackground("sprites/placeholder/mainmenu.png") # replace with new sprite

    # button for the Fich
    self.mergeImage("sprites/characters/fich/fich.gif","sprites/icons/character_background.gif","sprites/characters/fich/buttonImage.gif")
    self.__buttonFichRect = self.drawButton("sprites/characters/fich/buttonImage.gif", 250, 500)

    # button for the Meister Wu
    self.mergeImage("sprites/characters/wu/wu.gif","sprites/icons/character_background.gif","sprites/characters/wu/buttonImage.gif")
    self.__buttonWuRect = self.drawButton("sprites/characters/wu/buttonImage.gif", 250, 250)

    # button for the Amogus
    self.mergeImage("sprites/characters/amogus/amogus_image.gif","sprites/icons/character_background.gif","sprites/characters/amogus/buttonImage.gif")
    self.__buttonAmogusRect = self.drawButton("sprites/characters/amogus/buttonImage.gif", 250, 0)

    # button for the Pacman
    self.mergeImage("sprites/characters/pacman/pacman_image.gif","sprites/icons/character_background.gif","sprites/characters/pacman/buttonImage.gif")
    self.__buttonPacmanRect = self.drawButton("sprites/characters/pacman/buttonImage.gif", 250, -250)

    # button for the Po
    self.mergeImage("sprites/characters/po/po.gif","sprites/icons/character_background.gif","sprites/characters/po/buttonImage.gif")
    self.__buttonPoRect = self.drawButton("sprites/characters/po/buttonImage.gif", 250, -500)
    pygame.display.flip()

def characterMenuLoop(self):
    """
    Loop used for the character menu. Returns "gameloop" or "levelmenu" on specific input, otherwise returns "charactermenu".
    """

    # frame and input update
    self.drawCharacterMenu()
    self.__keyInput.getInput()
    self.__mousePosition = pygame.mouse.get_pos()

    # input check
    if self.__keyInput.keyescape:
        self.__keyInput.keyescape = False
        return "levelmenu"
    
    if self.__keyInput.keymouseleft and self.__buttonWuRect.collidepoint(self.__mousePosition):
        self.__currentCharacterSkin = "sprites/characters/wu/wu_image.gif"
        self.__death_path =  "sprites/characters/wu/wu_death.gif"
        self.__jump_path = "sprites/characters/wu/wu_jump.gif"
        self.__keyInput.keymouseleft = False
        return "gameloop"
    
    if self.__keyInput.keymouseleft and self.__buttonFichRect.collidepoint(self.__mousePosition):
        self.__currentCharacterSkin = "sprites/characters/fich/fich_image.gif"
        self.__death_path =  "sprites/characters/fich/fich_death.gif"
        self.__jump_path = "sprites/characters/fich/fich_jump.gif"
        self.__keyInput.keymouseleft = False
        return "gameloop"
    
    if self.__keyInput.keymouseleft and self.__buttonAmogusRect.collidepoint(self.__mousePosition):
        self.__currentCharacterSkin = "sprites/characters/amogus/amogus_image.gif"
        self.__death_path =  "sprites/characters/amogus/amogus_death.gif"
        self.__jump_path = "sprites/characters/amogus/amogus_jump.gif"
        self.__keyInput.keymouseleft = False
        return "gameloop"
    
    if self.__keyInput.keymouseleft and self.__buttonPacmanRect.collidepoint(self.__mousePosition):
        self.__currentCharacterSkin = "sprites/characters/pacman/pacman_image.gif"
        self.__death_path =  "sprites/characters/pacman/pacman_death.gif"
        self.__jump_path = "sprites/characters/pacman/pacman_jump.gif"
        self.__keyInput.keymouseleft = False
        return "gameloop"
    
    if self.__keyInput.keymouseleft and self.__buttonPoRect.collidepoint(self.__mousePosition):
        self.__currentCharacterSkin = "sprites/characters/po/po_image.gif"
        self.__death_path =  "sprites/characters/po/po_death.gif"
        self.__jump_path = "sprites/characters/po/po_jump.gif"
        self.__keyInput.keymouseleft = False
        return "gameloop"
    
    # no input --> reinitialises own loop
    self.__clock.tick(30)
    return "charactermenu"
```

### Game Loop

Loop für das eigentliche Spiel, ruft [Game.py](#game.py) auf und übergibt vorher gesetze Werte wie Level und Charakter Dateipfade.

```python
def gameLoop(self):
    """
    Loop used for the game. Returns "pausemenu" on specific input, otherwise runs indefinetly.
    """

    # loop
    self.__mainLoop = Game(
        self.__screenResolution,
        self.__currentLevel,
        self.__currentLevelBackground,
        self.__currentCharacterSkin,
        self.__death_path,
        self.__jump_path)
    
    self.__mainLoop.running(self.__screen)
    return "mainmenu" #TODO replace mainmenu with pausemenu in this instance
```


# Game.py


# Inputs.py




