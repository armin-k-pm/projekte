# Ein Analysewerkzeug für Amazon-Verkäufer

| | |
|---|---|
| **Rolle** | Projektleitung und Produktverantwortung, eigenes Projekt |
| **Zeitraum** | seit 08/2026, im Einsatz für private Kunden, nicht öffentlich |
| **Umfang** | Version 5.0.0, über 300 automatisierte Tests |

**Kurz gefasst:** Ein Werkzeug, das nur mit nachprüfbaren Zahlen arbeitet. Das Projekt zeigt, wie aus Fragen des Tagesgeschäfts Kennzahlen, Regeln und Abnahmetests werden.

## Ausgangslage

Viele Recherche-Werkzeuge verkaufen geschätzte Umsätze und Suchvolumen. Im Alltag sind andere Fragen wichtiger: Welche Suchbegriffe kosten nur Geld? Lohnt sich ein Produkt nach allen Gebühren? Welche Erstattungen sind noch offen? Die Antworten stecken in den Berichten des Verkäufers.

## Meine Aufgabe

Ich habe festgelegt, welche Fragen das Werkzeug beantwortet und welche nicht. Die Rechenregeln, die Abnahme jeder Version und die Anpassung an das Konto des jeweiligen Kunden lagen ebenfalls bei mir.

## Umfang

| Baustein | Frage, die er beantwortet | Datenquelle |
|---|---|---|
| Werbung | Welche Suchbegriffe kosten nur Geld? | Werbebericht des Verkäufers |
| Produktprüfung | Was bleibt nach Gebühren, Versand und Lager übrig? | geöffnete Produktseite, Gebührentabelle |
| Produktseite | Welche Aussagen oder fehlenden Angaben sind riskant? | Text der Produktseite |
| Erstattungen | Welche Fälle sind noch offen, und bis wann? | Lager- und Retourenberichte |

## Ablauf

| Schritt | Inhalt | Prüfung |
|---|---|---|
| 1. Fragen sammeln | Entscheidungen aus dem Tagesgeschäft | Lässt sich die Frage mit eigenen Berichten beantworten? |
| 2. Kennzahlen definieren | jede Zahl mit Quelle und Rechenweg | Ist zu jeder Zahl die Quelle angegeben? |
| 3. Module bauen | Werbung, Gebühren, Produktseiten, Erstattungen | automatisierte Tests mit Beispieldaten |
| 4. Beim Kunden einrichten | Anpassung an Konto und Sortiment | Abnahme vor der Nutzung |

```mermaid
flowchart TD
  A["Verkäufer lädt Bericht"] --> B["Prüfung der Datei"] --> C{"Alle Angaben da?"}
  C -- nein --> D["Lücke anzeigen"]
  C -- ja --> E["Berechnung im Browser"] --> F["Empfehlung mit Rechenweg"] --> G["Verkäufer entscheidet"]
```

## Entscheidungen

**Schätzen oder Lücken zeigen?** Lücken zeigen. Jede Zahl stammt aus einem Bericht oder von der geöffneten Seite. Fehlt sie, steht das da.

**Wo werden Daten verarbeitet?** Nur im Browser des Verkäufers. Berichte verlassen den Rechner nicht.

**Darf das Werkzeug selbst etwas ändern?** Nein, es liest nur. Die Entscheidung trifft der Verkäufer.

## Risiken

| Risiko | Umgang |
|---|---|
| Exportdateien ändern ihr Format | Prüfung beim Einlesen, Unklares wird als unbekannt angezeigt |
| Zufall wird für ein Muster gehalten | Mindestzahl an Klicks vor jeder Empfehlung |
| Hinweise werden als Rechtsberatung verstanden | klar als Vorprüfung gekennzeichnet |

## Ein Stück Code: ab wann ist ein Suchbegriff wirklich schlecht?

Zehn Klicks ohne Bestellung können Pech sein. Die Funktion rechnet aus, wie viele Klicks es braucht, bis Zufall mit weniger als fünf Prozent Wahrscheinlichkeit die Erklärung ist. *Gekürzt.*

```js
// p: übliche Bestellrate der Anzeigengruppe, zum Beispiel 0.1 für 10 Prozent
function clicksNeeded(p, alpha = 0.05, minimum = 10) {
  if (!(p > 0 && p < 1)) return null; // ohne Vergleichswert kein Urteil
  return Math.max(minimum, Math.ceil(Math.log(alpha) / Math.log(1 - p)));
}

clicksNeeded(0.1); // 29
clicksNeeded(0.4); // 10
```

Bei einer Bestellrate von zehn Prozent wird also erst nach 29 Klicks ohne Bestellung empfohlen, den Begriff auszuschließen.

## Arbeitsdokument: Abnahme der Funktion

*Beispiele zur Regel oben.*

| Eingabe | Erwartet | Warum |
|---|---|---|
| übliche Bestellrate 10 %, 12 Klicks, keine Bestellung | keine Empfehlung | kann noch Zufall sein |
| übliche Bestellrate 10 %, 29 Klicks, keine Bestellung | ausschließen | Zufall ist unwahrscheinlich |
| Bestellrate unbekannt | keine Empfehlung, Hinweis auf die Lücke | ohne Vergleichswert kein Urteil |

## Ergebnis

Version 5.0.0 ist bei privaten Kunden im Einsatz. Die direkte Anbindung an die Amazon-Schnittstellen ist gebaut, aber noch nicht an einem echten Konto getestet. Zahlen von Kunden veröffentliche ich nicht.

## Was ich gelernt habe

- Eine Kennzahl wird erst genutzt, wenn Quelle und Rechenweg sichtbar sind.
- Es hilft, früh aufzuschreiben, was ein Produkt nicht tut.

[Zurück zur Übersicht](README.md) · Nächstes Projekt: [Ein Tourenplaner für Fahrzeugüberführer](09-tourenplaner.md)
