# Fassungsrunde TIDE, 06.12.2026: je Abschnitt 20 Fassungen

Robert (Tasty Studios) will für die Startseite des Beispielhotels TIDE je Abschnitt **20 grundverschiedene Fassungen** sehen,
«luxuriöser, eleganter, mit Wow-Effekt, mit Animationen, die zu einem Luxushotel passen». Jede Fassung wird auf der
Wahlseite an ihrem echten Platz gezeigt und mit ← → umgeschaltet. Konzeptphase: eigene Ideen sind erwünscht.

Ordner: `/Users/robertreff/Desktop/Website-Projekte/Hotelkonzept-Hamburg/.claude/worktrees/tide-website-5f71ae/website/`
Wahlseite: `http://localhost:8978/haus/Hotelkonzept-Hamburg/.claude/worktrees/tide-website-5f71ae/website/wahl.html?w=<abschnitt>.<n>`
(zeigt Fassung n des Abschnitts; 0 ist der heutige Stand).

## Was du lieferst (nur diese Dateien anfassen)
- `_wahl/<abschnitt>.py` mit `TITEL = '…'` und `def varianten(K): return [(name, html), …]` (genau 20 Einträge).
- `_wahl/<abschnitt>.css` (alle Regeln unter deinem Präfix, siehe unten), optional `_wahl/<abschnitt>.js`.
- Nichts anderes ändern: nicht `bau.py`, nicht `assets/tide.css|js`, nicht `haus.py`, keine anderen `_wahl/`-Dateien.
- Bauen: `python3 bau.py wahl` (baut nur wahl.html; Fehler in deinem Modul werden ausgegeben, dann fällt dein Abschnitt auf «Heute» zurück).

## Werkzeugkasten `K` (aus bau.py)
- `K.bild(name, alt, cls='', sizes='(max-width:900px) 100vw, 50vw', i=0, pos=None, tag='figure', inhalt='')` → `<figure class="bild …">` mit Auftritt (steigt herauf, Foto zoomt 1,12 → 1), Grundfarbe des Bildes dahinter. `i` staffelt.
- `K.img(name, sizes, alt, erst=False, pos=None)` → nacktes `<img>` mit srcset (für eigene Bauweisen, z. B. Hintergrund).
- `K.titel('Zeile eins|*Zeile zwei*', cls='t1', tag='h2', idn=None)` → Titel rollt zeilenweise aus dem Schlitz; `*…*` = zweite Farbe (Olivenholz, auf Dunkel Stein).
- `K.knopf(text, href, art='')` (art `'hell'` auf Dunkel/Foto) → Pille mit Knauf. `K.feld(name, label, 'datum'|'zahl', wert, einheit='Nacht|Nächte', lo, hi)` → Feld mit ‹ › (Buchungsleiste: `<form class="buchen" action="kontakt.html">…felder…{K.knopf('Zimmer anfragen','',tag='button')}</form>`).
- `K.e` (HTML escape), `K.euro(n)`, `K.H` (Hausakte haus.py), `K.B` (Bildliste mit w, h, farbe), `K.LOGO_SVG` (Logo, Farbe über currentColor, nie verändern), `K.PFEIL`.
- Klassen aus `assets/tide.css`: `.w` (Breite 1480 + Rand), `.ab` (Abschnittspolster), `.ab--grund2`, `.ab--stein`, `.dunkel` (Olivbaum), `.tapete` (Wellen-Tapete aus dem D des Logos), `.t1 .t2 .t3`, `.klein`, `.lead`, `.sw` (schwebt herauf, `style="--i:n"` staffelt), `.bild`, `.bogen` (Bogen oben rund, aus der Architektur), `.rund`, `[data-zaehlen="140"]` (Zahl zählt hoch, im Blick).
- Farben (CSS-Variablen): `--kalk #F7EEE0`, `--grund2 #EDE1CF`, `--stein #D9C7B0`, `--olivholz #948055`, `--olive #63512F`, `--olivbaum #474020`, `--kiefer #25210F`. Schriften: `var(--titel)` Marcellus, `var(--text)` Jost. Kurve `var(--e1)` = cubic-bezier(.16,1,.3,1).
- Jede Fassung ist ein vollständiger Abschnitt (`<section …>`; beim Fuss `<footer class="fuss …">`). Abschnitte legen sich mit runden oberen Ecken über den vorigen (macht die Seite selbst). Hintergrund immer deckend setzen.

## Präfixe (CSS-Klassen nur so, sonst Zusammenstösse)
hero `wh-` · zahlen `wz-` · restaurants `wr-` · bar `wb-` · spa `ws-` · schluss `wl-` · fuss `wf-`. Je Fassung zusätzlich eine Klasse wie `wh-7`.
JS: eine IIFE, nur Elemente unter deinem Präfix; wird eine Fassung gezeigt, feuert `document` das Ereignis `tide:neu` (detail = die gezeigte `.wv`). `prefers-reduced-motion` stellt alles hin.

## Regeln von Robert (alle gelten, ohne Ausnahme)
- **Keine KI-Floskeln, keine Sprüche**: keine Sinnsprüche, kein «X statt Y», «nicht X, sondern Y», keine Adjektiv-Ketten («ruhig, klar, edel»), keine Gefühls- oder Raunsätze («ein Erlebnis aus einem Guss», «eine Welt, in die man hineingeht»). Nur normale Sätze mit Tatsachen. Titel enden mit Punkt, normale Schreibung, Sie-Form, ss statt ß.
- **Nichts erfinden**: Fakten nur aus `haus.py` (`K.H`). Keine Öffnungszeiten, Preise, Namen, Angebote, die dort nicht stehen. Nirgends «by Tastyrob».
- **Wertigkeit**: jeder Satz wertet auf (Sorgfalt, der einzelne Gast); nie Menge, Abfertigung, Stückzahlen als Pointe.
- **Leerraum**: nie eine halb leere Reihe, nie ein Loch, nie Text über den Rand, auf jeder Breite (1280, 1440, 1920, 390). Raster mit fester Spaltenzahl, nie auto-fit/auto-fill. Tafeln nebeneinander nur mit gleich viel Inhalt. Grosse Zahlen (ab 28 px) stehen immer in einer Tafel (Vorfahr mit Hintergrund, Rahmenlinie oder Schatten).
- **Bilder**: echte, ganze Fotos, gross, Kante an Kante oder mit runden Ecken (Radien 30/22/16). Keine Linienrahmen um Bilder, keine Freisteller, keine Requisiten, kein Film, kein Wort-Laufband, kein dasselbe Bild zweimal in einer Fassung. Bildliste: `_wahl/BILDER.md`; Übersichten ansehen: `../bilder-tide/uebersicht-hotel.jpg`, `uebersicht-restaurants.jpg`, `uebersicht-marisma-arve.jpg` (mit dem Read-Werkzeug). Bilder vorher ansehen, Motiv muss zum Satz passen. Möglichst Bilder, die auf der Startseite noch nicht stehen («schon auf einer Seite» in BILDER.md).
- **Bewegung, luxuriös**: nur `transform` und `opacity` (und `clip-path` sparsam), alles kommt von unten oder setzt sich (Zoom ins Bild, Kamerafahrt 1,07 → 1 über 3 s, Titel aus dem Schlitz, Gruppen gestaffelt 90–150 ms). Fotos nie aus Deckkraft 0 einblenden. Nie seitwärts hereinfliegen, kein Vorhang, kein Tor, keine Türflügel, kein Ladebildschirm, nichts klappt, dreht, pendelt, flackert, kein Hover-Heben von Bildern, kein Kapern des Scrollens, keine scroll-gekoppelten Mitläufer. Eine Bewegung je Blick, flüssig. Erlaubt und gern: Licht, das sich langsam über eine Fläche legt, Wasser- oder Tide-Linie, die einmal steigt, Bilder, die sich nacheinander zu einer Wand schliessen, Masken, die ein Foto aufziehen, langsame Kamerafahrt.
- **Keine KI-Optik**: keine Punkt-Etiketten, keine Kicker-Zeilen über Titeln, keine nummerierten Listen, keine grauen Kachelraster, keine Pillen-Reihen, keine Punkte in Knöpfen.
- **Knöpfe**: `K.knopf()`; Texte sagen, was passiert («Zimmer anfragen», «Tisch reservieren»). Ziele: `zimmer.html`, `restaurants.html#kinilaw|#marisma|#arve`, `bar.html`, `spa.html`, `anreise.html`, `kontakt.html?art=zimmer|tisch|nachricht` (Tisch auch `&restaurant=kinilaw`).
- **Handy** (390): eigene, gute Fassung, einspaltig wo nötig, kein seitliches Überlaufen, Schrift ≥ 16 px (Kleinschrift ≥ 13 px).
- Jede der 20 Fassungen grundverschieden (Anordnung, Bildwahl, Textstelle, Bewegung). Namen der Fassungen: zwei, drei Wörter, die die Anordnung beschreiben (z. B. «Bogen links, Satz rechts»), keine Werbewörter.

## Prüfen (einmal je Fassung, dann fertig)
- Aufnahme: `_werkzeug/schuss.sh --blick "<wahlseite>?w=<abschnitt>.<n>" /private/tmp/claude-501/s/804811688023/scratchpad/<abschnitt>-<n>.png 1440 "#w-<abschnitt>"` und dasselbe mit `390`. Das Skript lässt nur eine Browser-Instanz zur Zeit zu (wartet selbst). Nie Chrome beenden, keinen eigenen Browser starten.
- Bild ansehen (Read). Fehler beheben, nur die Stelle neu aufnehmen. Keine Wiederholungsrunden über alles.
- Ganz am Ende: `python3 bau.py wahl` muss ohne FEHLER laufen.
- Bericht (kurz): die 20 Namen, welche Bilder, was du nicht prüfen konntest.
