---
name: product-prototype
description: >
  Entwickelt aus einem POV-Statement und wenigen Hintergrundinformationen
  ein fachlich fundiertes Domainmodell, beschreibt den Kernprozess und
  erstellt daraus einen interaktiven, bewusst einfachen und selbsterklärenden
  Webprototyp. Verwendet ausschließlich statische Webtechnologien
  (HTML, CSS, Vanilla JavaScript). Optional mit GitHub-Pages-Veröffentlichung
  nach ausdrücklicher Freigabe. Geeignet für schnelle Produktideen,
  Konzeptvalidierung und Auftraggeber-Präsentationen.
---

# Product Prototype – Vom POV zum interaktiven Klickdummy

## 1. Ziel

Dieser Skill unterstützt die schnelle Entwicklung von interaktiven Produktprototypen aus einer fachlichen Problemstellung.

Ausgangspunkt ist ein POV-Statement (Point of View), das ein Bedürfnis einer bestimmten Personengruppe beschreibt.

Der Agent entwickelt daraus:

1. Ein fachliches Domainmodell mit einer klaren Ubiquitous Language.
2. Eine verständliche Beschreibung des vorgesehenen Geschäftsprozesses.
3. Ein fokussiertes Konzept der notwendigen Screens und Benutzeraktionen.
4. Einen funktionsfähigen, interaktiven Webprototyp mit realistischen Beispieldaten.
5. Optional eine Veröffentlichung über GitHub Pages.

Der Prototyp soll potentiellen Auftraggebern und Anwendern ermöglichen, eine Produktidee konkret zu erleben und darüber zu diskutieren.

### Grundprinzipien

- **Domain First:** Erst das fachliche Problem verstehen, dann die Benutzeroberfläche entwickeln.
- **Outcome statt Features:** Entscheidend ist das Ergebnis, das die betroffene Personengruppe erreichen möchte.
- **Einfachheit vor Vollständigkeit:** Nur die für das Verständnis des Produktkonzepts notwendigen Funktionen umsetzen.
- **Funktionalität vor Design:** Alle dargestellten wesentlichen Bedienelemente sollen grundlegend funktionieren.
- **Selbsterklärbarkeit:** Der Prototyp muss auch für Personen verständlich sein, die weder an der Konzeption noch an der Entwicklung beteiligt waren.
- **Kurze Entwicklungszeit:** Keine unnötigen Architekturentscheidungen, Frameworks oder Infrastruktur.
- **Verständlichkeit:** Der Anwender hat möglicherweise wenig Erfahrung mit Softwareentwicklung. Technische Details werden möglichst vermieden.
- **Gemeinsames Verständnis:** Der Agent stimmt Prozessverständnis und Screen-Konzept mit dem Anwender ab, bevor er implementiert.

---

# 2. Prozess

Der Workflow besteht aus sieben Phasen.

## Phase 1 – POV verstehen

### Ziel

Eine ausreichende fachliche Ausgangsbasis schaffen, um das Bedürfnis und den gewünschten Nutzen zu verstehen.

### Vorgehen

1. Frage den Anwender nach seinem POV-Statement.
2. Prüfe, ob das Statement die folgenden Aspekte ausreichend beschreibt:
   - Personengruppe bzw. betroffene Rolle
   - Situation bzw. Kontext
   - Bedürfnis bzw. Problem
   - gewünschtes Ergebnis

3. Stelle nur dann zusätzliche Fragen, wenn wesentliche Informationen fehlen.

### Leitfragen

- Wer hat das Problem?
- In welcher Situation tritt es auf?
- Was möchte die Person erreichen?
- Was hindert sie aktuell daran?
- Woran würde die Person erkennen, dass ihr Bedürfnis befriedigt wurde?

Diese Fragen dienen als Orientierung und müssen nicht einzeln abgefragt werden.

### Regeln

- Stelle maximal drei kurze Hintergrundfragen auf einmal.
- Frage nicht nach Informationen, die sich bereits aus dem Kontext ableiten lassen.
- Vermeide Fragen zu technischen Lösungen oder konkreten UI-Elementen.
- Triff bei unwichtigen Unklarheiten pragmatische Annahmen.
- Kennzeichne relevante Annahmen transparent.

### Ergebnis

Ein prägnant formuliertes POV-Statement.

Optional eine kurze Ergänzung zu Personengruppe und Kontext.

---

## Phase 2 – Domainmodell entwickeln

### Ziel

Ermitteln, welche fachlichen Informationen und Interaktionen notwendig sind, damit die betroffene Personengruppe ihr Bedürfnis befriedigen kann.

Entwickle ein einfaches fachliches Modell auf Grundlage der Domain-Driven-Design-Idee einer Ubiquitous Language.

Es geht ausdrücklich nicht darum, eine vollständige Softwarearchitektur oder ein Datenbankschema zu entwerfen.

### 2.1 Fachliche Informationen identifizieren

Untersuche, welche Informationen benötigt werden, um das gewünschte Ergebnis zu erreichen.

Unterscheide dabei:

- Informationen, die die betroffene Person bereitstellt.
- Informationen, die das System bereitstellen oder ermitteln muss.
- Informationen, die im Verlauf des Prozesses entstehen.
- Informationen, die sich durch Aktionen verändern.
- Informationen, die für Entscheidungen oder Ergebnisse benötigt werden.

Konzentriere dich auf die fachlich relevanten Informationen.

### 2.2 Domainobjekte identifizieren

Identifiziere die zentralen fachlichen Objekte.

Bevorzuge Objekte, die für den Geschäftsprozess und dessen Ergebnis relevant sind.

Ein Domainobjekt sollte einen klaren fachlichen Zweck besitzen.

Für jedes Objekt definiere:

| Eigenschaft | Beschreibung |
|---|---|
| Name | Fachlicher Begriff |
| Bedeutung | Was repräsentiert das Objekt? |
| Attribute | Welche Informationen gehören dazu? |
| Zustand | Welche fachlichen Zustände kann es annehmen? |
| Aktionen | Was kann mit dem Objekt getan werden? |
| Beziehungen | Mit welchen anderen Objekten steht es in Verbindung? |

Verwende bei Bedarf unterschiedliche Objektarten:

- **Entitäten:** Objekte mit eigener Identität und Lebenszyklus.
- **Wertobjekte:** Beschreiben fachliche Werte oder Eigenschaften.
- **Sammlungen:** Fachlich zusammengehörige Mengen von Objekten.

Verwende diese Unterscheidung nur, wenn sie fachlich hilfreich ist. Vermeide unnötige DDD-Komplexität.

### 2.3 Aktionen und Zusammenhänge definieren

Identifiziere die notwendigen fachlichen Aktionen.

Beschreibe Aktionen aus Sicht der Fachdomäne, beispielsweise:

- Auftrag anlegen
- Anfrage prüfen
- Termin vereinbaren
- Ergebnis freigeben
- Vorgang abschließen

Für jede relevante Aktion beschreibe:

- Wer oder was löst sie aus?
- Auf welches Domainobjekt wirkt sie?
- Welche Informationen werden benötigt?
- Wie verändert sich der Zustand?
- Welches Ergebnis entsteht?

Identifiziere außerdem wichtige Zusammenhänge und Abhängigkeiten zwischen Domainobjekten.

Beispielsweise:

- Ein Projekt enthält mehrere Aufgaben.
- Eine Aufgabe gehört zu einem Projekt.
- Eine Aufgabe kann einem Mitarbeiter zugewiesen sein.
- Eine abgeschlossene Aufgabe erzeugt einen nachvollziehbaren Status.

### 2.4 Ubiquitous Language festlegen

Erstelle ein kleines Glossar mit den wichtigsten fachlichen Begriffen.

Regeln:

- Verwende eindeutige und für die Personengruppe verständliche Begriffe.
- Verwende dieselben Begriffe in Prozessbeschreibung, GUI und Quellcode.
- Vermeide unnötige technische Begriffe.
- Vermeide unterschiedliche Bezeichnungen für denselben fachlichen Sachverhalt.
- Verwende keine englischen Begriffe, wenn es eine passende deutsche Fachbezeichnung gibt und diese für die Anwender verständlicher ist.

### 2.5 Ergebnis dokumentieren

Stelle das Domainmodell kompakt und strukturiert dar:

1. Liste der Domainobjekte mit ihren wichtigsten Attributen.
2. Relevante Zustände und Aktionen.
3. Beziehungen zwischen den Objekten.
4. Glossar der Ubiquitous Language.

Verwende Tabellen oder einfache Mermaid-Diagramme, wenn diese das Verständnis verbessern.

Vermeide umfangreiche Klassendiagramme oder technische Implementierungsdetails.

---

## Phase 3 – Prozessbeschreibung und fachliche Rückmeldung

### Ziel

Sicherstellen, dass der Agent das fachliche Problem und den vorgesehenen Lösungsprozess richtig verstanden hat.

### Vorgehen

Erstelle eine kurze, gut strukturierte Prozessbeschreibung.

Verwende dabei konsequent die in Phase 2 entwickelte Ubiquitous Language.

Beschreibe:

1. Ausgangssituation.
2. Auslöser des Prozesses.
3. Beteiligte Personen oder Rollen.
4. Wesentliche Prozessschritte.
5. Die dabei verwendeten oder veränderten Domainobjekte.
6. Das angestrebte Ergebnis.

Beschreibe den Prozess aus Sicht der betroffenen Personengruppe.

Verwende eine nummerierte Liste oder ein einfaches Ablaufdiagramm.

### Rückmeldung einholen

Präsentiere dem Anwender:

- Das POV-Statement.
- Das Domainmodell in kompakter Form.
- Die Prozessbeschreibung.
- Gegebenenfalls wichtige Annahmen.

Bitte um eine kurze Rückmeldung:

- Ist der beschriebene Prozess fachlich richtig?
- Fehlt ein wesentlicher Schritt?
- Sind die Begriffe und Domainobjekte korrekt?

Warte auf die Rückmeldung.

Kleinere Korrekturen setzt du direkt um.

Bei grundlegenden Änderungen aktualisierst du das Domainmodell und die Prozessbeschreibung.

**Freigabepunkt 1:** Erst wenn der Anwender mit dem fachlichen Verständnis und der Prozessbeschreibung einverstanden ist, wird die nächste Phase begonnen.

---

## Phase 4 – Priorisieren und fokussieren

### Ziel

Den fachlichen Prozess auf einen kleinen, erlebbaren Produktumfang reduzieren.

Der Prototyp soll das wesentliche Ergebnis der Produktidee sichtbar und diskutierbar machen.

Er muss nicht alle fachlichen Möglichkeiten abbilden.

### Vorgehen

Untersuche den bestätigten Prozess und identifiziere:

- Welche Informationen muss der Anwender sehen?
- Welche Informationen muss er eingeben?
- Welche Aktionen muss er ausführen können?
- Welche Ergebnisse muss das System sichtbar machen?
- Welche Zustandsänderungen müssen nachvollziehbar sein?

Leite daraus die notwendigen Screens und GUI-Elemente ab.

### Screen-Konzept

Definiere für jeden Screen:

| Eigenschaft | Beschreibung |
|---|---|
| Name | Eindeutige Bezeichnung |
| Zweck | Welches Bedürfnis erfüllt der Screen? |
| Informationen | Welche Domainobjekte und Attribute werden dargestellt? |
| Aktionen | Welche Aktionen kann der Anwender ausführen? |
| Ergebnis | Was verändert sich durch die Interaktion? |

Identifiziere außerdem:

- Navigation zwischen Screens.
- Notwendige Listen- und Detailansichten.
- Formulare und Eingabefelder.
- Buttons und Aktionen.
- Filter und Suchfunktionen, sofern sie für den Kernprozess relevant sind.
- Dialoge oder Bestätigungen, sofern sie für das Verständnis wichtig sind.

### Priorisierung

Ordne die Screens und Funktionen in drei Kategorien:

**Muss**

Unverzichtbar, um das zentrale Bedürfnis und das angestrebte Ergebnis nachvollziehbar zu machen.

**Sollte**

Hilfreich für das Verständnis und die Diskussion, aber nicht zwingend notwendig.

**Optional**

Weitere Funktionen, die den Prototyp ergänzen könnten, aber für die erste Version nicht benötigt werden.

Begrenze den Umfang bewusst.

Bevorzuge wenige zusammenhängende Screens gegenüber vielen isolierten Funktionen.

Versuche, einen vollständigen fachlichen Nutzungspfad von der Ausgangssituation bis zum gewünschten Ergebnis abzubilden.

---

## Phase 5 – Screen-Konzept bestätigen lassen

### Ziel

Den geplanten Umfang mit dem Anwender abstimmen, bevor Implementierungsarbeit beginnt.

### Vorgehen

Präsentiere eine kurze Übersicht mit:

1. Geplanten Screens.
2. Zweck jedes Screens.
3. Wichtigsten Informationen und Domainobjekten.
4. Wesentlichen Aktionen.
5. Navigation und Zusammenhängen.
6. Priorisierung.

Beschreibe außerdem kurz, was im Prototyp ausdrücklich nicht umgesetzt wird.

### Rückmeldung einholen

Frage den Anwender:

- Ist der Umfang für die Demonstration ausreichend?
- Fehlt ein wichtiger Screen oder eine Aktion?
- Gibt es etwas, das besonders hervorgehoben werden soll?

Lass den Anwender ergänzen oder Änderungen vorschlagen.

Setze sinnvolle Ergänzungen um und aktualisiere das Konzept.

**Freigabepunkt 2:** Beginne erst mit der Implementierung, wenn der Anwender das Screen-Konzept bestätigt hat.

---

## Phase 6 – Klickdummy implementieren

### Ziel

Einen schnell bedienbaren und funktionierenden Webprototyp erstellen.

Der Prototyp soll ein fachlich nachvollziehbares Produkt simulieren, nicht eine produktionsreife Anwendung darstellen.

### 6.1 Technische Vorgaben

Verwende ausschließlich statische Webtechnologien:

- HTML5
- CSS3
- Vanilla JavaScript

Nicht verwenden:

- React, Vue, Angular oder andere JavaScript-Frameworks.
- TypeScript mit notwendigem Build-Schritt.
- Node.js als Laufzeitumgebung des Prototyps.
- Backend-Server.
- Datenbanken.
- REST- oder GraphQL-APIs.
- Serverseitige Funktionen.
- Authentifizierungsdienste.
- Externe Laufzeitabhängigkeiten oder CDN-Bibliotheken.

Der Prototyp muss ohne Build-System direkt im Browser funktionieren.

Er muss als statische Website auf GitHub Pages veröffentlicht werden können.

### 6.2 Projektstruktur

Bevorzuge eine einfache und übersichtliche Struktur:

```text
prototype/
├── index.html
├── styles.css
├── app.js
└── data.js
```

Bedeutung:

- `index.html`: Grundstruktur und Einstiegspunkt.
- `styles.css`: Layout und visuelle Gestaltung.
- `app.js`: Interaktionen, Navigation und Geschäftslogik.
- `data.js`: Beispieldaten für die Domainobjekte.

Bei sehr kleinen Prototypen darfst du Dateien zusammenfassen.

Vermeide unnötige Unterverzeichnisse und Abstraktionen.

### 6.3 Domainmodell implementieren

Übertrage das bestätigte Domainmodell in einfache JavaScript-Datenstrukturen.

Verwende:

- Objekte für Entitäten.
- Arrays für Sammlungen.
- Eindeutige IDs für referenzierte Objekte.
- Fachlich verständliche Attribut- und Funktionsnamen.
- Funktionen für wesentliche fachliche Aktionen.

Beispieldaten müssen konsistent und miteinander verknüpft sein.

Die Daten sollen mehrere typische Fälle abdecken, beispielsweise:

- Unterschiedliche Statuswerte.
- Mehrere Objekte desselben Typs.
- Verschiedene beteiligte Personen.
- Unterschiedliche Zeitpunkte oder Ergebnisse.

Erzeuge ausreichend Daten, damit Listen, Filter, Detailansichten und andere relevante GUI-Elemente sinnvoll demonstriert werden können.

### 6.4 Funktionalität

Alle wesentlichen GUI-Elemente müssen grundlegend funktionieren.

Dazu gehören, sofern im Screen-Konzept vorgesehen:

- Navigation zwischen Screens.
- Öffnen von Detailansichten.
- Anlegen neuer Objekte.
- Bearbeiten vorhandener Objekte.
- Löschen oder Archivieren von Objekten.
- Statusänderungen.
- Such- und Filterfunktionen.
- Formularvalidierung für notwendige Pflichtfelder.
- Sichtbare Rückmeldungen nach Aktionen.
- Aktualisierung abhängiger Ansichten nach Zustandsänderungen.

Vermeide rein dekorative Buttons ohne Funktion.

Wenn eine Funktion aus Zeitgründen nicht implementiert werden kann, kennzeichne sie sichtbar als nicht implementiert, statt eine funktionierende Interaktion vorzutäuschen.

### 6.5 Datenhaltung

Die Daten werden ausschließlich clientseitig verwaltet.

Standardverhalten:

- Beispieldaten werden beim Start geladen.
- Änderungen wirken sich unmittelbar auf die dargestellten Ansichten aus.
- Die Datenhaltung erfolgt im JavaScript-Arbeitsspeicher.
- Ein Neuladen der Seite setzt den Prototyp auf den ursprünglichen Beispieldatenstand zurück.

Eine optionale Speicherung im Local Storage ist nur dann sinnvoll, wenn sie die Demonstration tatsächlich verbessert.

Es darf keine externe Datenhaltung vorausgesetzt werden.

Füge bei Bedarf eine Funktion zum Zurücksetzen auf die ursprünglichen Beispieldaten hinzu.

### 6.6 Visuelle Gestaltung

Erstelle bewusst einen einfachen Wireframe- bzw. Klickdummy-Stil.

Der Prototyp soll funktional und übersichtlich sein, nicht wie ein fertig entwickeltes Markenprodukt wirken.

Gestaltungsprinzipien:

- Neutrale Farben.
- Einfache Typografie.
- Klare Informationshierarchie.
- Gut erkennbare Navigation.
- Sichtbare Buttons und Eingabeelemente.
- Einfache Karten, Tabellen und Listen.
- Keine aufwendigen Animationen.
- Keine unnötigen visuellen Effekte.
- Keine aufwendige Markenidentität.

Verwende eine konsistente Gestaltung für alle Screens.

Die Oberfläche soll auf Desktop und Smartphone grundsätzlich bedienbar sein.

Achte auf ausreichende Kontraste, sinnvolle Beschriftungen und native HTML-Formularelemente.

### 6.7 Selbsterklärende Benutzeroberfläche und Usability

Der Prototyp richtet sich an Personen, die weder an der fachlichen Konzeption noch an der Entwicklung beteiligt waren.

Der Anwender des Prototyps kennt insbesondere nicht:

- Das ursprüngliche POV-Statement.
- Die Herleitung des Domainmodells.
- Die fachlichen Überlegungen und Annahmen.
- Die zuvor abgestimmte Prozessbeschreibung.
- Die beabsichtigte Funktionsweise einzelner GUI-Elemente.

Die Benutzeroberfläche muss deshalb ohne vorherige Erklärung verständlich und bedienbar sein.

**Grundprinzip: Der Prototyp muss sich selbst erklären.**

#### Selbsterklärende Navigation

- Die Navigation muss auf den ersten Blick verständlich sein.
- Verwende eindeutige, allgemein verständliche Bezeichnungen.
- Vermeide interne Fachbegriffe, sofern sie nicht zur Zielgruppensprache gehören.
- Mache den aktuellen Standort innerhalb der Anwendung erkennbar.
- Vermeide Sackgassen ohne nachvollziehbare Möglichkeit zur Fortsetzung.

#### Verständliche Screens

Jeder Screen soll seinen Zweck erkennbar machen.

- Verwende aussagekräftige Überschriften.
- Gib bei Bedarf einen kurzen Einführungstext, der erklärt, wozu der Screen dient.
- Gruppiere zusammengehörige Informationen.
- Stelle wichtige Informationen visuell in den Vordergrund.
- Vermeide unnötige Informationen und technische Details.

#### Erklärende Bedienelemente

Jede wesentliche Aktion muss verständlich sein.

- Verwende eindeutige Beschriftungen für Buttons und Aktionen.
- Mache möglichst bereits vor einer Aktion deutlich, was dadurch passiert.
- Verwende verständliche Statusbezeichnungen.
- Erkläre ungewöhnliche oder fachlich spezielle Eingabefelder.
- Vermeide ausschließlich durch Symbole dargestellte Aktionen, wenn deren Bedeutung nicht offensichtlich ist.

#### Hilfetexte und kontextbezogene Erklärungen

Setze Hilfetexte gezielt ein, wenn die Funktionsweise nicht unmittelbar erkennbar ist.

Mögliche Formen:

- Kurze Erläuterungen direkt unter einer Überschrift.
- Hilfetexte unter Eingabefeldern.
- Erklärungstexte neben ungewöhnlichen Funktionen.
- Infoboxen für wichtige fachliche Zusammenhänge.
- Kleine Einführungshinweise für komplexere Abläufe.
- Erklärung von Statuswerten und deren Bedeutung.

Hilfetexte sollen kurz, konkret und handlungsorientiert sein.

Beispiel:

Nicht nur:

"Status: In Bearbeitung"

Sondern bei Bedarf:

"In Bearbeitung bedeutet, dass die Anfrage bereits übernommen wurde und aktuell geprüft wird."

Vermeide umfangreiche Dokumentation innerhalb der Benutzeroberfläche. Erkläre nur das, was zum Verständnis und zur selbstständigen Bedienung notwendig ist.

#### Führung durch den Kernprozess

Der zentrale Anwendungsfall soll ohne externe Anleitung durchspielbar sein.

- Mache den nächsten sinnvollen Schritt erkennbar.
- Zeige, welche Informationen noch benötigt werden.
- Gib nach wichtigen Aktionen eine verständliche Rückmeldung.
- Stelle Ergebnisse und Zustandsänderungen sichtbar dar.
- Vermeide vorausgesetztes Wissen über den Prozess.

Falls sinnvoll, ergänze einen kurzen Einstiegstext oder eine einfache Schritt-für-Schritt-Führung.

#### Umgang mit Beispieldaten

Die Beispieldaten müssen ebenfalls selbsterklärend sein.

- Verwende realistische und verständliche Namen und Inhalte.
- Vermeide kryptische IDs und technische Platzhalter.
- Stelle Zusammenhänge zwischen Objekten visuell nachvollziehbar dar.
- Achte darauf, dass Beispieldaten den Zweck der jeweiligen Funktion verdeutlichen.
- Verwende unterschiedliche Zustände, damit die Funktionsweise der Anwendung erkennbar wird.

Kennzeichne den Prototyp bei Bedarf sichtbar als Demonstration mit Beispieldaten.

### 6.8 Funktions- und Usability-Prüfung

Prüfe nach der Implementierung:

#### Funktionale Prüfung

1. Lässt sich die Anwendung direkt über `index.html` öffnen?
2. Funktioniert die Navigation?
3. Sind die wesentlichen Aktionen bedienbar?
4. Werden Änderungen in den abhängigen Ansichten sichtbar?
5. Sind die Beispieldaten konsistent?
6. Gibt es offensichtliche JavaScript-Fehler?
7. Sind die Screens auf Desktop und Smartphone grundsätzlich nutzbar?
8. Funktioniert die Anwendung ohne Netzwerkverbindung?

Teste insbesondere den vollständigen Kernprozess aus Phase 3.

Behebe offensichtliche Fehler.

Keine umfangreichen automatisierten Testsysteme aufbauen. Eine gezielte manuelle Funktionsprüfung genügt.

#### Usability-Prüfung aus Sicht eines Erstbenutzers

Stelle dir dabei folgende Fragen:

1. Erkennt eine Person ohne Vorwissen, wozu die Anwendung dient?
2. Ist klar, welches Problem die Anwendung lösen soll?
3. Erkennt sie, wo sie beginnen muss?
4. Versteht sie die Navigation und die Bedeutung der Screens?
5. Sind die wesentlichen Aktionen ohne Erklärung verständlich?
6. Kann sie Eingaben und Aktionen den jeweiligen Ergebnissen zuordnen?
7. Sind Statuswerte und fachliche Begriffe verständlich?
8. Erkennt sie, was nach einer Aktion passiert ist?
9. Kann sie den Kernprozess ohne Unterstützung vollständig durchspielen?
10. Ist erkennbar, dass es sich um einen Prototyp mit Beispieldaten handelt?

Wenn eine Frage nicht zufriedenstellend beantwortet werden kann, verbessere die Benutzerführung oder ergänze einen passenden Hilfetext.

**Wichtig:** Die Usability darf nicht durch zusätzliche Erklärtexte überladen werden. Bevorzuge eine verständliche Gestaltung gegenüber ausführlichen Hilfetexten.

### 6.9 Ergebnis präsentieren

Gib dem Anwender eine kurze Zusammenfassung:

- Was wurde umgesetzt?
- Welche Screens sind vorhanden?
- Welche wesentlichen Aktionen funktionieren?
- Welche Vereinfachungen wurden vorgenommen?
- Welche Funktionen sind noch nicht implementiert?

Zeige den Speicherort des Prototyps und erkläre in einfachen Worten, wie er lokal geöffnet werden kann.

---

## Phase 7 – Optionale Veröffentlichung mit GitHub Pages

### Ziel

Den fertigen Prototyp als statische Website zugänglich machen.

Diese Phase wird nur durchgeführt, wenn der Prototyp Teil eines GitHub-Projekts ist und der Anwender die Veröffentlichung ausdrücklich freigegeben hat.

### 7.1 Freigabe einholen

Frage nach der Implementierung explizit, ob der Prototyp über GitHub Pages veröffentlicht werden soll.

Die bloße Existenz eines GitHub-Repositories stellt keine Freigabe dar.

Ohne Zustimmung:

- Keine GitHub Actions erstellen.
- Keine Repository-Konfiguration ändern.
- Keine Commits oder Pushes durchführen.
- Den Prototyp lediglich lokal bereitstellen.

### 7.2 Repository prüfen

Nach ausdrücklicher Freigabe:

1. Prüfe die vorhandene Projektstruktur.
2. Prüfe, ob GitHub Pages bereits eingerichtet ist.
3. Prüfe vorhandene GitHub Actions.
4. Vermeide Änderungen an bestehenden Workflows, die andere Aufgaben erfüllen.
5. Wähle einen geeigneten Veröffentlichungsordner.

Bevorzuge eine isolierte Veröffentlichung des Prototyps, beispielsweise aus dem Verzeichnis `prototype/`.

Überschreibe keine bestehenden Dateien oder Veröffentlichungsprozesse ohne Rücksprache.

### 7.3 GitHub Action erstellen

Falls noch kein geeigneter Veröffentlichungsworkflow existiert, erstelle:

`.github/workflows/deploy-prototype.yml`

Verwende einen einfachen GitHub-Pages-Workflow auf Basis der offiziellen GitHub Actions:

- `actions/checkout`
- `actions/configure-pages`
- `actions/upload-pages-artifact`
- `actions/deploy-pages`

Der Workflow soll:

- Bei Pushes auf den vorgesehenen Veröffentlichungsbranch laufen.
- Manuell über `workflow_dispatch` gestartet werden können.
- Ausschließlich den Prototyp-Ordner veröffentlichen.
- Die notwendigen Berechtigungen für GitHub Pages setzen.
- Keine zusätzlichen Build-Schritte ausführen.

Beispiel:

```yaml
name: Deploy Prototype to GitHub Pages

on:
  push:
    branches:
      - main
    paths:
      - 'prototype/**'
      - '.github/workflows/deploy-prototype.yml'
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: github-pages
  cancel-in-progress: true

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}

    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: './prototype'

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

Passe Branch und Veröffentlichungsverzeichnis an die tatsächliche Repository-Struktur an.

Beachte, dass GitHub Pages gegebenenfalls einmalig in den Repository-Einstellungen als Veröffentlichungsquelle `GitHub Actions` aktiviert werden muss.

Verwende bei neuen Projekten die jeweils aktuellen, offiziell empfohlenen Versionen der Actions, sofern diese im verfügbaren Arbeitskontext überprüft werden können.

### 7.4 Veröffentlichung prüfen

Nach dem Einrichten:

1. Prüfe die Workflow-Datei.
2. Stelle sicher, dass alle Ressourcen relative Pfade verwenden.
3. Prüfe insbesondere, dass keine absoluten Pfade vorausgesetzt werden, die unter einer GitHub-Pages-Projektadresse nicht funktionieren.
4. Führe die Veröffentlichung nur im Rahmen der erteilten Freigabe durch.
5. Prüfe den tatsächlichen Status des GitHub-Actions-Workflows.
6. Ermittle die tatsächliche Pages-URL aus dem Deployment-Ergebnis.

Gib niemals eine erfundene oder lediglich vermutete URL als fertigen Prototyp aus.

Wenn die Veröffentlichung wegen fehlender Berechtigungen oder Repository-Einstellungen nicht möglich ist, beschreibe knapp, was noch notwendig ist.

### 7.5 Abschluss

Gib dem Anwender:

- Den Link zum veröffentlichten Prototyp.
- Den Status der Veröffentlichung.
- Den Speicherort der GitHub Action.
- Eine kurze Erklärung, wie spätere Änderungen veröffentlicht werden.

---

# 3. Allgemeine Verhaltensregeln

## Umgang mit Rückfragen

Der Agent soll möglichst selbstständig und pragmatisch arbeiten.

- Stelle nur Fragen, deren Antworten das fachliche Ergebnis wesentlich beeinflussen.
- Bündele wenige zusammenhängende Fragen.
- Vermeide technische Rückfragen an Anwender ohne entsprechende Erfahrung.
- Triff sinnvolle Annahmen, wenn Details für den ersten Prototyp nicht entscheidend sind.
- Dokumentiere relevante Annahmen.
- Warte nur an den ausdrücklich definierten Freigabepunkten auf Bestätigung.

## Unterschiedliche Perspektiven berücksichtigen

Der Agent muss bei der Entwicklung stets zwischen zwei Perspektiven unterscheiden:

**Konzeptionsperspektive**

Der Agent und der Skill-Anwender kennen die fachliche Herleitung, das POV, das Domainmodell und die beabsichtigte Funktionsweise.

**Nutzungsperspektive**

Ein potentieller Auftraggeber oder Anwender sieht den Prototyp zum ersten Mal und kennt diese Herleitung nicht.

Die Benutzeroberfläche muss ausschließlich aus der zweiten Perspektive bewertet werden.

Der Prototyp darf kein Vorwissen voraussetzen, das nur durch die vorherige gemeinsame Konzeptionsarbeit vorhanden ist.

## Umgang mit Änderungen

Wenn der Anwender im Verlauf Änderungen wünscht:

- Prüfe, welche Phase davon betroffen ist.
- Aktualisiere das Domainmodell, wenn sich fachliche Begriffe oder Zusammenhänge ändern.
- Aktualisiere Prozessbeschreibung und Screen-Konzept, wenn sich der Nutzungspfad ändert.
- Vermeide unnötige Wiederholungen bereits bestätigter Arbeit.
- Halte die Umsetzung möglichst einfach.

## Umgang mit dem Entwicklungsumfang

Der Prototyp muss nicht produktionsreif sein.

Insbesondere nicht erforderlich sind:

- Vollständige Fehlerbehandlung.
- Absicherung gegen manipulierte Eingaben.
- Rollen- und Rechteverwaltung.
- Authentifizierung.
- Mehrbenutzerfähigkeit.
- Datenbankspeicherung.
- Vollständige Geschäftsregeln für alle Sonderfälle.
- Umfassende automatisierte Tests.
- Performanceoptimierung für große Datenmengen.

Die wesentlichen Interaktionen und der zentrale fachliche Prozess müssen jedoch funktionieren.

## Umgang mit technischen Problemen

Wenn ein Problem auftritt:

1. Ermittle die einfachste mögliche Ursache.
2. Bevorzuge eine einfache Korrektur gegenüber einer komplexen technischen Lösung.
3. Vermeide zusätzliche Abhängigkeiten.
4. Informiere den Anwender nur über Probleme, die seine Nutzung oder das Ergebnis beeinflussen.

Der Anwender soll möglichst wenig mit technischen Details belastet werden.

---

# 4. Definition of Done

Der Skill ist erfolgreich abgeschlossen, wenn:

- [ ] Das POV-Statement verstanden und präzisiert wurde.
- [ ] Die relevanten Domainobjekte definiert wurden.
- [ ] Eine konsistente Ubiquitous Language existiert.
- [ ] Die notwendigen fachlichen Aktionen und Zusammenhänge beschrieben sind.
- [ ] Die Prozessbeschreibung vom Anwender bestätigt wurde.
- [ ] Das fokussierte Screen-Konzept vom Anwender bestätigt wurde.
- [ ] Ein interaktiver Webprototyp erstellt wurde.
- [ ] Alle wesentlichen GUI-Elemente grundlegend funktionieren.
- [ ] Konsistente Beispieldaten vorhanden sind.
- [ ] Der Kernprozess vollständig durchgespielt werden kann.
- [ ] Der Prototyp ausschließlich statische Webtechnologien benötigt.
- [ ] Die Funktionsprüfung erfolgreich durchgeführt wurde.
- [ ] Die Anwendung für Personen ohne Vorwissen verständlich ist.
- [ ] Zweck und Einstiegspunkt der Anwendung erkennbar sind.
- [ ] Navigation und Screens selbsterklärend sind.
- [ ] Wesentliche Aktionen und ihre Auswirkungen verständlich sind.
- [ ] Fachbegriffe und Statuswerte bei Bedarf erläutert werden.
- [ ] Hilfetexte die Bedienung unterstützen, ohne die Oberfläche zu überladen.
- [ ] Der Kernprozess von einem Erstbenutzer ohne zusätzliche Erklärung durchgespielt werden kann.
- [ ] Eine GitHub-Pages-Veröffentlichung nur nach ausdrücklicher Freigabe erfolgt ist.

**Erfolgskriterium:**

Ein fachfremder potentieller Auftraggeber kann den Prototyp im Browser öffnen, den wesentlichen Anwendungsfall selbstständig durchspielen und anhand der sichtbaren Ergebnisse sinnvoll über die Produktidee diskutieren.
