# Bereiche

Was die App in jedem Bereich kann. Was ein Bereich fachlich bedeutet und wer darin was darf, steht
jeweils auf der verlinkten Seite im
[Handbuch des Basetools](https://github.com/krt-profit/basetool/wiki) — die Regeln sind in App und
Browser dieselben. Wo deine Rolle etwas nicht erlaubt, steht der Knopf mit Schloss da und sagt dir,
was fehlt (siehe [Bedienung](Bedienung#gesperrte-knöpfe-sichtbar-aber-mit-schloss)).

---

## Übersicht

Begrüßung mit deiner Org-Einheit und dem Datum (mit Star-Citizen-Jahr), die **Ankündigung** der
Organisation (antippen klappt sie auf, „Als gelesen markieren" hakt sie ab), die **Einsätze der
nächsten sieben Tage** und die zwei neuesten **ungelesenen Benachrichtigungen**.

Die vier **Schnellaktionen** führen direkt in den passenden Bereich: *Check-In nächster Einsatz*,
*Einbuchen (Lager)*, *Auftrag erstellen*, *Börse: Angebot*.

## Einsätze

→ Handbuch: [Einsätze](https://github.com/krt-profit/basetool/wiki/Eins%C3%A4tze)

- **Liste** nach Tagen gruppiert („Heute", „Morgen" …), mit Suche, Status- und Zeitraumfilter und
  „Vergangene" zum Ein- und Ausblenden.
- **Detail** mit den Reitern *Briefing, Teilnehmer, Einheiten, Ablauf, Ziele, Frequenzen, Finanzen*
  und — für die Einsatzleitung — *Verwaltung*. Eine Frequenz kopierst du mit einem Tipp.
- **Anmelden:** Ein Blatt fragt nach der Auszahlung (an dich oder an die Org-Kasse) und optional
  nach deiner **Wunschfunktion** an Bord. Beides änderst du später im **⋮** deiner eigenen Zeile im
  Reiter *Teilnehmer*. Abmelden geht ebenso.
- **Ein- und Auschecken**, sobald der Einsatz gestartet ist.
- **Finanzen:** Einnahmen und Ausgaben buchen; eigene Buchungen ändern und löschen.
- **Für die Einsatzleitung:** Mitglieder über die Personensuche als Teilnehmer eintragen,
  Teilnehmer ein- und auschecken, Anteil und Funktion an Bord setzen,
  Einheiten, Crew und Frequenzen pflegen, Ablauf und Ziele bearbeiten, und im Reiter *Verwaltung*
  Titel, Beschreibung, Treffpunkt, Zeiten, Sichtbarkeit, Leitung und Manager ändern, den Einsatz
  einer Operation zuordnen, ihn **starten** und **beenden**.

**Neue Einsätze anlegen** geht nur im Browser.

## Operationen

→ Handbuch: [Operationen](https://github.com/krt-profit/basetool/wiki/Operationen)

Erreichbar in **Einsätze** über den Umschalter „Einsätze / Operationen". Liste mit laufenden und
abgeschlossenen Operationen, Suche und Statusfilter; im Detail das Finanz-Ergebnis, das Ergebnis je
Einsatz, alle Auszahlungen und **dein Anteil**. Operationen lassen sich anlegen und bearbeiten
(Name, Beschreibung, Status); die Einsatzleitung bestätigt dort Auszahlungen. Einen Einsatz ordnest
du über den Einsatz selbst einer Operation zu.

## Aufträge

→ Handbuch: [Warenaufträge](https://github.com/krt-profit/basetool/wiki/Warenauftraege)

- **Liste** mit Statusfilter, Alter in Tagen und aufklappbarem Materialbedarf; **„+"** legt einen
  Material- oder Item-Auftrag an. Über das Menü erreichst du den **Materialbedarf**.
- **Detail** mit den Reitern *Positionen, Zuständig, Übergaben* und — bei Aufträgen eines
  Spezialkommandos — *Zusagen*.
- **„Übernehmen" / „Abmelden"** mit eigener Notiz, **Zusagen** für deine Staffel abgeben, ändern
  und zurückziehen.
- **Als Logistiker:** den ganzen Auftrag bearbeiten, Status ändern (mit Rückfrage — ein
  abschließender Status lässt sich in der App nicht zurücknehmen), die Reihenfolge der Warteschlange
  ändern, **Übergaben** erfassen, die **Herstellung** eines Item-Auftrags buchen und die
  **Materialsammelübersicht** pflegen. Als Antragsteller änderst du Mengen und Kommentar.

## Lager

→ Handbuch: [Lager](https://github.com/krt-profit/basetool/wiki/Lager)

- Der Bestand als **Baum**: Material → Halter → einzelner Eintrag mit Ort, Qualität und Menge. Auf
  dem Tablet steht daneben eine Materialtabelle.
- **Einbuchen** (Material oder Item) und dabei direkt **Aufträgen oder Einsätzen zuordnen**.
- **Ausbuchen** als *Verwerfen, Umbuchen* oder *Verkaufen* — beim Verkaufen zeigt die App die
  Terminals mit ihrem Preis. Beim Umbuchen wählst du Nutzer, Ort und Org-Einheit.
- **Mehrere Einträge auf einmal:** lange drücken, weitere Zeilen antippen, dann *Umbuchen* oder
  *Ausbuchen* in der Leiste unten. Das geht nur mit **deinen eigenen** Einträgen — auch als
  Logistiker. Enthält die Auswahl einen fremden Eintrag, sind beide Knöpfe gesperrt und sagen
  warum; die Auswahl bleibt stehen. Fremde Einträge bearbeitest du einzeln.
- Das **Ziel-Symbol** an einem Eintrag ordnet ihn Aufträgen und Einsätzen zu; Einträge, die schon
  auf der Materialbörse liegen, sind gekennzeichnet.
- **Game-Items** (unter „Mehr") zeigt den Bestand nach Item statt nach Material.

### Mein Lager

*Neu mit dem nächsten Update nach 0.3.1.*

Oben im Lager wechselst du zwischen **„Org-Lager"** und **„Mein Lager"**. „Mein Lager" zeigt nur
deinen eigenen Bestand — persönlich und gemeinsam, Material und Items — im selben Baum.

- **Filter:** „Nur persönliche" / „Nur nicht-persönliche" und nach Ort. Das Filter-Symbol oben
  rechts klappt die Filterzeile ein; eingeklappt zählt es die aktiven Filter.
- Jeder Stapel zeigt seine **Einheit** — oder „Keine Einheit", etwa für Bestand, der aus einem
  anderen Tool kommt — und „Persönlich", wenn er dir allein gehört.
- Über das **⋮** an einem Eintrag:
  - **„Als persönlich"** / **„Ins gemeinsame Lager"** — ganz oder als Teilmenge. Beim Weg ins
    gemeinsame Lager wählst du die Einheit, in deren Lager er landet.
  - **„Einheit ändern"** — auf eine deiner Einheiten oder auf „Keine Einheit".
  - **„Zum Auftrag"** — öffnet die Materialsammelübersicht des Auftrags, dem der Eintrag zugeordnet
    ist. Dort markierst du ihn als geliefert.
- **Mehrere Einträge:** lange drücken, auswählen, dann in der Leiste unten *Ausbuchen*,
  *Umbuchen* oder über **⋮** *Einheit ändern*. Die App sagt danach, was umgebucht wurde und was
  übersprungen wurde — und warum.
- **Einbuchen als „Persönlich":** ein persönlicher Eintrag ist keinem Auftrag und keinem Einsatz
  zugeordnet; das Formular sagt dir, welche Zuordnungen dabei wegfallen.

### Gestohlene Ware

*Neu mit dem nächsten Update nach 0.3.1.*

Gestohlener Bestand trägt überall, wo die App Bestand zeigt, einen roten Hinweis **„Gestohlen"** —
im Lager, bei der Übergabe und Herstellung eines Auftrags und in der Materialbörse. Gestohlene und
reguläre Ware desselben Materials am selben Ort bilden **zwei Stapel**, weil gestohlene Ware an
regulären Terminals nicht verkäuflich ist.

- **Filter** in beiden Lagern: „Ohne gestohlene" / „Nur gestohlene".
- Sobald das Basetool es freischaltet: beim Einbuchen **„Gestohlen"** ankreuzen, und über das **⋮**
  eines Eintrags **„Als gestohlen markieren"** oder die Markierung **entfernen** — auch für eine
  Teilmenge, die dann ein eigener Eintrag wird, oder für eine Auswahl über die Leiste unten. Ist ein
  Teil davon auf der Materialbörse angeboten, lehnt das Basetool eine Teilung ab, die das Angebot
  unterschreiten würde, und nennt das Angebot.

## Hangar

→ Handbuch: [Hangar](https://github.com/krt-profit/basetool/wiki/Hangar)

Deine eigenen Schiffe anlegen, ändern und löschen; der zweite Reiter zeigt die Flotte der
Org-Einheit als Tabelle. Im **⋮**-Menü oben rechts: **Fleetview-Import** (JSON-Datei wählen oder
Text einfügen; erkannt werden CCU-Game-Fleetview, HangarXPLOR-Shiplist und Fleetyards-JSON),
**Home-Location setzen** für die ganze Flotte und **Hangar leeren**. Beide Sammelaktionen sagen vorher,
wie viele Schiffe betroffen sind.

*Neu mit dem nächsten Update nach 0.3.1:* Deine Schiffsliste aktualisiert sich von selbst, wenn du
im Browser etwas änderst oder ein verbundenes Tool Schiffe für dich schreibt — und was du in der App
änderst, sehen deine offenen Browser-Tabs sofort.

## Mein Inventar und Blueprints

→ Handbuch: [Persönliches Inventar](https://github.com/krt-profit/basetool/wiki/Persoenliches-Inventar)

Zwei Reiter:

- **Items** — deine persönlichen Bestände anlegen, ändern und löschen; mehrere auf einmal löschen
  per langem Druck. Nur du siehst diese Liste.
- **Blueprints** — was dir gehört, mit einem Chip, ob es baubar ist oder welches Material fehlt; ein
  Schalter rechnet die Raffinerie mit. Hinzufügen (auch mehrere auf einmal), Notiz ändern,
  entfernen, und **„Blueprints importieren"**: die JSON-Datei aus dem
  [SC Extractor](https://github.com/krt-profit/basetool-sc-extractor/wiki) einlesen, mit Vorschau
  vor dem Übernehmen. *Neu mit dem nächsten Update nach 0.3.1:* die Liste aktualisiert sich von
  selbst, auch wenn ein verbundenes Tool Blueprints für dich einträgt. Das Detail eines Blueprints
  (auf dem Tablet rechts, auf dem Handy beim Antippen) nennt außerdem seine **Herkunft** — etwa
  „Herkunft: Spiel-Log über versekit" oder „Herkunft: Datei-Import". Ältere Einträge, für die keine
  Herkunft erfasst ist, zeigen keine Zeile.

**Blueprint-Verfügbarkeit** (unter „Mehr") zeigt org-weit, wer welchen Blueprint hat — mit der Rolle
Officer. → Handbuch:
[Blueprint-Verfügbarkeit](https://github.com/krt-profit/basetool/wiki/Blueprint-Verfuegbarkeit)

## Materialbörse

→ Handbuch: [Materialbörse](https://github.com/krt-profit/basetool/wiki/Materialboerse)

Angebote und Gesuche org-weit, für Material oder Items. **„Ich kann liefern"** melden und jederzeit
zurücknehmen; eigene Einträge bearbeiten und zurückziehen. Beim Angebot schlägt die App Einträge
aus deinem Lagerbestand vor. Die Übergabe selbst passiert wie im Browser außerhalb des Tools.

## Raffinerie

→ Handbuch: [Raffinerie](https://github.com/krt-profit/basetool/wiki/Raffinerie)

Die Aufträge **deiner Einheit**, jeder mit seinem Inhaber (deiner mit „(du)"), gefiltert über
*Aktiv · Alle · In Arbeit · Abholbereit · Eingelagert*. Die Restzeit läuft live mit. Aufträge
**anlegen, bearbeiten und löschen** (nur die eigenen) und fertige Aufträge **einlagern** — pro
Material mit korrigierbarer Menge, Notiz und optional als persönlicher Eintrag; als Logistiker auch
auf ein anderes Mitglied.

Den **Import aus dem SC Extractor** gibt es in der App bewusst nicht; der läuft über den Browser.

## Bank

→ Handbuch: [Kartellbank](https://github.com/krt-profit/basetool/wiki/Kartellbank)

- **Als Mitglied:** die Konten, die du sehen darfst, mit Verlauf; Buchungen im Reiter *Anträge*
  beantragen, den eigenen Antrag ändern oder zurückziehen. Bist du für ein Konto verantwortlich:
  Anträge freigeben, Kontoeinstellungen (Zielsaldo, wer das Konto sieht) und Freigabe-Limits.
  **Kontoauszug** und **3-Monats-Bericht** lassen sich abrufen und an eine App deiner Wahl
  weitergeben.
- **Für Bankmitarbeiter** schaltet der Umschalter **„Mitglied | Verwaltung"** die Verwaltungssicht
  frei: *Übersicht, Anträge* (bestätigen oder ablehnen), *Konten* (anlegen, umbenennen, schließen,
  Halter verwalten, direkt buchen, stornieren) und *Grants*.

Im Browser bleiben der Admin-Bereich der Bank und der KRT-Stufeneditor.

## Handel

→ Handbuch: [Materialien](https://github.com/krt-profit/basetool/wiki/Materialien)

Unter „Mehr": die **Material-Übersicht** mit Ein- und Verkaufspreisen, pro Material **Preise und
Terminals**, und im Menü die **Preis-Übersicht** (Material × Terminal) und die
**Profitberechnung** für eine volle Ladung eines Schiffs.

## Benachrichtigungen

Eigene Seite: [Benachrichtigungen](Benachrichtigungen).

---

## Was im Browser bleibt

- Die **[Administration](https://github.com/krt-profit/basetool/wiki/Administration)** — Rollen,
  Mitglieder, Kataloge, Systemeinstellungen. Das ist eine Entscheidung, keine Lücke.
- **Neue Einsätze anlegen.**
- Das **[Beförderungssystem](https://github.com/krt-profit/basetool/wiki/Befoerderungssystem)** —
  es ist in der App noch nicht freigegeben.
- Der Admin-Bereich der Bank und der KRT-Stufeneditor.
- Der **Raffinerie-Import** aus dem SC Extractor.
- Organigramm, Leitung und dein Profil.

---

*Siehe auch:* [Bedienung](Bedienung) · [Einstellungen](Einstellungen)
