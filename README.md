# younite – Verbinde das Team

Ein kleines Puzzle für die younite-Website. Alle Personen sollen zu **einem
einzigen Netz** verbunden werden – ohne dass sich Linien kreuzen und ohne
dass eine Person mehr Verbindungen trägt, als sie tragen kann.

12 Level, Deutsch und Englisch, funktioniert mit Maus und mit dem Finger.

## Ausprobieren

`index.html` doppelklicken. Mehr braucht es nicht – kein Server, keine
Installation.

## Die Regeln im Spiel

1. Alle Personen zu einem einzigen Netz verbinden.
2. Linien dürfen sich nie kreuzen.
3. Jede Person hat eine Grenze. Die Punkte rund um eine Person zeigen, wie
   viele Verbindungen sie trägt – ist der Kreis voll, geht nichts mehr.
4. Zwei Personen, die schon (auch über Umwege) verbunden sind, lassen sich
   nicht nochmal direkt verbinden.

Ab Level 5 gibt es **orange Verbindungen**: die bestehen bereits und
bleiben, man muss drumherum planen.

Die Linien reichen immer exakt für die Lösung. Geht eine nicht mehr auf,
hilft „Zurück" oder „Neu".

## Auf die Website bringen

Das Spiel ist **eine einzige Datei**. Am einfachsten so:

### Schritt 1 – Datei hochladen (Hostfactory)

1. Im Kunden-Center `my.hostfactory.ch` einloggen
2. Links auf **Dateien** klicken
3. Im Ordnerbaum zu `httpdocs` gehen
4. Oben auf **Neuer Ordner** klicken, Ordner `spiel` nennen
5. In den Ordner `spiel` hineinklicken
6. Oben auf **Upload** klicken und `index.html` auswählen

Danach ist das Spiel erreichbar unter:
`https://younite.consulting/spiel/`

### Schritt 2 – Auf einer Seite einbinden

In Breakdance (oder in einem WordPress-Block „Custom HTML") diesen Code
einfügen:

```html
<iframe src="https://younite.consulting/spiel/"
        title="younite – Verbinde das Team"
        loading="lazy"
        style="width:100%;max-width:560px;height:640px;border:0;display:block;margin:0 auto"></iframe>
```

Die Höhe von `640px` ist ein guter Startwert. Wirkt es zu gedrängt, einfach
auf `720px` erhöhen – der Inhalt zentriert sich von selbst.

> Alternativ kann der gesamte Inhalt von `index.html` auch direkt in einen
> „Custom HTML"-Block kopiert werden. Der iframe ist aber sauberer, weil
> sich die Seiten-Styles von WordPress dann nicht ins Spiel einmischen.

## Etwas ändern

Alles steckt in `index.html`, ganz ohne Build-Schritt.

| Was | Wo in der Datei |
|---|---|
| Texte, beide Sprachen | `var I18N = { de: … , en: … }` |
| Die Sprüche nach jedem Level | `wins: [ … ]` |
| Anzahl und Schwierigkeit der Level | `var LEVELS = [ … ]` |
| Farben | `var C = { … }` (Canvas) und `:root{…}` (Rahmen) |
| Link auf dem Schluss-Bildschirm | `id="ctaLink"` |

Die Level-Tabelle liest sich so:

```js
{ n:9, slack:1, locked:1 }
//  |        |         └── so viele Verbindungen sind schon da (orange)
//  |        └── wie viel Luft jede Person über das Nötige hinaus hat
//  |            (0 = sehr knapp und knifflig, 2 = grosszügig)
//  └── so viele Personen
```

Jedes Level wird aus seiner Nummer berechnet. Level 7 sieht darum immer
gleich aus – und jedes Level ist garantiert lösbar, weil es rückwärts aus
einer fertigen Lösung gebaut wird.

## Technisches

- Eine Datei, ca. 110 KB, kein Framework, kein Build, keine Abhängigkeiten
- **Keine externen Requests, keine Cookies, kein Tracking.** Die Schrift
  Montserrat steckt direkt in der Datei – dadurch braucht es weder einen
  Cookie-Hinweis noch eine Google-Fonts-Einbindung
- Gespeichert wird nur der erreichte Level-Stand und die Sprachwahl, lokal
  im Browser der Person (`localStorage`)
- Getestet auf iPhone-, Tablet- und Desktop-Grössen, hoch und quer
- Berücksichtigt `prefers-reduced-motion`

## Lizenz

Der Code gehört younite consulting.

Die eingebettete Schrift **Montserrat** steht unter der SIL Open Font
License 1.1 – der Lizenztext liegt in `OFL.txt` und muss bei der Datei
bleiben.
