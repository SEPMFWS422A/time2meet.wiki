# Reviews / Qualitätssicherung
Für die Qualitätssicherung wurden im Projekt regelmäßige Code-Reviews durchgeführt, um die Code-Qualität zu gewährleisten und Best Practices einzuhalten. Im Folgenden werden die Tickets aufgelistet, zu denen ich ein Code-Review durchgeführt habe:
* Handy Ansicht für die Modals [#79](https://github.com/SEPMFWS422A/time2meet/issues/79)
  Review abgeschlossen: Ich konnte keine Fehler mehr feststellen, und alles funktionierte wie erwartet.
* Handy Ansicht für Profile verwalten [#79](https://github.com/SEPMFWS422A/time2meet/issues/79)
  Review abgeschlossen: Ich hatte noch eine Empfehlung im Code angesprochen und das wurde umgesetzt.
* Handyansicht zur Umfragenerstellung [#123](https://github.com/SEPMFWS422A/time2meet/issues/123)
  Review abgeschlossen: Ich konnte keine Fehler mehr feststellen, und alles funktionierte wie erwartet.
* Erstellen einer Datenbank [#21](https://github.com/SEPMFWS422A/time2meet/issues/21)
  Review abgeschlossen



# E2E Tests:
* Statischen Kalender Testen e2e [#20](https://github.com/SEPMFWS422A/time2meet/issues/20) (Zusammen erstellt mit: Mohamed, Ileana und Chris)  
  - Commit: [f22e18c](https://github.com/SEPMFWS422A/time2meet/commit/f22e18c9e77c462b940ccf5f776ec5d1ef77bdc2), Anteil am Commit: 25% | Wechseln der Ansichten
* E2E Test für die Gruppenliste: Ticket [#185](https://github.com/SEPMFWS422A/time2meet/issues/185) bzw [#184](https://github.com/SEPMFWS422A/time2meet/issues/184) Commits: [df53357](https://github.com/SEPMFWS422A/time2meet/commit/df5335725fa3dc722c43e2c7a50dcf55009a0e44) & [c78c1c7](https://github.com/SEPMFWS422A/time2meet/commit/c78c1c7f5192c457bc24c16a30d6a61b22477467) --> Ausversehen 2 Tickets erstellt
1. Testcase: Ein Nutzer loggt sich in die App ein, navigiert zur Startseite und möchte eine neue Gruppe erstellen. Dazu klickt er auf den Button „Neue Gruppe erstellen“, woraufhin sich ein Modal öffnet, in dem er den Gruppennamen und die Beschreibung eingeben kann. Da er den Gruppennamen vergisst, aber eine Beschreibung eingibt, versucht er die Gruppe zu erstellen. Eine Fehlermeldung weist ihn darauf hin, dass der Gruppenname erforderlich ist. Nachdem er den Namen ergänzt hat, erstellt er die Gruppe erfolgreich, überprüft, ob sie in der Liste erscheint, und markiert sie anschließend als Favorit.
2. Testcase: Wenn keine Gruppen vorhanden sind, soll die Fehlermeldung "Du bist noch in keiner Gruppe angezeigt werden."
*E2E Test für die Surveyliste: Ticket [#186](https://github.com/SEPMFWS422A/time2meet/issues/186) Commit: [d960657](https://github.com/SEPMFWS422A/time2meet/commit/d960657e2e02cd5deb3024c1d0b306a79d60d9fe#diff-412995ec8082aec11493015d1ddd575287c932864e9b271158d0acfee2bd48b2)
1. Testcase: Ein Nutzer loggt sich in die App ein, navigiert zur Startseite und möchte eine neue Umfrage erstellen. Dazu klickt er auf den Button „Umfrage erstellen“, woraufhin sich ein Modal öffnet, in dem er den Titel, Beschreibung, Ort, mehrere Aktivitäts-Optionen, Tage aus dem Kalender und Uhrzeiten eingeben kann. Dann erstellt er die Umfrage erfolgreich.

# Integration Tests:
* Delete Survey Integration Test: Ticket [#182](https://github.com/SEPMFWS422A/time2meet/issues/182)
  - Hier habe ich darauf geachtet, dass jeder Case von dem API Endpunkt abgedeckt wird.
* 

# Unit Tests:
* Unit Test zur ausgelagerte fetchSurveys Methode: Ticket [#183](https://github.com/SEPMFWS422A/time2meet/issues/183)
* Unit Test zur Grouplist Komponente: Ticket [#187](https://github.com/SEPMFWS422A/time2meet/issues/187)
* Unit Test zur Survey DELETE API: Ticket [#152](https://github.com/SEPMFWS422A/time2meet/issues/152)



