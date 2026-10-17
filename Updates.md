# Updates

> **Es kommen keine neuen Versionen mehr (17.10.2026).** 0.6.1 ist die letzte; Obtainium wird dir
> nichts mehr anbieten. Zeigt die App nach einer Server-Umstellung **„Update erforderlich"**, führt
> „Zur Download-Seite" zu genau der Version, die du schon hast — dann ist für diese App Schluss.
> Weiter geht es mit der
> **[Web-App](https://github.com/krt-profit/basetool/wiki/Web-App-installieren)** auf dem
> Startbildschirm; deine Daten liegen ohnehin auf dem Server und sind alle da.

Neue Versionen erscheinen auf der
[Releases-Seite](https://github.com/krt-profit/basetool-android/releases). Die App selbst lädt
**nichts** nach und fragt nicht bei GitHub nach — das übernimmt Obtainium, oder du holst die Datei
von Hand.

---

## Mit Obtainium

Obtainium prüft regelmäßig selbst und meldet sich, wenn eine neue Version da ist. Ein Tipp auf
„Aktualisieren" lädt und installiert sie. Deine Anmeldung und deine Einstellungen bleiben dabei
erhalten.

## Ohne Obtainium

Die neueste `basetool-v<version>.apk` von der Releases-Seite herunterladen und öffnen — sie
installiert sich **über** die vorhandene App. Nicht vorher deinstallieren: das löscht deine
Anmeldung und deine App-Sperre mit.

Welche Version du hast, steht ganz unten in den [Einstellungen](Einstellungen), z. B.
„v0.3.0 (15) · API v…".

---

## „Update erforderlich"

Der Server kann eine Mindestversion vorgeben. Ist deine Version älter, zeigt die App beim Start
**„Update erforderlich"** statt eines unverständlichen Fehlers — auch dann, wenn die Anmeldung gar
nicht mehr klappen würde. **„Zur Download-Seite"** öffnet die neueste Version auf GitHub. Deine
gespeicherten Daten bleiben erhalten.

Ab Version 0.5.0 prüft die App das nicht nur beim Start: auch wenn du zur App zurückkehrst
oder der Server einen Aufruf nicht mehr kennt, fragt sie nach — höchstens einmal pro Minute. Nach
einer Server-Umstellung erscheint „Update erforderlich" dann sofort, statt dass einzelne Bildschirme
„Signal Lost" zeigen. Ohne Netz läuft die App weiter wie zuvor.

> **Pflicht-Update am 14.09.2026: Version 0.3.0.** Die Anmeldung des Basetools ist auf eine neue
> Adresse umgezogen (`profit-base.online/auth` statt eines eigenen Hostnamens). Ältere Versionen
> suchen die alte Adresse, die es nicht mehr gibt, und können sich **gar nicht mehr anmelden**.
> Einen Übergangsweg gibt es bewusst nicht: auf 0.3.0 oder neuer aktualisieren und einmal neu
> anmelden.

---

## Wenn Android das Update verweigert

Android installiert ein Update nur, wenn es mit **demselben Schlüssel** signiert ist wie die
installierte App. Meldet Android, dass die App nicht installiert werden kann, oder startet sie nach
einem Update nicht mehr: **nicht deinstallieren, sondern fragen.** Eine Datei mit fremdem Schlüssel
stammt nicht von uns — prüfe sie wie unter [Ist das die echte App?](Echtheit-pruefen) beschrieben.
Ein echter Schlüsselwechsel würde vorher angekündigt.

---

*Siehe auch:* [Installation](Installation) · [Fehlerbehebung](Fehlerbehebung)
