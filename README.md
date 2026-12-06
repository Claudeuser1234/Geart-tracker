# Gear-Tracker

Eine schlichte Web-App, um Wander- und Outdoor-Ausrüstung zu erfassen und Packlisten zusammenzustellen.

**App öffnen:** https://claudeuser1234.github.io/Geart-tracker/

## Funktionen

- **Gear per Link hinzufügen:** Produkt-Links einfügen (auch mehrere auf einmal). Name, Gewicht, Preis und Bild werden automatisch übernommen. Bei Shopify-Shops wird die gewählte Variante erkannt.
- **Gear-Knopf:** Ein Lesezeichen für Shops, die den automatischen Abruf blockieren (Amazon, AliExpress, Galaxus …). Ein Klick auf der Produktseite schickt das Teil direkt in die App. Die Einrichtung erklärt die App selbst unter „Gear-Knopf einrichten“.
- **Packlisten:** Gear in der Ausrüstung auswählen und einer Packliste hinzufügen. Anzahl pro Liste anpassbar, Teile als „getragen“ oder „Verbrauch“ markieren, Basisgewicht wird berechnet.
- **Diagramm:** Gewicht und Kosten pro Kategorie.
- **Währung:** Alle Preise in CHF oder EUR, mit aktuellem Wechselkurs.
- **Hell/Dunkel-Modus.**

## Daten

Alle Daten bleiben im eigenen Browser (localStorage). Wer die App öffnet, sieht nur sein eigenes Gear. Über „Daten exportieren“ und „Daten importieren“ lassen sich Sicherungen machen oder Daten auf ein anderes Gerät übertragen.

## Technik

Eine einzige Datei (`index.html`) ohne Abhängigkeiten. Für den Link-Import nutzt die App öffentliche Abrufdienste (allorigins, r.jina.ai, codetabs), für die Wechselkurse frankfurter.dev.
