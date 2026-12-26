# Eine Sprachlern-App mit Filmen und Untertiteln

| | |
|---|---|
| **Rolle** | Projektleitung und Produktverantwortung, eigenes Projekt |
| **Zeitraum** | seit 07/2026, live |
| **Umfang** | Browser-Erweiterung, Android-TV-App, Website in 9 Sprachen, Wörterbuch mit rund 81.000 Einträgen |

**Kurz gefasst:** Eine App, die auf fremden Plattformen funktionieren und trotzdem ihre Kosten decken muss. Das Projekt zeigt Plattformwahl, Preismodell und die Entscheidung, Funktionen bewusst wegzulassen.

## Ausgangslage

Viele Zugewanderte lernen Deutsch oder Englisch neben Beruf und Familie. Filme schauen sie ohnehin. Die App zeigt Untertitel in zwei Sprachen, erklärt Wörter beim Antippen und wiederholt sie später.

Drei Probleme mussten zusammen gelöst werden: Auf Fernsehern lassen sich fremde Streaming-Apps nicht erweitern. Jede automatische Übersetzung kostet Geld. Und ohne kostenlosen Einstieg probiert kaum jemand die App aus.

## Meine Aufgabe

Zielgruppe, Funktionsumfang, Preismodell und Plattformwahl lagen bei mir, ebenso Anforderungen und Abnahme. Das Programmieren gehörte nicht zu meiner Rolle. Dazu kamen Zahlungsabwicklung, Datenschutz und Rechtstexte.

## Ablauf

| Zeitpunkt | Inhalt | Prüffrage vor dem nächsten Schritt |
|---|---|---|
| 07/2026 | erste Versionen der Browser-Erweiterung | Welche Plattformen lassen sich überhaupt erweitern? |
| 10/2026 | Android-TV-App | Auf welchen Geräten ist das technisch möglich? |
| 11/2026 | Preismodell und Website | Deckt jedes Abo seine Kosten? |
| 12/2026 | Website in 9 Sprachen, Wörterbuch, Bezahlung | Sind Inhalte gekennzeichnet und Texte rechtlich vollständig? |

## Entscheidungen

**Eine App für jeden Fernseher?** Nein. Eine eigene App gibt es nur für Android TV. Bei anderen Geräten dient das Smartphone als zweiter Bildschirm. Sonst wäre für jedes TV-System eine Neuentwicklung nötig gewesen.

**Was darf automatisch laufen?** Die automatische Erklärung zu jeder Zeile ist für neue Nutzer ausgeschaltet. Sie hätte rund einen US-Dollar pro Film gekostet.

**Sprache in der Cloud erkennen?** Zuerst war das nur im höchsten Tarif erlaubt. Später habe ich es ganz abgeschaltet, weil Einwilligung und Verträge dafür noch nicht geklärt waren.

**Eigene Rechnungsstellung?** Nein. Ein Zahlungsanbieter tritt als Verkäufer auf und übernimmt Umsatzsteuer und Rechnungen.

## Arbeitsdokument: Welcher Fernseher bekommt welche Lösung?

| System | Lösung | Grund |
|---|---|---|
| Android TV, Google TV | eigene App | größte Verbreitung in Europa, eine App ist technisch möglich |
| Fire TV mit Android-Basis | dieselbe App | kaum zusätzlicher Aufwand |
| Fire TV mit neuem Betriebssystem | zurückgestellt | wäre eine komplette Neuentwicklung |
| Samsung, LG und andere | Smartphone als zweiter Bildschirm | erreicht alle ohne eigene App |

## Arbeitsdokument: Regeln für das Preismodell

| Stufe | Was enthalten ist | Regel für die Kosten |
|---|---|---|
| Kostenlos | Untertitel mit Monatsgrenze | teure Funktionen ausgeschlossen |
| Basis | Schauen, Wörterbuch, Wiederholung | nur Funktionen mit geringen laufenden Kosten |
| Lernen | zusätzliche Erklärungen | Monatsgrenze, damit das Abo seine Kosten deckt |

```mermaid
flowchart LR
  A["Neue Funktion"] --> B{"Kostet jede Nutzung Geld?"}
  B -- nein --> C["In allen Stufen möglich"]
  B -- ja --> D{"Vom Abo gedeckt?"}
  D -- ja --> E["Bezahlte Stufe mit Grenze"]
  D -- nein --> F["Nicht bauen oder abschalten"]
```

## Risiken

| Risiko | Umgang |
|---|---|
| Ein Nutzer kostet mehr, als sein Abo einbringt | Monatsgrenzen je Tarif, teure Funktionen begrenzt |
| Technische Sperren auf Fernsehern | früh prüfen, Smartphone als Ausweg |
| Fehler in automatisch erzeugten Wörterbucheinträgen | als ungeprüft gekennzeichnet |

## Ein Stück Code: eine Tarifregel als Test

Die Regel aus dem Preismodell heißt: „Ein bezahlter Tarif bietet nie weniger als der kostenlose.“ Damit das bei späteren Änderungen so bleibt, prüft es ein Test. *Gekürzt, Zahlen erfunden.*

```js
import assert from "node:assert/strict";
import test from "node:test";

const PLANS = {
  free:  { lines: 1000, lessons: 5 },
  basic: { lines: 5000, lessons: 5 },
  plus:  { lines: 5000, lessons: 50 },
};

test("ein bezahlter Tarif bietet nie weniger als der kostenlose", () => {
  for (const plan of ["basic", "plus"]) {
    for (const [metric, freeValue] of Object.entries(PLANS.free)) {
      assert.ok(PLANS[plan][metric] >= freeValue, `${plan}: ${metric}`);
    }
  }
});
```

## Ergebnis

Erweiterung, TV-App, Website und Bezahlung sind fertig, die Website ist live. Zu Nutzern und Umsatz mache ich keine Angaben.

## Was ich gelernt habe

- Wenn jede Nutzung Geld kostet, gehört die Kostenrechnung pro Nutzer an den Anfang.
- Technische Grenzen fremder Plattformen früh prüfen. Das erspart Entwicklungen, die niemand einsetzen kann.

[Zurück zur Übersicht](README.md) · Nächstes Projekt: [Ein Analysewerkzeug für Amazon-Verkäufer](08-analyse-fuer-amazon-verkaeufer.md)
