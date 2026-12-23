# Vierer

Vier Steine in eine Reihe bringen – gegen die Rechenmaschine oder zu zweit, im
knallbunten Retro-Look der 70er. Als einzelnes HTML-Dokument, ohne Server,
ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Vierer/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Spiel** | Brett mit 7 Spalten und 6 Reihen; vier eigene Steine waagerecht, senkrecht oder schräg gewinnen |
| **Gegner** | Rechenmaschine in drei Stufen oder zu zweit an einem Gerät oder per Link auf zwei Geräten |
| **Chef kommt!** | Roter Knopf: sofort eine Tabelle statt des Spiels, das Spiel steht still; zurück mit „Zurück“ oder Esc |
| **Anstoß** | Rot beginnt; gegen die Rechenmaschine wechselt die eigene Farbe mit jeder Partie |
| **Spielstand** | Toranzeige „Du 0 : 0 Rechenmaschine“ bzw. „Rot 0 : 0 Gelb“, nur solange die Seite offen ist |
| **Darstellung** | Tag im 70er-Retro-Look, Nacht in Schwarz mit Neonfarben; folgt der Geräteeinstellung, im Zahnrad umschaltbar |

---

## Bedienung

Gegner wählen, gegen die Rechenmaschine zusätzlich die Stufe. Eine Spalte
antippen – der Stein fällt auf den untersten freien Platz. Am Rechner zeigt das
Überfahren einer Spalte, wo der Stein landen würde. Tastatur: Pfeiltasten
wählen eine Spalte, Enter oder Leertaste werfen ein, die Ziffern 1 bis 7 werfen
direkt in die Spalte. „Neue Partie“ startet die nächste Partie.

Mit „Per Link“ läuft eine Partie auf zwei Geräten: Nach dem eigenen Zug auf „Zug schicken“ tippen und den Link weitergeben; wer ihn öffnet, ist dran. Die ganze Partie steht hinter „#“ in der Adresse – dieser Teil wird nicht an einen Server übertragen, bleibt aber im Browserverlauf. 

Jeder Sieg ist ein Tor; ein volles Brett ohne Vierer zählt nicht. Ein Wechsel
des Gegners setzt den Spielstand auf 0 : 0, ein Wechsel der Stufe startet eine
neue Partie und behält den Stand. Das Zahnrad oben rechts schaltet zwischen
Auto, Tag und Nacht um; die Auswahl gilt nur bis zum Neuladen.

Das Spiel läuft ausschließlich im Browser; es wird nichts gespeichert und
nichts übertragen.

---

## Annahmen & Grenzen

- Die Rechenmaschine durchsucht die möglichen Züge mit Minimax und
  Alpha-Beta-Beschneidung. Vorausschau: Leicht 2 Züge (zusätzlich in rund
  35 % der Züge ein Zufallszug – nur unter Spalten, die nicht sofort verlieren:
  eine offene Dreierreihe blockt sie immer), Mittel 4 Züge, Schwer 8 Züge.
  Einen sofortigen Siegzug nimmt sie auf jeder Stufe.
- Bewertung von Stellungen über offene Viererreihen und die Mittelspalte; bei
  gleich guten Zügen entscheidet der Zufall. Die Rechenmaschine spielt stark,
  aber nicht perfekt.
- Zufall (Zufallszüge auf Leicht, Wahl unter gleich guten Zügen) aus
  `crypto.getRandomValues` des Browsers, gleichverteilt per
  Verwerfungsverfahren.
- Bewusst ohne Zeitmessung, Bestenliste oder Online-Funktion; „Per Link“ kommt ohne
  Verbindung und ohne Server aus.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Brett und Steine rein per CSS gezeichnet; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- Web-App-Manifest für „Zum Home-Bildschirm“.
- `index.html` ist minifiziert.

---

## Schriften

- Shrikhand – © 2015 Jonny Pinhorn, SIL Open Font License 1.1.
- Bungee – © 2023 The Bungee Project Authors, SIL Open Font License 1.1.
- Silkscreen – © 2001 The Silkscreen Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Privates, nicht kommerzielles Angebot. Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
