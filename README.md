# PaintingWorld – Begehbare Gemälde (Voxel-FPS)

Eine begehbare Ego-Perspektive-Welt im Browser, gerendert per **Voxel-Space-Renderer** (Heightmap + Colormap) in einer einzigen HTML-Datei – keine Bibliotheken, keine Installation.

## Konzept

Du gehst auf einem **geschlängelten Gehweg**, der dich durch alle 4 Gemälde-Bereiche führt (Bewegung ist an den Weg gebunden, seitlich nur leicht ausweichbar). Jeder Bereich ist wie eine Szene aus einem berühmten Gemälde gestaltet, mit Motiven aus mehreren Werken:

- **Bereich 1 – Monet (Impressionismus):** Seerosenteich mit animated schimmerndem Wasser, Lotusblüten, Weide, japanische Brücke, Blumenwiese, dazu Sonnenblumen (van-Gogh-Motiv)
- **Bereich 2 – Munch (Expressionismus):** Fjord mit Holzbrücke (Der Schrei), die schreiende Figur auf der Brücke, Silhouetten, wirbelnder Feuerhimmel mit Sonne
- **Bereich 3 – Picasso (Kubismus):** kantige Stufenlandschaft in kräftigen Flächenfarben, kubistischer Monolith mit Gesicht, Gitarre, Totem
- **Bereich 4 – Dalí (Surrealismus):** flache Wüste mit Klippen, lange Schatten, toter Baum mit schmelzender Uhr (Beständigkeit der Erinnerung), Uhrenblock, Elefant auf Stelzenbeinen, freistehende Tür

Die 3 Übergänge sind **Tore mit goldenen Pfeilern**, markiert auf der Minimap.

## Technik

- Voxel-Space-Rendering (256×256 Heightmap/Colormap), pro Bereich prozedural generiert
- Animiertes Wasser, Distanz-Nebel, Sprite-Billboards (26 Objekte) mit Terrain-Occlusion
- Pro Bereich eigene Skybox (Verlauf + gemalte Dekorationen)
- Minimap mit Gehweg, Toren und Spielerposition, HUD mit Bereichsanzeige, Head-Bob

## Start

`index.html` lokal im Browser öffnen (Doppelklick).

## Steuerung

- **W/S oder ↑/↓:** vor/zurück auf dem Gehweg · **A/D:** seitlich ausweichen (begrenzt)
- **←/→:** blick drehen · **Maus klicken:** Pointer-Lock-Look
- **Touch:** links Joystick (vor/zurück/seitlich), rechts wischen = blick drehen
