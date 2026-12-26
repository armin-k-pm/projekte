# Ein Tourenplaner für Fahrzeugüberführer

| | |
|---|---|
| **Rolle** | Projektleitung und Produktverantwortung, eigenes Projekt |
| **Zeitraum** | seit 12/2026, Testphase, nicht am Markt |
| **Umfang** | 245 automatisierte Tests in Version 3.33 |

**Kurz gefasst:** Ein Prototyp, der Fahrern hilft, unter Zeitdruck die bessere Tour zu wählen. Das Projekt zeigt ein nachvollziehbares Rechenmodell und eine Verkaufsentscheidung, die an ein Testergebnis gebunden ist.

## Ausgangslage

Selbstständige Fahrer bringen Autos von einer Stadt in die andere und suchen sich ihre Aufträge selbst. Ob sich eine zweite Fahrt am selben Tag lohnt, hängt von Bahnverbindungen, Fristen, Gebühren und Wartezeiten ab. Diese Rechnung machen viele im Kopf und unter Zeitdruck.

## Meine Aufgabe

Produktidee, Anforderungen an die Tourenlogik, Kostenmodell und Abnahme jeder Version. Außerdem habe ich geprüft, unter welchen Lizenzen Fahrplan- und Kartendaten genutzt werden dürfen.

## Ablauf

| Schritt | Inhalt | Stand |
|---|---|---|
| 1. Rechenmodell | Gebühren, Versicherung, Ticket, Wartezeit, Rückweg | fertig |
| 2. Touren vergleichen | Einzelfahrt oder Rundtour im gewünschten Zeitfenster | fertig |
| 3. Verspätung durchspielen | Ab wann platzt die zweite Fahrt, und was ist dann Plan B? | fertig |
| 4. Test mit Fahrern | mehrere Wochen im Alltag | nächster Schritt |
| 5. Entscheidung über den Verkauf | nur bei gutem Testergebnis | offen |

```mermaid
flowchart LR
  A["Aufträge des Tages"] --> B["Fristen und Bahnverbindungen prüfen"] --> C["Einzelfahrten und Rundtouren rechnen"] --> D["Verspätung durchspielen"] --> E["Zwei Empfehlungen"] --> F["Fahrer entscheidet"]
```

## Entscheidungen

**Aufträge automatisch annehmen?** Nein. Das Werkzeug liest und empfiehlt, der Fahrer klickt selbst. Das senkt rechtliche Risiken, und die Entscheidung bleibt beim Fahrer.

**Wie viel zeigt die Hauptansicht?** Zwei Empfehlungen. Alles andere liegt in einem eigenen Bereich für Fortgeschrittene.

## Risiken

| Risiko | Umgang |
|---|---|
| Zug fällt aus, zweite Fahrt platzt | Verspätung wird vorher durchgespielt |
| Fahrer nutzen das Werkzeug im Alltag nicht | Test vor der Entscheidung über den Verkauf |
| Nutzungsbedingungen anderer Plattformen | nur lesen, nichts automatisch auslösen |

## Arbeitsdokument: Einzelfahrt oder Rundtour?

*Beispiel mit erfundenen Zahlen, vor Steuern.*

| | Einzelfahrt | Rundtour |
|---|---|---|
| Vergütung | 140 € | 230 € |
| Gebühren und Versicherung | 20 € | 35 € |
| Bahnticket | 30 € | 15 € |
| **Ertrag** | **90 €** | **180 €** |
| Zeit von Tür zu Tür | 6 Stunden | 9 Stunden |
| **Ertrag pro Stunde** | **15 €** | **20 €** |
| Risiko bei Verspätung | gering | zweite Fahrt kann ausfallen |

Die Rundtour ist hier besser, solange die zweite Fahrt sicher erreicht wird. Deshalb zeigt das Werkzeug immer auch, ab welcher Verspätung sie ausfällt.

## Ein Stück Code: der Rückweg zählt mit

Ein Auftrag kann gut bezahlt aussehen und trotzdem schlecht sein, wenn der unbezahlte Heimweg lang ist. *Vereinfacht, mit erfundenen Zahlen.*

```js
// net: Ertrag nach Kosten in Euro, Zeiten in Minuten
function hourlyRate({ net, driveMin, homeMin }) {
  return {
    withoutReturn: (net * 60) / driveMin,
    withReturn: (net * 60) / (driveMin + homeMin),
  };
}

hourlyRate({ net: 90, driveMin: 180, homeMin: 180 });
// { withoutReturn: 30, withReturn: 15 }
```

## Bevor über den Verkauf entschieden wird

| Frage an den Test | Woran ich es erkenne |
|---|---|
| Nutzen die Fahrer das Werkzeug freiwillig weiter? | Nutzung nach den ersten Wochen |
| Stimmen die berechneten Zeiten und Kosten? | Vergleich mit dem tatsächlichen Tag |
| Hilft es bei der Auswahl? | Rückmeldung der Fahrer zu einzelnen Tagen |
| Ist der Betrieb rechtlich geklärt? | Prüfung der Nutzungsbedingungen und Datenlizenzen |

## Ergebnis

Es gibt einen getesteten Prototyp. Verkauft ist noch nichts, und ob es dazu kommt, entscheidet der Test mit Fahrern.

## Was ich gelernt habe

- Zwei gute Vorschläge helfen unter Zeitdruck mehr als eine lange Liste.
- Eine offene Verkaufsentscheidung gehört mit in den Plan, samt der Bedingung, an der sie hängt.

[Zurück zur Übersicht](README.md) · Nächstes Projekt: [Partnerangebote automatisch einbinden](10-partnerangebote.md)
