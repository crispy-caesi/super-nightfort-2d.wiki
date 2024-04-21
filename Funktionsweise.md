# UML-Diagramm
![UML-Diagramm](images/snf2.png)
Aggregationen von externen Klassen wurden nicht dargestellt, da die externen Klassen zum Einen in C geschrieben sind, was die Klassenstruktur verändert, und sie außerdem durch ihre Vielzahl das Diagramm noch unübersichtlicher gemacht hätten. Wenn das Diagramm noch unübersichtlicher wäre, könnte man es kaum noch nutzen, was wir nicht wollten.

# run.py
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

In der `Game.py` findet man die `Game` Klasse, welche die verschiedensten Teile wie Map, Spieler, aber auch Musik verbindet, damit das Spiel spielbar ist.
### Game Init
In der `__init__` werden zunächst ein paar Standartwerte für z. B. den Musik-Player, und die von der [Game Loop](#game-loop) übergebenen Werte gesetzt.

Zusätzlich wird aber auch die [TileMap](#tilemap.py) geladen. 
```python
class Game():
    """
    Class that fuses all of the subparts together for the game to be playable.
    """

    def __init__(self, __screenResolution, __currentLevel, __background, __currentCharacterSkin, __death_path, __jump_path, __tiles_path:list):
        pygame.mixer.pre_init(44100,16,3,4096)
        pygame.init()
        self.__screenResolution = __screenResolution
        self.__tileMap = TileMap(__currentLevel,__tiles_path)
        self.__hurtMap = self.__tileMap.getHurtMap()
```
Danach wird noch der [Player](#player) geladen, und alle Sprites werden in eine `__allSprites` Gruppe hinzugefügt, welche später genutzt wird, um alle Sprites auf dem Bildschirm zu malen. 
```python
        images = self.loadGIF(__currentCharacterSkin)
        deathImages = self.loadGIF(__death_path)
        jumpImgages = self.loadGIF(__jump_path)
        self.__player = Player(images=images, deathImages= deathImages, jumpImages= jumpImgages)
        self.__allSprites = pygame.sprite.Group()
        self.__allSprites.add(self.__tileMap)

        self.__allSprites.add(self.__player)
        self.__allSprites.add(self.__player.verticalCollisionBox)
        self.__allSprites.add(self.__player.horizontalCollisionBox)
```
Zuletzt wird noch das Hintergrundbild geladen und [KeyInput](#keyinput) geladen, um Tastatureingaben zu verarbeiten.
```python
        self.__background = pygame.image.load(__background).convert()
        self.__background = pygame.transform.scale(self.__background,(self.__screenResolution))
        self.__keyInput = KeyInput()
        self.__clock = pygame.time.Clock()
```

# TileMap.py

Mehr Informationen zu `TileMaps` können unter [TileMap](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#tilemap) gefunden werden

`TileMap.py` stellt 3 Klassen zur Verfügung:
- [Tile](#tile)
- [TileMap](#tilemap)
- [Combined](#combined)

## Tile

Diese Klasse wird von [TileMap](#tilemap) aufgerufen, um die einzelnen Tiles zu erstellen.
Sie nimmt einen Bildpfad, sowie x- und y-Koordinaten entgegen und generiert darauf basierend das Bild mit dem [Rect](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#tilemap).

```python
class Tile(pygame.sprite.Sprite):
    """
    Class to create a single tile with input image and coordinates.
    """

    def __init__(self, __image:str, __x, __y):
        pygame.sprite.Sprite.__init__(self)
        self.image = pygame.image.load(__image).convert()
        self.rect = self.image.get_rect()
        self.rect.x, self.rect.y = __x, __y
```

## TileMap

Ließt die `level.csv` Dateien ein und wandelt sie in eine [Tile Map](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#tilemap) um.

Zunächst nimmt die Klasse einen Dateipfad für die Leveldatei entgegen, sowie eine Liste mit Pfaden für Blocktexturen. Daraufhin ließt sie die Leveldatei mit Hilfe der [readCSV()](#readcsv) Funktion ein.
```python
class TileMap(pygame.sprite.Sprite):
    """
    Class to create the tilemap with which other objects can interact.
    """
    
    def __init__(self, __csvPath:str, tile_paths:list):
        super().__init__()
        self.__tiles = []    
        self.__hurtMap = [] 
        lst = self.readCSV( filePath = __csvPath)
```
Aus dieser Leveldatei, fügt sie jetzt mit Hilfe von [Tile()](#tile) für jede Zahl einen bestimmten Block ein. Dafür geht sie zeilen- und spaltenweise durch.
```python
        for column in range(len(lst)):
            for row in range(len(lst[0])):
                if lst[column][row] == "2": # dirt
                   tile = Tile(tile_paths[0], row * 16, column * 16 )
                   self.__tiles.append(tile)
                if lst[column][row] == "3": # dirt
                   tile = Tile(tile_paths[1], row * 16, column * 16 )
                   self.__tiles.append(tile)
                if lst[column][row] == "4": # spikes
                   tile = Tile(tile_paths[2], row * 16, column * 16 )
                   self.__hurtMap.append(tile.rect)
                   self.__tiles.append(tile)
                if lst[column][row] == "5": # dirt
                   tile = Tile(tile_paths[3], row * 16, column * 16 )
                   self.__tiles.append(tile)
                if lst[column][row] == "6": # dirt
                   tile = Tile(tile_paths[4], row * 16, column * 16 )
                   self.__tiles.append(tile)
                if lst[column][row] == "7": # dirt
                   tile = Tile(tile_paths[5], row * 16, column * 16 )
                   self.__tiles.append(tile)
                if lst[column][row] == "8": # dirt
                   tile = Tile(tile_paths[6], row * 16, column * 16 )
                   self.__tiles.append(tile)
                if lst[column][row] == "9": # dirt
                   tile = Tile(tile_paths[7], row * 16, column * 16 )
                   self.__tiles.append(tile)
```
Diese Liste aus Tiles werden nun mithilfe von [Combined()](#combined) zu einem Bild zusammengefasst.
```python
        __combined = Combined(self.__tiles)
        self.image = __combined.image
        self.rect = self.image.get_rect()
```
### readcsv

Die `readCSV()` Funktion hilft beim einlesen der CSV-Dateien.
Dafür greift sie auf die Core-Library (Standartmäßig installierte Bibliothek) [csv](https://docs.python.org/3/library/csv.html) zurück, und implementiert etwas Error-Handling.
```python
    def readCSV(self, filePath:str)->list:
        __data = [[]]
        try:
            __file = open(filePath, "r")  
            __data = list(csv.reader(__file, delimiter=","))
            __file.close()
        except:
            print("Can't read csv file")
        
        return __data
```

## Combined

Erstellt aus einer Liste von einzelnen Tiles ein großes Bild.
Verbindet zunächst alle [Rects](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#rect) mithilfe von [union_ip](https://www.pygame.org/docs/ref/rect.html#pygame.Rect.union_ip). Danach erstellt es ein durchsichtiges Bild, der gleichen Größe, wie alle verbundenen [Rects](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#rect). Auf dieses Bild werden nun alle Tiles raufgemalt. Das durchsichtige Bild ist nötig, da durch Luft, nicht jedes Tile ein farbiges Bild bekommt.

```python
class Combined(pygame.sprite.Sprite):
    """
    Class to combine different sprites.
    """

    def __init__(self, __spriteList:list):
        super().__init__()
        # Combine the rects of the separate sprites.
        self.rect = __spriteList[0].rect.copy()
        for __sprite in __spriteList[1:]:
            self.rect.union_ip(__sprite.rect)

        # Create a new transparent image with the combined size.
        self.image = pygame.Surface(self.rect.size, pygame.SRCALPHA)

        # Now blit all sprites onto the new surface.
        for __sprite in __spriteList:
            self.image.blit(__sprite.image, (__sprite.rect.x-self.rect.left,
                                           __sprite.rect.y-self.rect.top))
```

# Inputs.py

`Inputs.py` besteht nur aus der Klasse [KeyInputs()](#keyinput)

## KeyInput

Klasse, welche Tastatureingaben und Maus-Clicks behandelt.
Dafür setzt es zunächst die `pygame.event`s welche es empfängt auf `KEYUP` und `KEYDOWN`, also loslassen, und drücken von Tasten. Anschließend werden die verschiedenen Variablen für die Tastendrucke. 

```python
# ===================== input ===================== #

class KeyInput():
    """
    Class to check all of the inputs a player can make in the game.
    """

    def __init__(self):
        pygame.event.set_allowed([pygame.KEYUP, pygame.KEYDOWN])
        self.__keyleft = False
        self.__keyright = False
        self.__keyspace = False
        self.__keyescape = False
        self.__keymouseleft = False
        self.__keyspacePressed = False #__keyspacePressed is for the sound
```

# getInput
Darauf folgt die `getInput()` Prozedur, welche die Variablen setzt.

Zuerst überprüft sie der Reihe nach, nach gedrückten Tasten
```python
# ======= check for inputs ======= #

    def getInput(self):
        """
        Method to handle input events.
        """
        
        for event in pygame.event.get():
            
            # activates on button press
            if event.type == pygame.KEYDOWN:
                
                # list of occurable button presses
                if event.key == pygame.K_LEFT or event.key == pygame.K_a:
                    self.__keyleft = True

                elif event.key == pygame.K_RIGHT or event.key == pygame.K_d:
                    self.__keyright = True

                elif event.key == pygame.K_SPACE or event.key == pygame.K_w:
                    self.__keyspace = True
                    self.__keyspacePressed = True      

                elif event.key == pygame.K_ESCAPE:
                    self.__keyescape = True

```
Dann überprüft sie die verschiedenen Tasten, ob sie losgelassen wurden
```python
            # activates on button releases
            if event.type == pygame.KEYUP:

                # list of occurable button releases
                if event.key == pygame.K_LEFT or event.key == pygame.K_a:
                    self.__keyleft = False

                elif event.key == pygame.K_RIGHT or event.key == pygame.K_d:
                    self.__keyright = False

                elif event.key == pygame.K_SPACE or event.key == pygame.K_w:
                    self.__keyspace = False
                
                elif event.key == pygame.K_ESCAPE:
                    self.__keyescape = False
```
Nach den Tastatureingaben kommen die Maus-Clicks, diese sind wieder in `MOUSEBUTTONDOWN` und `MOUSEBUTTONUP` getrennt. Die weiteren Zeilen können auskommentiert werden, wenn man weitere Clicks einbauen will.
```python
            # special event handler for mouse input // activates on press
            if event.type == pygame.MOUSEBUTTONDOWN:

                # list of activatable mouse button presses
                if event.button == 1:
                    self.__keymouseleft = True
                """
                elif event.button == 2:
                    middle mouse button
                    
                elif event.button == 3:
                    right mouse button
                    
                elif event.button == 4:
                    mouse wheel up
                    
                elif event.button == 5:
                    mouse wheel down
                """
            # special event handler for mouse input // activates on release
            if event.type == pygame.MOUSEBUTTONUP:

                # list of activatable mouse button releases
                if event.button == 1:
                    self.__keymouseleft = False
                """
                elif event.button == 2:
                    middle mouse button
                elif event.button == 3:
                    right mouse button
                elif event.button == 4:
                    mouse wheel up
                elif event.button == 5:
                    mouse wheel down
                """
```


# Player.py

`Player.py` besteht aus zwei Klassen:
- [Player()](#player), die Hauptklasse, welche alle Dinge die mit dem Spieler zu tun haben behandelt
- [OffsetRect](#offsetrect), eine Hilfsklasse, welche Kollisions[masks](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#mask) für [Player()](#player) generiert.

## Player

Die `Player()` Klasse verarbeitet die Bewegungen, Kolisionen, Animationen, sowie jegliche weiteren Attribute, welche der Spieler haben soll.

Dazu werden zunächst eine Reihe von Variablen für Bewegung und Animation gesetzt. Das [Rect](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#rect) des Spielers wird auch initialisiert. Für die Kollisionen werden 2 [OffsetRects](#offsetrect) erstellt, welche jeweils die horizontalen, beziehungsweise vertikalen Kollisionen behandeln. Zu guter letzt wird noch der Sprung Sound via [JumpSound](#jumpsound) initialisiert.
```python
class Player(pygame.sprite.Sprite):
    """
    Class to handle the player and their attributes.
    """

    def __init__(self, images:list, deathImages:list, jumpImages:list):
        pygame.sprite.Sprite.__init__(self)
        self.__images = images
        self.image = self.__images[0]
        self.rect = self.image.get_rect()
        # --- movement --- #
        self.__horizontalCollisionBox, self.__verticalCollisionBox = OffsetRect((255,255,0),self), OffsetRect((255,0,0),self)
        self.__isOnGround = False
        self.__acceleration = 0                 # acceleration of the player (force with which the player moves)
        self.__friction = -.05                  # deceleration to halt the player
        self.__gravity = 1                      # mass of the player
        self.__speed = pygame.math.Vector2(0,0) # speed of the player
        # --- health --- #
        self.__hurtMap = None
        self.__health = 3

        # --- animation --- #
        self.__image_index_run = 0
        self.__run_animation_index = 0

        self.__jumpImages = jumpImages
        self.__image_index_jump = 0
        self.__jump_animation_index = 0
        self.__jump_move_last_key = "right"


        self.__deathImages = deathImages
        self.__image_index_death = 0
        self.__death_animation_index = 0

        self.__isDead = False

        #music bzw. sounds
        self.__soundController = GameSounds("sprites/placeholder/soundsAndMusic/Jump.wav")
        self.__win = False
```

### horizontalMovement
Setzt bei Tastatureingabe für laufen nach links/rechts (Pfeiltaste links, A/Pfeiltaste rechts, D), welche von [KeyInputs](#keyinput) gegeben wird, die Geschwindigkeit entsprechend. Außerdem setzt es 2 Variablen für die Animation. `run_animation_index` ist ein Index, welcher den Fortschritt der Laufanimation bestimmt, welcher später von [runAnimation()](#runanimation) gebraucht wird. `jump_move_last_key` wird gesetzt, damit [jumpAnimation()](#jumpanimation) weiß, in welche Richtung die Sprite beim Sprung gucken soll. 
```python
# ============== horizontal player movement ============== #

    def horizontalMovement(self, __keyInput, __tileMap):
        """
        Method to handle horizontal movement of the player.
        """ 

        self.__acceleration = 0

        if __keyInput.keyleft:
            self.__acceleration -= .3
            if self.__run_animation_index == 5:
                self.run_animation("left")
                self.__run_animation_index = 0

            self.__jump_move_last_key = "left"
            self.__run_animation_index += 1

        if __keyInput.keyright:
            self.__acceleration += .3
            if self.__run_animation_index == 5:
                self.run_animation("right")
                self.__run_animation_index = 0

            self.__run_animation_index += 1
            self.__jump_move_last_key = "right"
```


## OffsetRect

Hilfsklasse für [Player()](#player), welche die Kollisions[masks](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#mask) generiert.

Sie generiert grundsätzlich einfach ein [Rect](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#rect), mit einer [Mask](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#rect) für die Kollisionen. Das [Rect](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#rect) muss hier verkleinert werden, da sonst komisch aussehende Kollisionen entstehen würden wie in diesem Bild dargestellt:

![Spieler mit Hitbox, welche Kollidiert, wo kein Körper ist](images/collisionhitbox.png)

Das Argument der Farbe dient zu Debug Zwecken, welche es einem erlauben die Hitboxen farblich darzustellen wie hier zu sehen:

![Eingefärbte Hitboxen im Spiel am Beispiel von Wu](images/wuHitboxColors.png)

Dieses Feature kann eingeschaltet werden, indem man die letzte Zeile auskommentiert

```python
class OffsetRect(pygame.sprite.Sprite):
    """
    Class that generates collision checkboxes for player movement, input: player.
    """

    def __init__(self,color, __player):
        pygame.sprite.Sprite.__init__(self)
        self.image = pygame.Surface((__player.rect.w-20, __player.rect.h), pygame.SRCALPHA)# To reduce the hitbox by 20 to ensure proper collision detection for the player despite the animations (and avoid situations like getting caught on the arms).
        self.rect = self.image.get_rect()
        self.mask = pygame.mask.Mask((__player.rect.w-20, __player.rect.h), True)
        self.rect.centerx, self.rect.centery = __player.rect.centerx, __player.rect.centery
        self.__offset = pygame.Vector2(0, 0)
        #self.image.fill(color=color) #Ability to color the offset rects for debugging purposes
```

# Audio.py
`Audio.py` enthält 3 Klassen
- [GameMusicController()](#gamemusiccontroller), welche die Musik des Spiels kontrolliert.
- [MenuMusicController()](#menumusiccontroller), welche die Musik in den Menüs kontrolliert.
- [GameSounds](#GameSounds), welche die Soundeffekte im Spiel ausgeben kann.
## GameMusicController
Die `GameMusicController()` Klasse kontrolliert die Musik im Spiel. 
Sie legt in ihrem Konstruktor den Pfad der Musik im Spiel fest, welche sie dann bei Spielstart in [Game()](#game) mit einem undendlichen Loop starten kann, und am Ende wieder stoppen kann.

```python
class GameMusicController():
    """
    Class handling the music in the game, allows to start and stop the music, constructor takes background music file path as an argument. 
    """

    def __init__(self, musicFilePath :str):
        self.__backgroundMusic = pygame.mixer.Sound(musicFilePath)

    def play(self):
        """
        Play set background music indefinitely
        """
        self.__backgroundMusic.play(loops=-1)    # loops=-1 -> loops indefinitely

    def stop(self):
        """
        Stops playing background music
        """
        self.__backgroundMusic.stop()
```

## MenuMusicController
Die `MenuMusicController()` Klasse kontrolliert die Musik in den Menüs. Sie legt in ihrem Konstruktor den Pfad der Musik im Menü fest, welche sie dann bei Programmstart in einem unendlichen Loop starten, und sobald das Menü verlassen wird wieder stoppen kann.
```python
class MenuMusicController():
    """
    Class handling the music in the menus, allows to start and stop the music, constructor takes background music file path as an argument. 
    """
    def __init__(self, musicFilePath :str):
        self.__backgroundMusic = pygame.mixer.Sound(musicFilePath)

    def play(self):
        """
        Play set background music indefinitely
        """
        self.__backgroundMusic.play(loops=-1)    # loops=-1 -> loops indefinitely
    def stop(self):
        """
        Stops playing background music
        """
        self.__backgroundMusic.stop()
```

## GameSounds
Ließt im Konstruktor die Dateipfade der Sounds, welche es dann z. B. mit [playJumpSound](#playjumpsound) abspielen kann. Momentan gibt es nur den JumpSound, jedoch ist die Klasse für jegliche Sounds vorgesehen wie z. B. auch spätere Hit Sounds.

```python
class GameSounds():
    """
    Class handling all sound effects played ingame, constructor takes sound effect file path as an argument.
    """
    def __init__(self, jumpSoundFilePath :str):
        self.__jumpSound = pygame.mixer.Sound(jumpSoundFilePath)

    def playJumpSound(self):
        """
        Plays jump sound once
        """
        self.__jumpSound.play()
```
