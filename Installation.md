# Installation

> **Die App wird eingestellt (17.10.2026) — installiere sie nicht mehr neu.** Eine frische
> Installation lohnt sich nicht: die Schnittstelle zum Server wird abgeschaltet, danach kann die App
> nichts mehr laden. Lege das Basetool stattdessen als
> **[Web-App](https://github.com/krt-profit/basetool/wiki/Web-App-installieren)** auf den
> Startbildschirm. Diese Seite bleibt für alle stehen, die die App schon haben.

Die App gibt es **nicht im Play Store**. Sie wird über GitHub veröffentlicht, und der bequemste Weg
ist **Obtainium** — eine kleine App, die Updates von GitHub holt, so wie ein Store es täte.

---

## Voraussetzungen

- **Android 12 oder neuer.** Auf älteren Geräten lässt sich die App nicht installieren; dort nutzt
  du das Basetool im Browser.
- **Eine eingerichtete Bildschirmsperre** (PIN, Muster oder Passwort). Die App legt deine Anmeldung
  verschlüsselt unter einem Schlüssel des Geräts ab, und den gibt Android nur bei gesicherter
  Bildschirmsperre heraus. Ohne Sperre bricht die Anmeldung mit einem Hinweis ab.
- Ein **Browser** auf dem Gerät — die Anmeldung läuft darüber (siehe [Anmelden](Anmelden)).
- Handy oder Tablet. Auf dem Tablet stehen Listen und Details nebeneinander.

---

## Mit Obtainium (empfohlen)

1. Obtainium installieren: <https://github.com/ImranR98/Obtainium/releases> (die Datei
   `app-release.apk`).
2. In Obtainium **„App hinzufügen"** und diese Adresse eintragen:

   ```
   https://github.com/krt-profit/basetool-android
   ```

3. Installieren. Obtainium meldet sich künftig von selbst, wenn eine neue Version da ist.

## Ohne Obtainium

Auf <https://github.com/krt-profit/basetool-android/releases> bei der neuesten Version die Datei
**`basetool-v<version>.apk`** (z. B. `basetool-v0.3.0.apk`) herunterladen und öffnen. Updates musst
du dann selbst holen — siehe [Updates](Updates).

Releases nach 0.3.0 bringen neben der APK zusätzlich eine Stückliste mit
(`basetool-android-sbom.spdx.json`). Die brauchst du nicht zum Installieren; sie listet nur, welche
Bibliotheken in der App stecken.

---

## Was Android dich fragen wird

**„Installation aus unbekannten Quellen"** — das ist normal und heißt nur, dass die Datei nicht aus
dem Play Store kommt. Android fragt einmal, ob Obtainium (bzw. dein Browser oder Dateimanager) Apps
installieren darf. Ob die Datei wirklich von uns ist, kannst du prüfen:
[Ist das die echte App?](Echtheit-pruefen)

**Play Protect** kann bei einer App außerhalb des Stores nachfragen oder einen Scan anbieten. Auch
das ist kein Befund, sondern die übliche Rückfrage bei Apps, die Google nicht selbst verteilt.

**Benachrichtigungen** (Android 13 und neuer) — die App fragt **einmal** nach der Erlaubnis, und zwar
erst nach der Anmeldung. Du kannst ablehnen; dann fehlen nur die Hinweise in der Statusleiste, der
Posteingang in der App funktioniert trotzdem (siehe [Benachrichtigungen](Benachrichtigungen)).

Weitere Berechtigungen verlangt die App nicht — keinen Speicher, keinen Standort, keine Kamera. Die
vollständige Liste steht unter [Datenschutz](Datenschutz).

---

*Weiter:* [Ist das die echte App?](Echtheit-pruefen) · [Anmelden](Anmelden)
