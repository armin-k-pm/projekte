# Eine Alltagsplattform für Zugewanderte in Deutschland

| | |
|---|---|
| **Rolle** | Projektleitung und Produktverantwortung, eigenes Projekt |
| **Zeitraum** | seit 06/2026, live |
| **Umfang** | 84 Seiten und 55 Werkzeuge (Stand 06/2026), 9 Sprachen |

**Kurz gefasst:** Eine Plattform mit vielen Werkzeugen, die schnell gewachsen ist und danach abgesichert werden musste. Das Projekt zeigt Priorisierung, Anforderungen, Freigabewege und den Umgang mit rechtlichen Grenzen.

## Ausgangslage

Wer neu in Deutschland ist, muss vieles gleichzeitig lösen: Arbeit, Wohnung, Steuern, Behördenbriefe. Die Informationen sind verstreut und meist nur auf Deutsch. Die Plattform bündelt sie mit Rechnern, Prüfhilfen und Vorlagen.

## Meine Aufgabe

Ich habe entschieden, welche Werkzeuge gebaut werden, Anforderungen und Abnahmekriterien geschrieben und jede Stufe auf der Testumgebung geprüft. Das Programmieren gehörte nicht zu meiner Rolle. Verantwortlich war ich für Reihenfolge, Qualität und Freigabe.

## Umfang nach Bereichen

*Auswahl, Stand 06/2026.*

| Bereich | Beispiele | Status |
|---|---|---|
| Karriere | Jobsuche, Lebenslauf, Übersicht der Bewerbungen, Gehaltsrechner | aktiv |
| Geld und Recht | Steuererklärung, Rente, Leistungs-Check, Hilfe bei Behördenbriefen | aktiv |
| Wohnen | Mietprüfung, Prüfung von Mietverträgen, kaufen oder mieten | aktiv |
| Mobilität | Tanken, Laden, Parken | aktiv |
| Einkauf | Preisverlauf, Vergleich von Warenkörben | nur intern |
| Partnerangebote | [Gutscheine und Aktionen](10-partnerangebote.md) | aktiv |

## Ablauf

| Phase | Inhalt | Ergebnis |
|---|---|---|
| 1. Erste Version | tägliche Preisdaten, Schnittstelle, Website | lauffähige Plattform mit wenigen Funktionen |
| 2. Ausbau | Karriere, Geld und Recht, Wohnen, Mobilität | 55 Werkzeuge, jedes mit Kategorie und Status |
| 3. Prüfung ohne Eingriffe | Ist-Zustand aufnehmen, Risiken bewerten | Risikoliste mit Prioritäten |
| 4. Absicherung | Zugänge, Backups, Freigabeweg, Löschfunktion nach DSGVO | dokumentierte Regeln für Betrieb und Änderungen |
| 5. Finanzierung | Partnerangebote und Abo | beides live |

So kommt eine Änderung auf die Live-Seite:

```mermaid
flowchart LR
  A["Anforderung mit Abnahmekriterien"] --> B["Umsetzung"] --> C["Testumgebung"] --> D{"Abnahme bestanden?"}
  D -- nein --> B
  D -- ja --> E["Backup und Rückweg geprüft"] --> F["Freigabe"] --> G["Live"]
```

## Entscheidungen

**Reichweite oder rechtliche Klarheit?** Einen Bereich mit Preisvergleichen habe ich öffentlich abgeschaltet, weil die Rechtslage der Daten nicht eindeutig war. Der Schalter lässt sich zurücknehmen.

**Was bleibt kostenlos?** Erinnerungen an wichtige Fristen. Funktionen, die bei jeder Nutzung Kosten verursachen, gehören ins Abo.

**Woher kommen Beträge?** Nur aus amtlichen Quellen. Bei einer Prüfung von 14 Leistungen waren drei Werte falsch und wurden korrigiert.

## Arbeitsdokument: Auszug aus der Risikoliste

*Stand der Prüfung in Phase 3, vor der Absicherung.*

| Risiko | Stufe | Maßnahme |
|---|---|---|
| Keine Freigabe vor Änderungen am Live-System | hoch | Freigabeweg und Checkliste festlegen |
| Testumgebung öffentlich auffindbar | hoch | Zugang schützen, Suchmaschinen ausschließen |
| Keine automatischen Backups | mittel | tägliches Backup mit Probe-Wiederherstellung |
| Test- und Live-System laufen auseinander | mittel | Umgebungen angleichen, neue Funktionen über Schalter |

## Beispiel: eine Anforderung mit Abnahmekriterien

*Vereinfacht.*

**Anforderung:** Nutzer können an die Frist aus einem Behördenbrief erinnert werden.

| Nr. | Abgenommen, wenn |
|---|---|
| 1 | der Nutzer das Datum sieht und bestätigt, bevor die Erinnerung gespeichert wird |
| 2 | die Funktion ohne Abo nutzbar ist |
| 3 | die Seite darauf hinweist, dass sie keine Rechtsberatung ist |
| 4 | der Nutzer Brief und Erinnerung vollständig löschen kann |

## Ein Stück Code: auffällige Importe nur markieren

Fällt die Zahl der Produkte nach einem Import um mehr als 20 Prozent, wird nichts gelöscht. Der Lauf wird markiert, und ein Mensch schaut nach. *Gekürzt und umgeschrieben.*

```js
const DROP_LIMIT = 0.2;

function checkImport({ status, before, after }) {
  if (status === "failed") return { alert: "failed", needsReview: true };
  const drop = before > 0 ? (before - after) / before : 0;
  if (drop > DROP_LIMIT) return { alert: "critical_drop", needsReview: true };
  return { alert: null, needsReview: false };
}
```

Die Anforderung dahinter lautete: „Kein Import darf Daten löschen. Auffälligkeiten werden gemeldet.“ Aus so einem Satz lässt sich ein Test schreiben.

## Ergebnis

Die Plattform ist live. Regeln für Sicherheit, Datenschutz und Änderungen sind dokumentiert. Zu Nutzern und Umsatz mache ich keine Angaben.

## Was ich gelernt habe

- Je schneller umgesetzt wird, desto wichtiger werden klare Anforderungen, Grenzen und Abnahme.
- Erst prüfen, dann ändern. Die Bestandsaufnahme ohne Eingriffe hat die größten Risiken gezeigt.
- Zu viele Funktionen ohne gemeinsame Datenbasis sind selbst ein Risiko.

[Zurück zur Übersicht](README.md) · Nächstes Projekt: [Eine Sprachlern-App mit Filmen und Untertiteln](07-sprachlern-app.md)
