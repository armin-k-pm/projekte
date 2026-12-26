# Mastercard-Projekt: ein Prepaid-Kartenprogramm

| | |
|---|---|
| **Rolle** | Projektmanager, Leitung eines elfköpfigen Teams aus Support und Technik |
| **Zeitraum** | 08/2015 bis 02/2021 |
| **Beteiligte** | Team in drei Ländern, Issuer in Großbritannien, Reseller, Geschäftsführung |
| **Umfang** | rund 25.000 ausgegebene Karten, etwa 5.000 neue Kunden im Jahr |

**Kurz gefasst:** Ein Kartenprogramm von der Partnerwahl über Aufbau und Betrieb bis zur geordneten Einstellung. Das Projekt zeigt, wie ich mit einem regulierten Partner, einem Team in drei Ländern und einem unfreiwilligen Projektende umgegangen bin.

## Ausgangslage

Ein Programmbetreiber wollte virtuelle und physische Prepaid-Mastercards an Privatkunden in Ungarn und weiteren Ländern des Europäischen Wirtschaftsraums verkaufen, online und über Reseller. Herausgeben durfte die Karten nur ein lizenzierter Issuer. Damit hing fast jeder Termin auch an einem Partner, der eigene Prüf- und Freigabewege hatte.

## Meine Aufgabe

Ich habe Zeit, Budget, Ressourcen und Risiken geplant, die Arbeit des Teams gesteuert und die Abstimmung mit dem Issuer geführt. Programmiert hat das technische Team. Die regulatorische Verantwortung für die Karten lag beim Issuer.

## Beteiligte und Abstimmung

| Wer | Worum es ging | Rhythmus |
|---|---|---|
| Team in Ungarn, Georgien und den Vereinigten Arabischen Emiraten | Stand der Umsetzung, offene Punkte, Prioritäten | wöchentlich und bei Bedarf |
| Issuer in Großbritannien | Schnittstelle, Freigaben, Vorgaben zur Identitätsprüfung | feste Abstimmungsrunden |
| Backoffice und Kundenservice | Leitfäden, Eskalationswege, Übernahme der Aufgaben | vor den Tests und vor dem Start |
| Geschäftsführung | Prioritäten, Freigaben, Grundsatzentscheidungen | bei jeder Entscheidung mit Folgen für Zeit oder Kosten |

## Ablauf

| Phase | Inhalt | Abgeschlossen, wenn |
|---|---|---|
| 1. Anforderungen | Kartentypen, Aufladung, Verkaufswege, Zuständigkeiten | Anforderungen und Rollen abgestimmt sind |
| 2. Partnerwahl | Issuer vergleichen, Vertrag schließen | der Vertrag steht und die Schnittstelle beschrieben ist |
| 3. Umsetzung | Anbindung an den Issuer, Kunden-Website, Kartenverkauf | die Fachfälle geprüft sind, auch die Fehlerfälle |
| 4. Vorbereitung des Betriebs | Backoffice, Kundenservice, Identitätsprüfung, Betrugsprävention | Support und Eskalationswege bereitstehen |
| 5. Start und Betrieb | erste Karten 2016, danach laufender Verkauf und Prüfungen | der Betrieb die Aufgaben übernommen hat |
| 6. Einstellung | Kunden informieren, Guthaben auflösen, Plattform abschalten | alle Verträge beendet sind |

```mermaid
flowchart LR
  A["Anforderungen"] --> B["Partnerwahl"] --> C["Umsetzung"]
  C --> D{"Fachfälle geprüft?"}
  D -- nein --> C
  D -- ja --> E["Support und Betrieb vorbereiten"] --> F["Start 2016"] --> G["Betrieb und Prüfungen"] --> H["Einstellung 2021"]
```

Die Vorbereitung von Support und Backoffice lief teilweise neben der Umsetzung. Ohne geprüfte Fehlerfälle und ohne geklärte Eskalationswege sollte kein Kartenverkauf beginnen.

## Entscheidungen

**Welcher Issuer?** Zur Wahl standen mehrere Anbieter. Wir haben uns für einen größeren britischen Issuer entschieden. Er war stabil aufgestellt, und virtuelle Karten ließen sich über seine Schnittstelle direkt ausgeben.

**Wie streng prüfen wir neue Kunden?** In Stufen. Mit einer Basisprüfung gab es niedrige Kartenlimits, höhere Limits erst nach vollständiger Identitätsprüfung. So blieb der Einstieg einfach, ohne die Vorgaben des Issuers zu umgehen.

**Weitermachen oder beenden?** 2021 entzog eine Änderung der britischen Regulierung dem Programm die Grundlage. Wir haben es geordnet eingestellt.

## Die schwierigste Phase

Prüfer kamen regelmäßig und gingen nach festem Ablauf durch das Unternehmen und durch die KYC-Unterlagen der Kunden. Aus einer Prüfung ergaben sich Punkte zur Nacharbeit. Wir haben sie erledigt und danach bei der Identitätsprüfung genauer hingeschaut. Für das Team folgte eine Online-Schulung.

## Risiken

| Risiko | Umgang |
|---|---|
| Identitätsprüfung und Geldwäscheprävention erfüllen die Vorgaben nicht | gestufte Prüfung, Nacharbeit nach der Kontrolle, Schulung |
| Antworten und Freigaben des Issuers dauern länger als geplant | feste Abstimmungsrunden, Vorlauf im Zeitplan |
| Missverständnisse zwischen drei Standorten | Entscheidungen schriftlich festhalten |
| Regulierung ändert sich | mit dem Issuer klären, dann geordneter Ausstieg |

## Arbeitsdokument: Wer macht was?

*Nachträglich aufgeschrieben. V: verantwortlich, D: führt durch, B: wird beteiligt, I: wird informiert.*

| Aufgabe | Projektleitung | Technik | Issuer | Support und Backoffice |
|---|---|---|---|---|
| Planung und Steuerung | V, D | B | B | I |
| Technische Umsetzung | I | V, D | B | I |
| Abstimmung mit dem Issuer | V, D | B | B | I |
| Übergabe an den Support | V | B | I | D |

## Arbeitsdokument: Prüfung vor dem Start

*Nachträglich zusammengestellt, als Muster für ähnliche Projekte.*

| Bereich | Frage | Zuständig |
|---|---|---|
| Fachfälle | Sind Ausgabe, Aufladung, Sperrung und Erstattung geprüft? | Technik |
| Fehlerfälle | Ist klar, was bei abgelehnten Zahlungen und negativem Guthaben passiert? | Technik, Support |
| Identitätsprüfung | Kennt jeder die Stufen und die Limits? | Backoffice |
| Kundenservice | Liegen Leitfäden und Eskalationswege vor? | Support |
| Notfall | Sind Kontakte und Rückfallregelungen dokumentiert? | Projektleitung |

## Arbeitsdokument: Ablauf der Einstellung 2021

*Aus der Erinnerung nachgebaut, ohne Originaldaten und Fristen.*

| Schritt | Zuständig | Erledigt, wenn |
|---|---|---|
| Auswirkung der Regeländerung mit dem Issuer klären | Projektleitung, Geschäftsführung | klar ist, dass das Programm so nicht weiterlaufen kann |
| Alle Kunden anschreiben | Support | jeder aktive Kunde informiert ist |
| Restguthaben verbrauchen lassen oder erstatten | Support, Technik, Issuer | kein Kunde mehr Guthaben im Programm hat |
| Plattform abschalten | Technik | keine Karte mehr aktiv ist |
| Verträge beenden | Projektleitung, Geschäftsführung | alle Partnerverträge abgeschlossen sind |

## Ergebnis

Rund 25.000 Karten wurden ausgegeben, etwa 5.000 neue Kunden kamen pro Jahr dazu. Bei der Einstellung haben wir alle Kunden kontaktiert. Restguthaben konnten sie ausgeben oder sich erstatten lassen. Danach wurden Plattform und Verträge abgeschlossen.

## Was ich gelernt habe

- Vor der Festlegung würde ich heute die Anforderungen mehrerer Kartennetze nebeneinanderlegen.
- Kundenservice und Backoffice gehören von Anfang an in den Plan, nicht erst in die letzten Wochen vor dem Start.
- Bei Teams in drei Ländern spart eine schriftliche Entscheidung mehr Zeit als ein weiteres Gespräch.

[Zurück zur Übersicht](README.md) · Nächstes Projekt: [Produkteinführungen in Großbritannien, den USA und Australien](02-produkteinfuehrungen.md)
