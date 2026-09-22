# Datenschutz

Die vollständige Datenschutzerklärung erreichst du in der App unter **Einstellungen →
Datenschutzerklärung** und im Browser unter <https://profit-base.online/privacy>. Was das Basetool
über dich speichert und welche Rechte du hast, steht unter
[Meine Daten und Datenschutz](https://github.com/krt-profit/basetool/wiki/Meine-Daten-und-Datenschutz).
Diese Seite sagt, was **die App** auf deinem Gerät tut.

---

## Keine Analyse, keine Werbung, kein Tracking

Die App enthält **keine** Analyse-, Werbe- oder Tracking-Bausteine, kein Firebase und keinen
automatischen Absturzbericht. Sie spricht nur mit dem Basetool selbst (`profit-base.online` und
`api.profit-base.online`) — und sonst mit niemandem. Deshalb gibt es auch keinen Cookie- oder
Einwilligungs-Dialog.

Stürzt die App ab, erfährt davon niemand, solange du es nicht meldest. Ein Screenshot hilft dabei —
siehe [Einstellungen → Screenshots erlauben](Einstellungen#app).

---

## Was auf dem Gerät liegt

| Was | Wozu |
|---|---|
| Dein **Anmelde-Schlüssel**, verschlüsselt mit einem Schlüssel des Geräts, den niemand auslesen kann | damit du dich nicht bei jedem Start neu anmelden musst |
| Die gewählte **Org-Einheit** | damit die App nach einem Neustart dieselbe Einheit zeigt |
| Deine **App-Einstellungen**: Sprache, App-Sperre, Screenshots | — |
| Ein **Kontoauszug** oder **3-Monats-Bericht**, den du selbst abgerufen hast | nur kurz, um ihn an die App deiner Wahl weiterzugeben; keine andere App kann ihn lesen |

Inhalte wie Einsätze, Lager oder Bank speichert die App **nicht** — sie hält sie nur, solange sie
läuft.

**Nichts davon wird gesichert oder übertragen:** die Android-Datensicherung ist für die App
abgeschaltet, auch beim Umzug auf ein neues Handy geht nichts mit. Auf einem neuen Gerät meldest du
dich einfach neu an.

**Abmelden** löscht den Anmelde-Schlüssel samt dem Geräte-Schlüssel, der ihn entschlüsselt, und
beendet die Sitzung auch auf dem Server.

---

## Berechtigungen

| Berechtigung | Wozu | Fragt Android nach? |
|---|---|---|
| Internet | mit dem Basetool sprechen | nein |
| Netzwerkstatus | erkennen, ob überhaupt Netz da ist — dann sperrt die App das Speichern, statt ins Leere zu senden | nein |
| Benachrichtigungen | Hinweise in der Statusleiste, solange die App offen ist ([Benachrichtigungen](Benachrichtigungen)) | ja, ab Android 13, einmal |
| Biometrie | die optionale App-Sperre | nein |

**Keine** Berechtigung für Speicher, Standort, Kamera, Mikrofon oder Kontakte.

---

## Auf dem Sperrbildschirm

Hinweise der App zeigen auf dem Sperrbildschirm nie mehr als *„Neue Benachrichtigung"*. Die
App-Sperre zeigt keinerlei Daten, auch keine Zähler. Und solange „Screenshots erlauben" aus ist,
bleibt auch die Vorschau in der App-Übersicht leer.

---

*Siehe auch:* [Einstellungen](Einstellungen) · [Anmelden](Anmelden)
