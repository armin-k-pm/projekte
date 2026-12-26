# KI-Governance für Absatzprognosen und Nachschub

| | |
|---|---|
| **Rolle** | Verfasser, Masterarbeit im MSc Project Management |
| **Abschluss** | 2026, Studium mit Distinction abgeschlossen |
| **Einordnung** | Forschungsarbeit, kein Kundenauftrag |

**Kurz gefasst:** Meine Masterarbeit über Zuständigkeiten. Sie beschreibt, wer bei automatischen Prognosen prüft, eingreift und entscheidet.

## Ausgangslage

Unternehmen lassen Absatzmengen und Bestellungen zunehmend von KI-Systemen vorschlagen. Offen bleibt oft, wer für die Daten verantwortlich ist, wann ein Mensch eingreifen darf und wer bei großen Abweichungen entscheidet. Die Arbeit entwirft dafür ein Betriebsmodell vor dem Hintergrund des EU AI Act.

**Leitfrage:** Wie müssen Rollen, Kontrollpunkte und Eskalation aussehen, damit ein Unternehmen automatische Prognosen nutzen kann und trotzdem Menschen die Verantwortung behalten?

## Ablauf

| Phase | Inhalt | Ergebnis |
|---|---|---|
| 1. Literatur und Regulierung | EU AI Act, bestehende Governance-Modelle | Anforderungen an das Modell |
| 2. Prozessanalyse | Prognose und Nachschub Schritt für Schritt | Stellen, an denen entschieden wird |
| 3. Entwurf | Rollen, Kontrollpunkte, Eingriffsregeln, Eskalation | Betriebsmodell |
| 4. Bewertung | Aufwand, Grenzen, Übertragbarkeit | offene Punkte für die Praxis |

## Entscheidungen

**Technische Kennzahlen oder Zuständigkeiten?** Zuständigkeiten. Ein genaues Modell hilft wenig, wenn niemand weiß, wer es übersteuern darf.

**Wie weit reicht die Aussage?** Das Modell wurde nicht in einem Unternehmen eingeführt. Das steht ausdrücklich in der Arbeit.

## Arbeitsdokument: Wann greift ein Mensch ein?

*Auszug aus dem vorgeschlagenen Modell.*

| Auslöser | Was der Mensch tut | Was festgehalten wird |
|---|---|---|
| Prognose weicht stärker ab als erlaubt | Bestellung vor der Freigabe prüfen | Begründung der Änderung |
| Sonderereignis in Lieferkette oder Saison | Vorgaben für den Nachschub anpassen | Freigabe durch die Planungsleitung |
| Modell liegt wiederholt daneben | an Daten- und Modellverantwortliche geben | Protokoll der Überprüfung |

| Stufe | Funktion | Verantwortung |
|---|---|---|
| 1 | Planung | tägliche Prüfung, fachliche Plausibilität |
| 2 | Daten- und Systemverantwortliche | Datenqualität, Protokolle, Pflege des Modells |
| 3 | Governance-Gremium | Richtlinien, Schwellenwerte, Überprüfung |

```mermaid
flowchart LR
  A["Prognose"] --> B{"Abweichung im Rahmen?"}
  B -- ja --> C["Bestellung"]
  B -- nein --> D["Planung prüft"] --> E{"Einmalig?"}
  E -- ja --> F["Anpassen und begründen"] --> C
  E -- nein --> G["Daten- und Systemverantwortliche"] --> H["Governance-Gremium"]
```

## Risiken bei der Einführung

| Risiko | Umgang im Modell |
|---|---|
| Zu viele Prüfungen bremsen den Nachschub | nur Abweichungen über einem Schwellenwert werden geprüft |
| Niemand weiß, wer eingreifen darf | jede Stufe hat eine benannte Funktion |
| Eingriffe lassen sich später nicht erklären | jede Änderung braucht eine Begründung |

## Grenzen der Arbeit

Die Arbeit ist ein theoretischer Entwurf. Sie wurde nicht in einem Unternehmen erprobt und ersetzt keine rechtliche Prüfung.

## Was ich gelernt habe

- Regeln werden erst durch klare Zuständigkeiten wirksam. Software allein reicht nicht.
- Ein theoretisches Modell muss an die vorhandenen Systeme angepasst werden, sonst entsteht nur zusätzliche Bürokratie.

[Zurück zur Übersicht](README.md)
