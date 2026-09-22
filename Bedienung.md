# Bedienung

Diese Seite erklärt, was in der ganzen App gleich funktioniert: die Navigation, die Org-Einheit,
gesperrte Knöpfe, die Live-Aktualisierung und das Verhalten ohne Netz. Was die einzelnen Bereiche
können, steht unter [Bereiche](Bereiche).

---

## Navigation

**Auf dem Handy** steht unten eine Leiste mit fünf Zielen:
**Übersicht · Einsätze · Aufträge · Lager · Mehr**.

**Auf dem Tablet** steht links eine Seitenleiste mit acht Zielen:
**Übersicht · Einsätze · Aufträge · Lager · Hangar · Raffinerie · Börse · Mehr**.

**„Mehr"** öffnet die übrigen Bereiche: Hangar, Materialbörse, Raffinerie, Mein Inventar,
Game-Items, Blueprint-Verfügbarkeit, Bank, Handel und die Einstellungen.
**Operationen** findest du nicht dort, sondern in **Einsätze** über den Umschalter
„Einsätze / Operationen" oben in der Liste.

- Jedes Ziel der Leiste merkt sich, wo du warst — eine geöffnete Liste behält ihre Position, ein
  geöffnetes Detail bleibt offen, während du woanders nachschaust.
- Ein **zweiter Tipp** auf das Ziel, in dem du schon bist, bringt dich an den Anfang der Liste.
- **Zurück** führt von jedem Ziel auf die Übersicht und von dort aus der App.
- Die meisten Listen lassen sich durch **Herunterziehen** neu laden.

**Auf dem Tablet** stehen Liste und Detail nebeneinander (Einsätze, Aufträge, Raffinerie, Bank …),
und wo der Browser eine Tabelle zeigt — Hangar, Lager —, zeigt die App auch eine.

---

## Die obere Leiste: Org-Einheit und Glocke

Auf den Zielen der Navigationsleiste zeigt die obere Leiste rechts zwei Dinge:

- **Den Org-Einheit-Chip.** Er zeigt, welche Einheit du gerade siehst. Ein Tipp öffnet den
  Umschalter: eine einzelne Staffel oder ein Spezialkommando, oder **„Alle meine Org-Einheiten"**
  (als Admin: **„Alle Org-Einheiten"**). Die Wahl gilt für alle Bereiche und bleibt über einen
  Neustart erhalten. Wie die Einheiten zusammenhängen:
  [Organisation](https://github.com/krt-profit/basetool/wiki/Organisation).
- **Die Glocke** mit der Zahl deiner ungelesenen Benachrichtigungen. Ein Tipp öffnet den Posteingang
  — siehe [Benachrichtigungen](Benachrichtigungen).

Bildschirme, die du von dort aus öffnest (ein Detail, ein Formular, alles aus „Mehr" auf dem Handy),
tragen stattdessen einen Zurück-Pfeil und ihre eigenen Aktionen, etwa das **⋮**-Menü im Hangar.

---

## Gesperrte Knöpfe: sichtbar, aber mit Schloss

Was deine Rolle nicht erlaubt, wird **nicht versteckt**. Der Knopf bleibt sichtbar, trägt ein
**Schloss** und sagt beim Antippen, was fehlt — zum Beispiel *„Dafür brauchst du die Rolle
Logistiker."* Bei fremden Lager-Einträgen nennt er stattdessen die Regel, dass nur die eigene Zeile
dir gehört. So weißt du, wen du fragen musst.

Die App erfindet dabei keine eigenen Regeln: sie fragt den Server, was du darfst. Welche Rolle was
darf, steht unter
[Rollen und Berechtigungen](https://github.com/krt-profit/basetool/wiki/Rollen-und-Berechtigungen).

---

## Die App aktualisiert sich live

Ändert jemand im Browser oder in einer anderen App einen Auftrag, das Lager, einen Einsatz oder die
Bank, zieht die App den betroffenen Bereich nach — ohne dass du etwas tust und ohne dass die Anzeige
leer blinkt. Umgekehrt sehen alle anderen deine Änderungen sofort. Das läuft, solange die App im
Vordergrund ist.

---

## Wenn zwei gleichzeitig ändern

Hat jemand denselben Eintrag geändert, während du ihn bearbeitet hast, erscheint
**„Konflikt festgestellt"**. Deine Eingabe bleibt stehen; **„Neu laden"** holt den aktuellen Stand,
danach speicherst du erneut. Änderungen an **anderen** Teilen desselben Eintrags (z. B. ein anderer
Abschnitt eines Einsatzes) kollidieren nicht.

---

## Ohne Netz

- Oben erscheint ein Banner **„Offline — keine Verbindung"**.
- Was die App schon geladen hat, bleibt stehen und lässt sich weiterlesen.
- **Ändern geht nicht** — die Knöpfe sind ausgegraut („Schreiben ist gesperrt, bis die Verbindung
  zurück ist."), statt dass die App etwas sammelt und später mit veraltetem Stand abschickt.
- Die App speichert nichts für später: nach einem Neustart ohne Netz gibt es nichts zu lesen.

---

## Wenn der Server ausgelastet ist

Statt einer Fehlermeldung zeigt die App **„Signal instabil"** mit einem Countdown und versucht es
selbst erneut — nach 3, 6 und 12 Sekunden, dann alle 30 Sekunden. **„Jetzt erneut versuchen"** wartet
nicht. Bereits geladene Inhalte bleiben stehen.

---

## Wenn ein Speichern abgelehnt wird

Nennt der Server einen Grund — ein Feld zu lang, ein Wert außerhalb des erlaubten Bereichs —, steht
genau dieser Satz in der App. Ohne eigenen Grund hängt die App den Statuscode und eine Referenz an,
z. B. *„(HTTP 403 · Ref. 1f12be12)"*. Gib die Referenz mit, wenn du den Fehler meldest; damit lässt
er sich in einem Schritt nachvollziehen.

---

*Weiter:* [Bereiche](Bereiche) · [Benachrichtigungen](Benachrichtigungen) · [Einstellungen](Einstellungen)
