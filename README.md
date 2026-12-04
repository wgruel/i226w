# Vertiefung Internet- und Datentechnologien (IT2)

**Build, understand & operate a digital product**

In dieser Veranstaltung lernen Sie, digitale Produkte zu konzipieren, technische Zusammenhänge zu verstehen und eigene Lösungen zu entwickeln und zu beurteilen. GitHub dient uns dabei als gemeinsamer Lern-Backlog: Wir organisieren die Veranstaltung mit denselben Werkzeugen, die auch bei der Entwicklung digitaler Produkte eingesetzt werden.

## Wo finde ich was?

- **Moodle:** Skripte, prüfungsrelevante Themen, ausführliche Aufgabenstellungen, Abgaben und organisatorische Informationen.
- **GitHub → Issues:** 30 User Stories, die beschreiben, was Sie lernen und selbstständig können sollen.
- **GitHub → Projects:** Kanban-Board für den Lehr- bzw. Lernfortschritt; Roadmap für den zeitlichen Überblick, sofern die entsprechende Ansicht eingerichtet ist.
- [Lernziele der Veranstaltung](LERNZIELE.md): Überblick über die offiziellen Lernziele und die zugehörigen Stories.

## Wie lese ich eine User Story?

Eine User Story beschreibt eine Fähigkeit aus Ihrer Perspektive und erklärt, warum sie nützlich ist. Die Akzeptanzkriterien konkretisieren, woran Sie erkennen, dass Sie diese Fähigkeit erworben haben. Dazu können auch praktische Aufgaben gehören. Die ausführlichen Aufgabenstellungen finden Sie in Moodle; freiwillige Erweiterungen sind keine Voraussetzung für die Erfüllung einer Story.

Die Stories enthalten Vorwissen, Lerninhalte, berufliche Einsatzmöglichkeiten, aufklappbare Erklärungen und Praxisbeispiele sowie Links zu verwandten Stories. Themenlabels helfen Ihnen, Verbindungen zwischen den Inhalten zu finden.

## Wie arbeiten wir mit dem Kanban-Board?

| Status | Im Kursboard | In Ihrem persönlichen Lernboard |
| --- | --- | --- |
| Backlog | Noch zu behandelnde Inhalte | Noch zu erwerbende Fähigkeiten |
| Next up | Als Nächstes vorgesehen | Als Nächstes lernen |
| In Progress | Wird behandelt oder weiter vertieft | Daran arbeite ich gerade |
| Covered | Hinreichend in der Lehre behandelt | Ich erfülle die Akzeptanzkriterien selbstständig |
| Maybe later | Optionale Vertiefung, sofern Zeit bleibt | Optionale Vertiefung |

Das Kursboard dokumentiert den Lehrfortschritt, nicht Ihre individuelle Leistung. Nutzen Sie ein eigenes Project, wenn Sie Ihren Lernfortschritt selbst verfolgen möchten. Prüfen Sie dazu die Akzeptanzkriterien und verschieben Sie Ihre Karten entsprechend. Änderungen an gemeinsam genutzten Issue-Checklisten sind dagegen für alle sichtbar; für persönliche Checklisten benötigen Sie eigene Issues.

## Sprints und Meilensteine

Ein Sprint beginnt mit einem Kickoff: Wir lernen neue Konzepte kennen und probieren erste Aufgaben aus. Bis zum Sprintende vertiefen Sie diese Inhalte, arbeiten an Ihrem digitalen Produkt und überprüfen, ob Sie das Sprintziel erreichen. Bei Bedarf bereiten Sie sich auf den nächsten Kickoff vor.

Die Meilensteine beschreiben die angestrebten Ergebnisse der Sprints. Der Kanban-Status zeigt unabhängig davon, wie weit wir tatsächlich sind. Offene Inhalte können in den nächsten Sprint übernommen werden. Verbindliche Abgabefristen stehen in Moodle.

| Meilenstein | Ziel |
| --- | --- |
| M0 – Erste eigene Website | Eine kleine interaktive Website bauen und erklären. |
| M1 – Produktkonzept | Ein nachvollziehbares Produktkonzept und einen interaktiven Prototyp entwickeln. |
| M2 – Veröffentlichen und verbinden | Website veröffentlichen, Daten übermitteln und die Verarbeitung erklären. |
| M3 – Verstehen und betreiben | Schnittstellen und Betrieb digitaler Produkte verstehen und beurteilen. |
| M4 – Beyond the Browser & Prüfungsvorbereitung | Neue Werkzeuge und interaktive Systeme entdecken; Lernfortschritt überprüfen und sich auf die Klausur vorbereiten. |

## Was bedeuten die Labels?

- **hoch, mittel, gering:** Bedeutung einer Kompetenz im Kurs. Die Priorisierung Ihres eigenen Produkt-Backlogs erfolgt dagegen mit `must`, `should`, `could`.
- **Erinnern, Verstehen, Anwenden, Analysieren, Bewerten, Erschaffen:** Welche Art von Fähigkeit wird nach der revidierten Bloom-Taxonomie erwartet?
- **Themenlabels:** Technologien und Konzepte, die in mehreren Stories vorkommen, etwa HTTP, API oder Programming Fundamentals.
- **Modulbezüge:** ↩ Vorwissen aus anderen Modulen, ⇄ parallele Bezüge, ↪ spätere Anwendung im Studium.

## Wie hängen die Inhalte zusammen?

```mermaid
flowchart LR
  HTML --> Browser
  CSS --> Browser
  JavaScript --> Browser
  Browser -->|HTTP Request| Server
  Server -->|HTTP Response| Browser
  Server --> Logik[Serverlogik]
  Logik --> Daten[Datenspeicher]
  Logik --> API[Weitere Schnittstellen]
```

Wiederkehrende Prinzipien verbinden unterschiedliche Technologien: Ereignisse, Bedingungen und Aktionen in JavaScript und interaktiven Systemen; Requests und Responses bei Formularen und APIs; Datenerfassung, Verarbeitung und Speicherung bei Newslettern, Tracking und Datenbanken. Nutzen Sie die Themenlabels und Querverweise, um diese Zusammenhänge zu entdecken.
