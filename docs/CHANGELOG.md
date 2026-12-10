## 1.5

Siehe [Versionshinweise](releases/1.5.md): Tastaturbedienung und gespeicherte Browseransicht; Raum-DSP unverändert.

# Changes

## 1.4 — Pegelkorrektur und Outdoor-Hörbarkeit

- Normale Innenräume und sechs Outdoor-Presets +6 dB; offene Landschaft insgesamt +18 dB, ohne neue Reflexionen oder Nachhall.
- Fahrzeuge, Spezialräume und Cockpits samplegenau unverändert.
- Feste Gain-Werte nach der akustischen Engine, bisherige weiche Presetwechsel erhalten.
- Vollständige v1.3/v1.4-Messungen bei 44,1/48 kHz, A/B-WAVs und zusätzlicher Regressionstest.
- Keine Änderungen an Parametern, Preset-Reihenfolge oder Plugin-Identität; Headroom und Grenzen dokumentiert.

## 1.3 — Audio Drama Spatial Environments

- Einheitlicher Produktuntertitel in Plugin, Dokumentation, Release und Homepage.
- Classic-Herstellerzeile mit automatisch erzeugter öffentlicher Projektversion; Titel und Untertitel nebeneinander. Retro I/IV zeigen dieselbe Versions-/Produktkennung, Originalgrafiken bleiben unverändert.
- Öffentliches Zwei-Ziffern-Schema: Tag v1.3 und ZIP SpatialLab-v1.3-Windows-x64-VST3.zip; intern 1.3.0.
- Neue echte Windows-Aufnahmen aller Looks und ein aus den Aufnahmen erzeugtes, beim Release geprüftes Screenshot-Manifest.
- Keine Änderungen am v1.2.0-DSP, an Raumabstimmungen, Parametern, State oder Plugin-Identität.

## 1.2.0 — Raumakustik für Sprache neu abgestimmt

- Alle 26 bestehenden Umgebungen mit dokumentierten neutralen Geometrien, Wegdifferenzen, Absorptions-/Streuannahmen und frequenzabhängiger Dämpfung neu abgestimmt.
- 19 Indoor-/Fahrzeug-/Cockpitprofile mit getrennten geometrischen Erstreflexionen für links/rechts und wahrnehmbaren kurzen Kabinenrückwürfen.
- Dichte schwache Waldstreuung, frühe Fassadenrückwürfe und ein kontrollierter dichter Nachhallanteil für Tunnel und Unterführung.
- Canyon mit nahen unregelmäßigen Felsreflexionen statt einer regelmäßigen späten Pingpong-Folge. Offene Landschaft bleibt nahezu trocken.
- Keine pauschale Ausgangsverstärkung, Normalisierung oder zusätzlichen Audioparameter; weiterhin 100 % Wet, kein Oversampling.
- GUI, Originalfrontplatten, 26 Preset-Indizes/-Keys, Plugin-/Herstellerkennung, Parameter-IDs und Schema 5 unverändert. Keine zusätzlichen Legacy-/Migrationspfade.
- Produktions-DSP vor/nach Änderung eingefroren und bei 48 kHz mit identischer Original-Sprachquelle gemessen. Neue Tests für alle 26 Presets bei 44,1/48/96 kHz, Reglerextreme, deterministische Blockverarbeitung, Presetwechsel und Nullallokationen. Windows-/Linux-Abnahme und pluginval Level 8 erfolgreich.


## 1.1.2 — Classic-Drehregler

- Classic Dunkel/Hell: SIZE und TONE im selben Look wie LOCATIONS, RADIOPHONE und die übrigen Stromschlag-Plugins; Strichstärke und Punkt wachsen mit der Reglergröße statt bei 8 px zu enden.
- Keine Änderungen an DSP, Räumen, Parametern, Session-Schema, Plugin-Identität oder Retro-Look.

## 1.1.0 — Classic GUI

- Drei kosmetische Looks im selben Plugin: Retro, Classic Dunkel und Classic Hell. Retro behält Episode I/IV, Originalfrontplatten und Animationen.
- Classic mit gemeinsamem Preset-Browser, SIZE/TONE im RADIOPHONE-Stil mit orangefarbenem Wertebogen und Untertitel rechts neben dem Plugin-Namen.
- Look-Auswahl über das Retro-Zahnrad oder die Classic-Kopfzeile, separat von Audio-State und Episode-Präferenz gespeichert.
- Keine Änderungen an DSP, 26 Raumabstimmungen, Parametern, Session-Schema oder Plugin-Identität gegenüber v1.0.0.
- Erweiterte GUI-Regression, unveränderte Dateien per SHA-256 geschützt und pluginval Level 8 in der vollständigen Windows-Abnahme.

## 1.0.0 — erste stabile Veröffentlichung

- 26 Umgebungen in vier Kategorien; algorithmische Indoor- und Outdoor-Reflexionen, ausschließlich 100 % Wet für Send-/FX-Kanäle.
- Retro Episode I und IV mit skalierbarer Oberfläche und kategorisiertem Preset-Browser.
- Session-Schema 5 mit linear kodierten Raumwerten; ältere Test-Sessions sind nicht kompatibel.

## Final three-control concept — development

- Expose only Raum, Größe and Klang, with a custom three-control editor and neutral macro midpoints.
- Reset Size/Tone immediately on actual preset changes, including host automation without an editor; defer host notifications to the message thread.
- Remove all expert/gain parameters. Keep early/late, diffusion, delay, damping and stereo voicing inside authored presets; always output 100% wet.
- Process only the selected preallocated preset, clear old tails on selection, and remove cross-room blending/motion features.
- Add schema-3 state and migrate prototype schemas 1/2 to the selected room with neutral macros.
- Focus voicing, processor regression and steady/macro/preset-switch CPU profiling on 44.1/48 kHz.

## Send-only revision — superseded prototype

- Prioritized 48 kHz audio drama and 44.1 kHz music for full automated regression and CPU profiling; higher rates have short smoke coverage. No oversampling.
- Removed the direct path and Dry/Wet parameter. Output is always wet; renamed Output to Wet Output Level and added smoothed Early/Late Balance (neutral midpoint retains room voicing).
- Added schema-2 state with migration of schema-1 wet controls; obsolete mix is discarded rather than reinterpreted as a new automation ID.
- Plugin bypass callback now mutes the send output while advancing room state.
- Replaced runtime circular-buffer division and avoided coefficient recalculation when controls are unchanged.
- Added endpoint isolation, wet mono/stereo routing, legacy-state/bypass regression checks, and a primary-rate CPU benchmark captured in Windows CI artifacts.

## 0.1.0 — initial prototype (superseded where noted above)

- Added JUCE 8.0.6/CMake Windows x64 VST3 target with fixed plugin identity.
- Implemented Living Room, Kitchen and Bathroom: signed early reflections and damped eight-line feedback networks.
- Added independent stereo dry routing, mono expansion/fold-down and explicit supported bus layouts.
- Added six stable APVTS parameters, smooth control changes and versioned session state.
- Added a generic JUCE editor for the first functional milestone.
- Added native DSP tests, JUCE processor integration tests, Windows artifact CI and Linux sanitizer CI.
- Documented build/installation, parameter contract, DSP ownership and pre-release validation limits.
