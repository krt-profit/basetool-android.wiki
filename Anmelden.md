# Anmelden

Du meldest dich mit deinem **gewohnten Basetool-Zugang** an — derselbe wie im Browser. Ein Konto
legst du nicht in der App an; wie du zu einem Zugang kommst, steht unter
[Erste Schritte](https://github.com/krt-profit/basetool/wiki/Erste-Schritte).

---

## Der erste Start

1. Auf dem Anmeldebildschirm **„Anmelden"** tippen.
2. Die App öffnet kurz den **Browser** mit dem Anmeldeformular des Basetools. Das ist Absicht: dein
   Passwort wird nie in der App eingegeben, und die App bekommt es nie zu sehen. Die
   [Anmeldung mit Discord](https://github.com/krt-profit/basetool/wiki/Discord-Anmeldung)
   funktioniert auf demselben Weg.
3. Nach der Anmeldung springt der Browser von selbst zurück in die App. Solange steht dort
   „Anmeldung läuft …".
4. Die App prüft deinen Zugang („Zugang wird geprüft …") und zeigt beim ersten Mal die
   **Nutzungsbedingungen** (siehe unten).
5. Danach landest du auf der **Übersicht**. Auf Android 13 und neuer fragt die App jetzt einmal, ob
   sie Benachrichtigungen zeigen darf.

Ohne Netz sagt dir der Anmeldebildschirm das schon vorher („Keine Verbindung", **„Erneut
verbinden"**).

Unten auf dem Anmeldebildschirm erreichst du **Datenschutz**, **Impressum** und
**Nutzungsbedingungen** (öffnen im Browser) und siehst die Versionszeile der App.

---

## Wenn dein Zugang noch nicht bereit ist

| Bildschirm | Bedeutung |
|---|---|
| **„Freigabe ausstehend"** | Dein Zugang wartet auf Freigabe durch die Administration. Die App prüft **jede Minute** selbst nach („Automatische Prüfung alle 60 s") und geht weiter, sobald du freigeschaltet bist. **„Status aktualisieren"** prüft sofort. |
| **„Keine Rolle vergeben"** | Du bist freigegeben, hast aber noch keine Rolle. Die vergibt die Administration — danach geht es von selbst weiter. |
| **„Zugang abgelehnt"** | Dein Zugang wurde nicht freigegeben. Wende dich an die Administration, wenn du das für einen Irrtum hältst. |
| **„Verification Offline"** | Die Freigabe-Prüfung hat nicht geantwortet. **Deine Anmeldung bleibt gültig** — die App versucht es selbst weiter und zeigt, in wie vielen Sekunden. **„Jetzt erneut versuchen"** prüft sofort. |

Auf allen vier Bildschirmen kannst du dich direkt **abmelden**, ohne Rückfrage — dort ist das der
Ausweg, kein Versehen.

---

## Die Nutzungsbedingungen

Hast du den aktuellen Nutzungsbedingungen noch nicht zugestimmt, zeigt die App nach der Anmeldung
den vollständigen Text, genau so, wie er auf dem Server steht:

- Kästchen **„Ich akzeptiere die Nutzungsbedingungen …"** setzen und **„Akzeptieren"** tippen.
- Oder **„Ablehnen und abmelden"** — ohne Zustimmung kannst du das Basetool nicht nutzen; die App
  fragt vorher nach und meldet dich dann ab. Du kannst dich jederzeit neu anmelden und zustimmen.

Das passiert nur einmal je Fassung. Ändern sich die Bedingungen, fragt die App erneut.

### Wenn sich die Bedingungen ändern, während die App offen ist

*Neu mit dem nächsten Update nach 0.3.1.*

Dann erscheint über dem Bildschirm, auf dem du gerade bist, **„Nutzungsbedingungen
aktualisiert"** mit der neuen Fassung. Es gibt genau zwei Wege weiter:

- **„Bestätigen"** — die App speichert deine Zustimmung, schließt das Fenster und schickt ab, was
  gerade abgelehnt wurde. Du machst genau dort weiter, wo du warst; Eingaben bleiben erhalten.
- **„Abmelden"** — ohne Zustimmung geht es nicht weiter.

Wegtippen oder mit „Zurück" schließen lässt sich das Fenster nicht: es käme beim nächsten Schritt
sofort wieder. Ohne Verbindung ist „Bestätigen" ausgegraut, bis das Gerät wieder online ist.

---

## Danach

Die App merkt sich deine Anmeldung; du musst dich nicht bei jedem Start neu anmelden. Läuft die
Sitzung auf dem Server irgendwann ab, landest du wieder auf dem Anmeldebildschirm. Ist beim Start gerade kein Server
erreichbar, steht dort **„Sitzung nicht bestätigt"**: du bist weiterhin angemeldet, und sobald wieder
Netz da ist, geht es ohne Passwort weiter.

Hast du die **App-Sperre** eingeschaltet, fragt die App beim Start und nach fünf Minuten im
Hintergrund nach Fingerabdruck, Gesicht oder Gerätesperre (siehe [Einstellungen](Einstellungen)).

**Abmelden** geht unter [Einstellungen](Einstellungen) → **„Abmelden"**. Die App fragt vorher nach,
denn danach ist der gespeicherte Anmelde-Schlüssel vom Gerät gelöscht und die nächste Anmeldung
läuft wieder über das Formular im Browser.

---

Klappt die Anmeldung nicht: [Fehlerbehebung → Anmeldung](Fehlerbehebung#anmeldung).
