# Partnerangebote automatisch einbinden

| | |
|---|---|
| **Rolle** | Projektleitung und Produktverantwortung |
| **Zeitraum** | seit 06/2026, Gutscheine live, Produktkatalog vorbereitet |
| **Einordnung** | Teilprojekt der [Alltagsplattform](06-alltagsplattform.md) |
| **Umfang** | 60 Angebote von 25 Händlern (Stand 21.12.2026) |

**Kurz gefasst:** Angebote von Partnern automatisch einbinden, ohne von deren Freigabe abhängig zu sein. Das Projekt zeigt Planung in Stufen, Datenprüfung und klare Startbedingungen.

## Ausgangslage

Die Alltagsplattform soll sich über Partnerangebote und ein Abo finanzieren. Ein Affiliate-Netzwerk liefert dafür Gutscheine, Aktionen und Produktdaten. Die Qualität schwankt: Angebote sind abgelaufen, Bilder fehlen, Produkte kommen doppelt.

## Meine Aufgabe

Ich habe festgelegt, welche Angebote angezeigt werden dürfen, wie Werbung gekennzeichnet wird und wann eine Stufe live geht. Die Bewerbungen bei den Partnerprogrammen gehörten auch dazu.

Von den 60 Angeboten waren 38 Gutscheine und 22 Aktionen.

## Ablauf

| Stufe | Inhalt | Bedingung für den Start | Stand |
|---|---|---|---|
| 1 | Gutscheine und Aktionen | Kennzeichnung auf jeder Seite, abgelaufene Angebote fallen weg | live |
| 2 | Produktdaten von sieben Händlern einlesen | technische Prüfung bestanden | vorbereitet |
| 3 | Katalog mit Preisvergleich | Partnerprogramme geben die Nutzung frei | wartet auf Freigabe |

```mermaid
flowchart LR
  A["Affiliate-Netzwerk"] --> B["Abruf"] --> C{"Vollständig, gültig, nicht doppelt?"}
  C -- nein --> D["Nicht anzeigen"]
  C -- ja --> E["Als Werbung kennzeichnen"] --> F["Anzeige auf der Plattform"]
```

## Entscheidungen

**Alles auf einmal oder in Stufen?** In Stufen. Produktdaten dürfen nur auf freigegebenen Werbeflächen erscheinen, Gutscheine waren schon möglich.

**Gemeinsame Datenbank mit anderen Preisdaten?** Nein, getrennte Tabellen. So bleibt klar, aus welcher Quelle ein Preis stammt und welche Regeln dafür gelten.

## Risiken

| Risiko | Umgang |
|---|---|
| Freigabe der Partnerprogramme kommt spät oder gar nicht | Stufe 1 funktioniert auch allein |
| Werbung ist nicht als Werbung erkennbar | Kennzeichnung ist Bedingung für den Start |
| Abgelaufene Gutscheine verärgern Nutzer | automatische Prüfung bei jedem Abruf |

## Arbeitsdokument: Regeln für die Daten

| Problem | Regel |
|---|---|
| Titel oder Link fehlt | Angebot wird nicht angezeigt |
| Enddatum liegt in der Vergangenheit | Angebot fällt automatisch weg |
| Angebot kommt mehrfach | nur der erste Eintrag zählt |
| Preis eines Produkts ist unplausibel | nicht anzeigen, prüfen |

## Arbeitsdokument: Darf die nächste Stufe starten?

| Bedingung für den Katalog | Stand |
|---|---|
| Einlesen der Produktdaten vorbereitet | erfüllt |
| Kennzeichnung als Werbung vorhanden | erfüllt |
| Regeln für Kategorien und doppelte Produkte beschrieben | erfüllt |
| Freigabe durch die Partnerprogramme | offen |

Solange eine Bedingung offen ist, bleibt der Katalog abgeschaltet.

## Ein Stück Code: nur gültige Angebote anzeigen

*Vereinfacht.*

```js
function visibleOffers(offers, now = new Date()) {
  const seen = new Set();
  return offers.filter((offer) => {
    if (!offer.title || !offer.url) return false;            // unvollständig
    if (offer.ends && new Date(offer.ends) < now) return false; // abgelaufen
    if (seen.has(offer.id)) return false;                    // doppelt
    seen.add(offer.id);
    return true;
  });
}
```

## Ergebnis

Gutscheine und Aktionen laufen automatisch. Der Produktkatalog ist technisch vorbereitet und wartet auf die Partner. Zu Klicks und Provisionen mache ich keine Angaben.

## Was ich gelernt habe

- Freigaben von Partnern gehören als eigene Abhängigkeit in den Plan.
- Eine erste Stufe, die für sich allein nützlich ist, nimmt Druck aus dem Rest.

[Zurück zur Übersicht](README.md) · Nächstes Projekt: [KI-Governance für Absatzprognosen und Nachschub](11-ki-governance.md)
