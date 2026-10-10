# Benachrichtigungen

Welche Ereignisse eine Benachrichtigung auslösen und wie du sie im Browser einstellst, steht unter
[Benachrichtigungen](https://github.com/krt-profit/basetool/wiki/Benachrichtigungen) im
Basetool-Handbuch. Hier geht es darum, wie die **App** sie zeigt.

---

## Posteingang und Glocke

Die **Glocke** oben rechts zeigt die Zahl deiner ungelesenen Benachrichtigungen; ein Tipp öffnet den
**Posteingang**. Er beginnt mit der neuesten Nachricht, Ungelesenes ist deutlich abgesetzt, und am
Ende der Liste lädst du ältere nach.

- **Einzeln:** nach rechts oder links wischen, oder die Knöpfe in der Zeile — *Als gelesen
  markieren* bzw. *Löschen*. Ein Löschen lässt sich fünf Sekunden lang rückgängig machen.
- **Alle auf einmal:** oben **„Alle als gelesen markieren"** und **„Gelesene löschen"**.
- Ein Tipp auf eine Benachrichtigung öffnet den passenden Bildschirm, etwa den Auftrag oder den
  Einsatz, um den es geht.

Die **Übersicht** zeigt zusätzlich die zwei neuesten ungelesenen Benachrichtigungen. Das ist nur
eine Vorschau: nichts davon wird dort als gelesen markiert.

---

## Welche Arten du erhältst

*Neu mit dem nächsten Update nach 0.5.0.* Unter [Einstellungen](Einstellungen#benachrichtigungen)
schaltest du einzelne **Arten** von Benachrichtigungen ab, zum Beispiel die zu neuen Aufträgen. Eine
abbestellte Art kommt weder in den Posteingang noch als Hinweis in die Statusleiste; was du schon
bekommen hast, bleibt. Wenige Arten — gesetzliche Fristen und Sicherheitshinweise — lassen sich nicht
abbestellen.

---

## Hinweise in der Statusleiste — nur, solange die App offen ist

Die App kann dir Hinweise in die Statusleiste legen, zum Beispiel *„Neuer Auftrag #9 für IRI"*. Das
funktioniert **nur, solange die App im Vordergrund ist**. Wechselst du in eine andere App, sperrst
du das Handy oder schließt du die App, hört sie auf, beim Server nachzufragen — dann kommt auch kein
Hinweis mehr. Glocke und Posteingang holen alles nach, sobald du die App wieder öffnest.

Das ist Absicht: Es gibt **keinen Push-Dienst**. Ein Push bei geschlossener App hieße, deine
Benachrichtigungen über Google laufen zu lassen, und das tut diese App nicht. Und eine offene
Verbindung im Hintergrund würde nur Akku kosten.

*Neu mit dem nächsten Update nach 0.3.1:* Jede Benachrichtigung trägt ihren eigenen Text — auch
ein Löschantrag und seine Ablehnung, eine **neu verbundene Anwendung** (warst du das nicht, trenne
sie unter [Einstellungen](Einstellungen) → „Verbundene Anwendungen") und die Rücknahme ihrer
Änderungen durch die Administration. Bisher standen diese vier nur als „Neue Benachrichtigung" da.

**Auf dem Sperrbildschirm** steht nie mehr als *„Neue Benachrichtigung"* — kein Inhalt, keine
Beträge, keine Namen.

### Erlaubnis und Kategorien

- Auf **Android 13 und neuer** fragt die App **einmal** nach der Erlaubnis, Benachrichtigungen zu
  zeigen — nach der Anmeldung, nicht vorher. Hast du abgelehnt, schaltest du sie in den
  Android-Einstellungen der App wieder ein (*Einstellungen → Apps → Profit Basetool →
  Benachrichtigungen*).
- Dort kannst du auch **einzelne Kategorien** stummschalten:
  **Einsätze & Check-In**, **Aufträge & Zuweisungen**, **Materialbörse**, **Bank & Auszahlungen**,
  **System & Ankündigungen**.

---

*Siehe auch:* [Bedienung](Bedienung) · [Fehlerbehebung](Fehlerbehebung#benachrichtigungen)
