# Einstellungen

Du erreichst die Einstellungen über **„Mehr" → „Einstellungen"**. Die Seite hat vier Gruppen.

---

## Konto

Ganz oben steht, **als wer** du auf diesem Gerät angemeldet bist. Darunter:

| Zeile | Was sie tut |
|---|---|
| **Aktive Org-Einheit** | Welche Einheit die App gerade zeigt. Ein Tipp öffnet denselben Umschalter wie der Chip oben in der Leiste (siehe [Bedienung](Bedienung#die-obere-leiste-org-einheit-und-glocke)). |
| **Auszahlungspräferenz** | *Auszahlung* oder *Org-Kasse* — deine Voreinstellung für Einsätze. |
| **Blueprints mit Org teilen** | Ob deine Blueprints in der [Blueprint-Verfügbarkeit](https://github.com/krt-profit/basetool/wiki/Blueprint-Verfuegbarkeit) für andere sichtbar sind. |
| **RSI-Handle (optional)** | Dein Handle aus dem Spiel. *Neu mit dem nächsten Update nach 0.3.1.* |
| **Verbundene Anwendungen** | Öffnet im Browser die Seite, auf der du siehst, welche Tools mit deinem Konto verbunden sind, und sie trennst. Die Seite gibt es nur im Browser. *Neu mit dem nächsten Update nach 0.3.1.* |

Auszahlungspräferenz, Blueprint-Freigabe und RSI-Handle liegen **auf dem Server**, nicht auf dem
Gerät: sie gelten auf allen deinen Geräten und im Browser, und was du im Browser änderst, zeigt die
App auch. Lassen sie sich nicht laden, sagt die App das und bietet **„Erneut versuchen"** an.

**RSI-Handle.** Trag ihn ins Feld ein und tippe **„Speichern"**; zum Entfernen leerst du das Feld und
speicherst. Wofür er gut ist, steht direkt darunter: ein verbundenes Tool darf fragen, ob ein Handle
zu dir gehört — das Basetool antwortet nur *ja*, *nein* oder *unbekannt* und gibt den Handle nie
heraus. Ein Handle hat 3 bis 60 Zeichen aus Buchstaben, Ziffern, Unterstrich und Bindestrich. Ist
er schon einem anderen Profil zugeordnet, sagt das Feld es — wem, verrät es nicht.

Deinen Rang zeigt die App nicht — das Beförderungssystem ist in der App noch nicht freigegeben.

---

## App

Diese Einstellungen gelten **nur für dieses Gerät**.

**Sprache — DE | EN.** Unabhängig von der Sprache des Handys. Ab Android 13 erscheint die Wahl auch in
den Android-Spracheinstellungen der App; beide Stellen zeigen denselben Wert.

**App-Sperre (Biometrie).** Aus ab Werk. Eingeschaltet fragt die App **beim Start** und **nach fünf
Minuten im Hintergrund** nach Fingerabdruck, Gesicht oder Gerätesperre, bevor sie wieder etwas
zeigt. Kurzes Wechseln in eine andere App sperrt nicht. Der Sperrbildschirm zeigt keinerlei Daten.
Zusätzlich ist dein gespeicherter Anmelde-Schlüssel dann so verschlüsselt, dass er ohne Entsperren
nicht lesbar ist. Ohne eingerichtete Gerätesperre ist der Schalter ausgegraut.

**Screenshots erlauben.** Aus ab Werk — die App verbietet Bildschirmfotos und -aufnahmen überall,
und auch die App-Übersicht deines Handys zeigt dann keine Vorschau. Brauchst du ein Bild, etwa für
eine Fehlermeldung, schalte den Schalter ein. Dann zeigt allerdings auch die App-Übersicht deine
Daten — **schalte ihn danach wieder aus.**

---

## Benachrichtigungen

*Neu mit dem nächsten Update nach 0.5.0.* Hier wählst du, **welche Arten von Benachrichtigungen** du
erhältst. Jede Art hat einen Schalter, gruppiert wie im Browser: Aufträge, Kartellbank,
Materialbörse, Lager, Verbundene Anwendungen, Konto & Verwaltung und Weitere. Der Schalter ist an,
solange du die Art erhältst; ein Tipp auf die Zeile schaltet sie um und speichert sofort.

Eine abbestellte Art landet **weder im Posteingang noch als Hinweis in der Statusleiste** — bereits
erhaltene Benachrichtigungen bleiben. Dieselbe Einstellung gilt im Browser (Profil →
Benachrichtigungen) und auf allen deinen Geräten, sie liegt auf dem Server.

Drei Arten lassen sich **nicht abbestellen** und stehen ausgegraut an: der Löschantrag eines
Mitglieds, die Ablehnung deines eigenen Löschantrags (beide wegen gesetzlicher Fristen) und die Meldung
über eine neu verbundene Anwendung (ein Sicherheitshinweis). Gibt der Server später eine neue Art
dazu, erscheint sie unter **Weitere**, bis die App sie benennt.

Schlägt das Speichern fehl, springt der Schalter zurück und die App sagt es; lässt sich die Liste
nicht laden, bietet sie **„Erneut versuchen"** an.

---

## Rechtliches & Daten

**Datenschutzerklärung**, **Impressum** und **Nutzungsbedingungen** öffnen die aktuellen Fassungen
im Browser. **Open-Source-Lizenzen** listet jede Fremdsoftware, die in der App steckt, mit ihrer
Lizenz.

Darunter stehen das „Made by the Community"-Logo und die Hinweise zu den Marken von Cloud Imperium —
Pflicht für Fan-Projekte, und deshalb auf Englisch.

---

## Abmelden und Version

**„Abmelden"** fragt vorher nach: Die Sitzung endet, und der gespeicherte Anmelde-Schlüssel wird vom
Gerät gelöscht. Die nächste Anmeldung läuft wieder über das Formular im Browser.

Ganz unten steht die **Versionszeile**, z. B. *„v0.3.0 (15) · API v…"* — die App-Version, ihre
Build-Nummer und die Version der Schnittstelle. Nenn sie, wenn du einen Fehler meldest.

---

*Siehe auch:* [Datenschutz](Datenschutz) · [Bedienung](Bedienung)
