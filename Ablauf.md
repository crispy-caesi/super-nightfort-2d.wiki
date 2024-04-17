# Ideenfindung

Nachdem wir uns in der Stunde unsere generelle Idee eines Mario-like Platformers ausgesucht hatten, haben wir uns ein paar Tage später in einem Online-Meeting getroffen, und zunächst alle Ideen die wir für das Spiel hatten zusammengetragen ([gameideen.txt](https://github.com/crispy-caesi/super-nightfort-2d/commit/d38121a216b5abbd709623461c339e0bd187e0a4))


# Rollenverteilung

Nachdem die Spielidee fest stand, haben wir die Rollenverteilung in Angriff genommen. Wir haben uns für Jason und Frederick als Hauptentwickler entschieden, Jason hatte schon viel Programmiererfahrung, und Frederick hatte auch schon ein bisschen persönlich mit Python experimentiert, und wollte gerne noch etwas Erfahrung sammeln. Mehr als 2 Leute an die gleichen Dateien zu setzen hat unserer Meinung nach keinen Sinn gemacht, also habe ich (Jasper) die SCRUM-Master Rolle besetzt, welche ja auch von jemandem der schon etwas mehr Kontakt mit Programmierprojekten hat profitiert, um Dinge etwas besser abzuschätzen und leiten zu können. Collin und Duc haben die etwas weniger programmiernahen aber dennoch sehr wichtigen Grafikdesigner Positionen besetzt, und uns so mit auch viel Arbeit mit Qualitativ sehr guten Pixelgrafiken versorgt.


# Beginn

Als wir unsere Idee eines 2d Platformers gefunden hatten, wussten wir, dass wir uns viel vorgenommen hatten, und fingen so auch schon ziemlich früh - Mitte Dezember an.

Wir entschieden uns für die Bibliothek `pygame`, da wir wussten, dass wir keine Chance hatten, unser komplettes Spiel von Grund auf mit allem Backend zu programmieren. `pygame` ist die größte Bibliothek für Spielentwicklung, also war das unsere letztendliche Wahl.

Collin hat gleich zu beginn angefangen, die ersten Sprites zu erstellen. Währenddessen hat sich Jason auch schon mit dem ersten Game-Code beschäftigt und zunächst ein Sample Projekt eines sehr primitivem Platformers in unser Projekt eingefügt, an welchem wir unsere ersten Erfahrungen mit `pygame` gesammelt haben.

Für die restliche Entwicklungszeit haben wir dann auch die placeholder-Sprites benutzt, welche Jason hier eingefügt hat.


# Programmierung

Die nächsten Wochen haben sich Frederick und Jason langsam den Code angeignet. Am 27. Dezember haben sich Jason und Frederick getroffen und den ganzen Code nocheinmal von Grund auf neu geschrieben, das lag einerseits an einem Problem mit der Kamera bei dem kopierten Code davor, aber wir wollten natürlich auch eigentlich komplett unseren eigenen Code für dieses Projekt benutzen, also der vorherige Code war von Anfangan eher zum lernen gedacht. An diesem Tag haben sie ein Programm erreicht, welches einen Spieler in einer Map hatte, welchen man auch bewegen konnte, jedoch waren die Kollisionen noch nicht ganz fertig. In den nächsten Tagen arbeitete Jason an der Kollision, wärend Frederick den Code etwas lesbarer machte, und Kommentare dazu schrieb. Jason fügte noch die Funktion des Sprunges hinzu, und Frederick baute properties ein, die ich ihm gezeigt hatte.

Mitte Januar ging es dann langsam daran ein Menü für das Spiel zu erstellen, woran sich Frederick setzte und in einem Tag hinzufügte. Den nächsten Tag änderte er noch etwas an der Behandlung der Auflösung, da ich an meinem Notebook mit einer höheren Auflösung ein etwas schiefes Menü hatte. Jason schraubte wärenddessen noch ein wenig an der Kollison. Außer ein paar Änderungen an der Ordnerstruktur, und ein paar Umschreibungen und Kommentierung veränderte sich bis Mitte März erstmal nicht mehr viel.

In der Stunde des 18. Märzes begannen dann noch einmal Arbeiten, Frederick fügte einen Charakter-Auswahlmenü hinzu, für welches er zwei Bilder miteinander verbinden musste (Knopfhintergrund, Charakterbild). Jason arbeitete nun daran, die von Collin fertiggestellten Sprites für die Animation der verschiedenen [Character-States](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#character-states) in das Spiel einzubauen. Außerdem fügte er Musik und Sounds beim Springen hinzu. Nach ein paar [Merge-Conflicts](https://github.com/crispy-caesi/super-nightfort-2d/wiki/Wichtige-Begriffe#merge-conflicts) war das Spiel nun sogut wie spielbar. Frederick wurde die letzten Wochen leider sehr krank, wodurch er kaum am Code arbeiten konnte. Die letzten beiden Features, Ducs Blöcke, als verschiedene Biome in das Spiel einzufügen, und ein Ende von Leveln zu implementieren konnte Jason trotzdessen implementieren.
