# Ausarbeitung des Projekts

## Projektmanagement und Zusammenarbeit:
* Aktive Teilnahme an wöchentlichen Teammeetings. Dabei habe ich meine Aufgaben und Fortschritte präsentiert, Unterstützung bei Kollegen angeboten, mich regelmäßig mit dem Team abgestimmt sowie konstruktive Ideen und Lösungsvorschläge eingebracht.
* Teilnahme an Kundengesprächen zur Produktbewertung. Auf Grundlage des Kundenfeedbacks habe ich bestehende Funktionen angepasst und optimiert.
* Verwendung von GitHub zur Aufgabenverwaltung: Ich habe Tickets im GitHub-Repository erstellt, bearbeitet und deren Status regelmäßig aktualisiert, um den Entwicklungsprozess transparent und strukturiert zu gestalten.
* Pair Programming und Zusammenarbeit:
Ich war regelmäßig beim Pair Programming dabei. Durch das gemeinsame Arbeiten an Code habe ich nicht nur meine eigenen Fähigkeiten verbessert, sondern auch aktiv zur Lösungsfindung beigetragen. Dabei habe ich Best Practices geteilt, Bugs behoben und alternative Lösungsansätze diskutiert. Der enge Austausch hat dazu beigetragen, die Codequalität zu verbessern und den Entwicklungsprozess effizienter zu gestalten.

### Von mir Erstellten Tickets im Projekt:
* Statischen Kalender Testen e2e [#20](https://github.com/SEPMFWS422A/time2meet/issues/20)
* AddEventModal e2e Tests [#60](https://github.com/SEPMFWS422A/time2meet/issues/60)
* Breite des Kalenders anpassen [#72](https://github.com/SEPMFWS422A/time2meet/issues/72)
* Handy Ansicht für die Homepage [#78](https://github.com/SEPMFWS422A/time2meet/issues/78)
* Handy Ansicht für die Modals [#79](https://github.com/SEPMFWS422A/time2meet/issues/79)
* Handy Ansicht für den Kalender [#80](https://github.com/SEPMFWS422A/time2meet/issues/80)
* Handy Ansicht für die Listen in der Homepage [#81](https://github.com/SEPMFWS422A/time2meet/issues/81)
* Handy Ansicht für die Navbar [#82](https://github.com/SEPMFWS422A/time2meet/issues/82)
* Handy Ansicht für Loginpage [#83](https://github.com/SEPMFWS422A/time2meet/issues/83)
* Handy Ansicht für die Sign-up page [#84](https://github.com/SEPMFWS422A/time2meet/issues/84)
* Handy Ansicht für die Profilverwalten page [#85](https://github.com/SEPMFWS422A/time2meet/issues/85)
* Handy Ansicht für die Umfragen / Teilnahme [#86](https://github.com/SEPMFWS422A/time2meet/issues/86)
* Unit Test für den POST Survey Endpoint [#153](https://github.com/SEPMFWS422A/time2meet/issues/153)
* Unit Tests for Profile Picture Upload [#160](https://github.com/SEPMFWS422A/time2meet/issues/160)
* Unit Test for SurveyHelper Method [#166](https://github.com/SEPMFWS422A/time2meet/issues/166)
* E2E Test for Uploading a Profile Picture [#167](https://github.com/SEPMFWS422A/time2meet/issues/167)
* Integrationstest für POST /api/surveys erstellen [#171](https://github.com/SEPMFWS422A/time2meet/issues/171)
* Integrationstest für POST /api/user/[id]/uploadProfilePic erstellen [#178](https://github.com/SEPMFWS422A/time2meet/issues/178)

## Technische Beiträge:

### Direkte Commits ohne Tickets

* [b82fe1e](https://github.com/SEPMFWS422A/time2meet/commit/b82fe1edbada37239a02e3b08dd9e90f756795a4) Anteil am Commit: 100% | Änderungen an dem Layout der Main-Page

### Eigenständig bearbeitete Tickets bzw. Commits im Bereich Software Engineering:

* Ticket [#24](https://github.com/SEPMFWS422A/time2meet/issues/24): Ein Modal-Fenster soll sich öffnen, sodass man Events/Termine in seinem Kalender eintragen kann.
  - [eb83b02](https://github.com/SEPMFWS422A/time2meet/commit/eb83b0204a73fdf1337087f3c0e1b1d8ce1c4865) Anteil am Commit: 100% | Wiederverwendbare Modal Komponente für das Projekt & Event Context für den damaligen Stand (ohne datenbank) | Eventform erstellt
  - [798c30f](https://github.com/SEPMFWS422A/time2meet/commit/798c30fd6157032b85c05ca13fa1f78ec6f4dca4) Anteil am Commit: 100% | Ungültige Startzeit & Endzeit Bug behoben | Bei 'Allday' Events soll nur das Datum hinzugefügt werden | Layout Anpassung
  - [6faba70](https://github.com/SEPMFWS422A/time2meet/commit/6faba703da6ab69b54f9494276718a7b20bced60) Anteil am Commit: 100% | Layout Anpassung

* Ticket [#72](https://github.com/SEPMFWS422A/time2meet/issues/72): Breite des Kalenders anpassen.
  - [b9aeb5d](https://github.com/SEPMFWS422A/time2meet/commit/b9aeb5d1a3dad429a2f12672215cb97c81913a20) Anteil am Commit: 100% | Horizontales Scrollen beheben
* Ticket [#76](https://github.com/SEPMFWS422A/time2meet/issues/76): Profilbild darf nur Bildformate unterstützen
  - [5dd1363](https://github.com/SEPMFWS422A/time2meet/commit/5dd13639a3bd2200994d4446aa4f70328c1fe7d2) Anteil am Commit: 100% | Profilbild Pfad hochladen damit der Benutzer ein Profilbild haben kann
  - [74692a9](https://github.com/SEPMFWS422A/time2meet/commit/74692a9fb464c3126358281910c700f3008045e0) Anteil am Commit: 100% | Profilbilder als base46string in der Datenbank speichern und lokalen Ordner entfernen

* Ticket [#79](https://github.com/SEPMFWS422A/time2meet/issues/79): Handy Ansicht für die Modale
  - [c4f588f](https://github.com/SEPMFWS422A/time2meet/commit/c4f588f97678cb8b5095c24411be6e5b4c5602ba) Anteil am Commit: 100% | Anpassungen an den Modals

* Ticket [#83](https://github.com/SEPMFWS422A/time2meet/issues/83): Handy Ansicht für Loginpage
  - [918f0a1](https://github.com/SEPMFWS422A/time2meet/commit/918f0a14ee71187b98f8550e3002ce11222f47da) Anteil am Commit: 100% | Kleine Anpassungen für die Handy Ansicht

* Ticket [#85](https://github.com/SEPMFWS422A/time2meet/issues/85): Handy Ansicht für die Profilverwalten page
  - [94db6bf](https://github.com/SEPMFWS422A/time2meet/commit/94db6bf3e593fd5734190cfa3f3967ddeed4cb0e) Anteil am Commit: 100% | Anpassungen für die Handy ansicht
  - [d0018c5](https://github.com/SEPMFWS422A/time2meet/commit/d0018c501928d3adee7dd4b897d20cbd2a5fd236) Anteil am Commit: 100% | Labels wurden Überarbeitet.

* Ticket [#131](https://github.com/SEPMFWS422A/time2meet/issues/131): Post API für Umfrage erstellen
  - [1826c60](https://github.com/SEPMFWS422A/time2meet/commit/1826c6098600163afa6a194cdc20c0aefa2699e9) Anteil am Commit: 100% | Post Endpunkt erstellt, Validierung der Inputs durch Joi-Modul

* Ticket [#132](https://github.com/SEPMFWS422A/time2meet/issues/132): Anbindungs ans Frontend der Post API für Umfrage erstellen
  - [f27cd53](https://github.com/SEPMFWS422A/time2meet/commit/f27cd53d8e7e6532dec62ae28af5fdffcda03511) Anteil am Commit: 100% |  Childkomponenten können nun Daten an die Parentkomponente schicken
  - [70e9a30](https://github.com/SEPMFWS422A/time2meet/commit/70e9a30b5e5c3a6ac8e246034520e2c4e23369a1) Anteil am Commit: 100% | Verbindung zum "Post Survey"-Endpunkt der API herstellen, Datumsobjekte für den Request-Body formatieren (Survey Helper Service erstellt), Daten aus der Terminplanungs- und Multiple-Choice-Komponente in einem einzigen Request-Body für die API zusammenführen


### Tickets bzw. Commits an denen ich mit gearbeitet habe:

* Ticket [#6](https://github.com/SEPMFWS422A/time2meet/issues/6): Statischer Kalender #6
  - [6adc183](https://github.com/SEPMFWS422A/time2meet/commit/6adc18373b2176661c0d32052e0d054e01c0f47b) Anteil am Commit: 33% (Zusammen mit Moe und Finn erstellt) | Fullcalendar libary hinzugefügt und einen Kalender erstellt

* Ticket [#80](https://github.com/SEPMFWS422A/time2meet/issues/80): Handy Ansicht für den Kalender #80
  - [dbed533](https://github.com/SEPMFWS422A/time2meet/commit/dbed5339e6ce6ad02924072590d6d59d52158a4b) Anteil am Commit: 50% (Zusammen mit Finn gemacht) | 3 Tage Ansicht und Responsive headerToolbar hinzugefügt

* Ticket [#87](https://github.com/SEPMFWS422A/time2meet/issues/87): Umfrage als Nutzer erstellen #87
  - [d93b631](https://github.com/SEPMFWS422A/time2meet/commit/d93b63162767e92ea98de8b29213f2734fed1783) Anteil am Commit: 33% (Zusammen mit Ileana und Finn erstellt) | Erstes Design der Umfrage-Erstellung, Formfelder hinzugefügt, Grundlegende Struktur erstellt

* Ticket [164](https://github.com/SEPMFWS422A/time2meet/issues/164) Refactoring – API-Methoden auslagern und testbar machen (Ticket von Finn und mir)
  - [ae936b9](https://github.com/SEPMFWS422A/time2meet/commit/ae936b904e8ee901790810405db6d0094027b562) Anteil am Commit: 100% | Die Post Survey-Methode wurde gekapselt, ein neuer Ordner wurde erstellt, neue Schnittstelle für das Umfrage-Posting
  - [0c8a8f1](https://github.com/SEPMFWS422A/time2meet/commit/0c8a8f1411f1db961999b0c5e2ca02693cc91d55) Anteil am Commit: 100% | Ordner und Dateien für die Post Survey-Methode aktualisieren
  - [c9c81fb](https://github.com/SEPMFWS422A/time2meet/commit/c9c81fb0eafca07f1ddb6b900707434b189e08f9) Anteil am Commit: 100% | Die Post Profile Picture-Methode wurde gekapselt, Ein neuer Ordner wurde erstellt, Ordner und Dateien für die Post Survey-Methode aktualisiert, Cypress E2E-Test angepasst
























