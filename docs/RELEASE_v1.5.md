# SpatialLab 1.5 – Raumbrowser mit Tastatur und gemerkter Ansicht

- Der Raumbrowser lässt sich mit Pfeil hoch/runter sowie Pos1/Ende bedienen. Links/rechts klappt die aktuelle Kategorie ein/aus; Enter oder Leertaste zeigt die gewählte Umgebung. Ein sichtbarer Rahmen markiert den Tastaturfokus.
- Kategorieaufklappung und Scrollposition werden als lokale Oberflächenpräferenzen gespeichert. Die ausgewählte Umgebung bleibt beim Öffnen sichtbar.
- CMake aktiviert C ausdrücklich für die von JUCE verwendeten C-Quellen; damit funktioniert auch die Linux-Konfiguration mit aktuellen CMake-Versionen.
- Die eingefrorenen Raumalgorithmen, Parameter, Audio-Zustandsformate und Originalgrafiken bleiben unverändert. Die bestehenden Schutzprüfungen kontrollieren diese Grenzen weiter.

Die Plugin- und Parameterkennungen bleiben erhalten. Bestehende Zustände werden weiterhin geladen; die oben beschriebenen Korrekturen können das Ergebnis betroffener Einstellungen ändern. Für laufende Produktionen die vorherige Version aufheben.

Installation: DAW schließen, ZIP entpacken und den vollständigen Ordner `SpatialLab.vst3` nach `C:\Program Files\Common Files\VST3` kopieren.

Vollständige Windows-/GUI-/DSP-Abnahme: https://github.com/StromschlagProductions/SpatialLab-vst/actions/runs/48501288553
