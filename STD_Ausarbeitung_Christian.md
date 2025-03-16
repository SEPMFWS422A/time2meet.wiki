# Ausarbeitung des Projekts (Softwaretesting & DevOps)

## Reviews / Qualitätssicherung
Im Rahmen der Qualitätssicherung wurden verschiedene Code-Reviews durchgeführt, um die Stabilität und Funktionalität des Projekts sicherzustellen. Nachfolgend werden die durchgeführten Reviews aufgelistet sind einige der durchgeführten Reviews aufgelistet:

* E2E-Test für Login-Seite – [#52](https://github.com/SEPMFWS422A/time2meet/issues/52)  
Review abgeschlossen: Prüfung der Implementierung auf Funktionalität und Logik.

* E2E Test für die Registrierungsseite [#53](https://github.com/SEPMFWS422A/time2meet/issues/53)  
Review abgeschlossen: Prüfung der Implementierung auf Funktionalität und Logik.  

* Handy Ansicht für den Kalender [#80](https://github.com/SEPMFWS422A/time2meet/issues/80)  
Review abgeschlossen: Überprüfung der Implementierung auf Funktionalität. Verbesserungsvorschläge wurden gegeben, und erkannte Fehler wurden mithilfe von Screenshots dokumentiert.

* Handy Ansicht für die Listen in der Homepage [#81](https://github.com/SEPMFWS422A/time2meet/issues/81)   
Review abgeschlossen: Überprüfung der Implementierung auf Funktionalität. Verbesserungsvorschläge wurden gegeben, und erkannte Fehler wurden mithilfe von Screenshots dokumentiert.

* Handy Ansicht für die Navbar [#82](https://github.com/SEPMFWS422A/time2meet/issues/82)  
Review abgeschlossen: Überprüfung der Implementierung auf Funktionalität. Verbesserungsvorschläge wurden gegeben, und erkannte Fehler wurden mithilfe von Screenshots dokumentiert.

* Einzelne Gruppenansicht [#107](https://github.com/SEPMFWS422A/time2meet/issues/107)  
Review abgeschlossen: Überprüfung der Implementierung auf Funktionalität. Verbesserungsvorschläge wurden gegeben, und erkannte Fehler wurden mithilfe von Screenshots dokumentiert.

* Umfrage zur Zeitfindung [#120](https://github.com/SEPMFWS422A/time2meet/issues/120)  
Review abgeschlossen: Überprüfung der Implementierung auf Funktionalität. Verbesserungsvorschläge wurden gegeben, und erkannte Fehler wurden mithilfe von Screenshots dokumentiert.

* Verschiedene Uhrzeiten für Daten auswählen [#121](https://github.com/SEPMFWS422A/time2meet/issues/121)  
Review abgeschlossen: Überprüfung der Implementierung auf Funktionalität. Verbesserungsvorschläge wurden gegeben, und erkannte Fehler wurden mithilfe von Screenshots dokumentiert.

* Create Endpoints for Event [#100](https://github.com/SEPMFWS422A/time2meet/issues/100)  
Review abgeschlossen: Überprüfung der Implementierung auf Funktionalität. Verbesserungsvorschläge wurden gegeben, und erkannte Fehler wurden mithilfe von Screenshots dokumentiert.

* Create Endpoints for Event [#152](https://github.com/SEPMFWS422A/time2meet/issues/152)  
Review abgeschlossen: Überprüfung der Implementierung auf Funktionalität und Logik.

## Unit Tests 

Um die Stabilität und Funktionalität einzelner Komponenten sicherzustellen, wurden verschiedene Unit-Tests implementiert und überprüft. Nachfolgend eine Übersicht der durchgeführten Tests:

* Unit Test für den POST Survey Endpoint [#153](https://github.com/SEPMFWS422A/time2meet/issues/153)  
Test erfolgreich: Überprüfung der Authentifizierung mit gültigen und ungültigen Anmeldeinformationen, Validierung der Eingaben sowie das Entfernen von Duplikaten und das Hinzufügen des Erstellers bei den Teilnehmenden.

* Unit Tests for Profile Picture Upload [#160](https://github.com/SEPMFWS422A/time2meet/issues/160)  
Test erfolgreich: Überprüfung der Authentifizierung mit gültigen und ungültigen Anmeldeinformationen, Validierung der Eingaben.

* Unit Test for SurveyHelper Method [#166](https://github.com/SEPMFWS422A/time2meet/issues/166)  
Test erfolgreich: Überprüfung der Funktionalitäten wie z. B. das Zusammenfügen der Eingaben oder das Formatieren von Eingaben

* Unit-Tests für die Post-Methoden von Upload A 'ProfilePicture' und 'Post a Survey' im Frontend. Der commit wurde im Ticket [#164](https://github.com/SEPMFWS422A/time2meet/issues/164) gemacht.
  - [1e4ca51](https://github.com/SEPMFWS422A/time2meet/commit/1e4ca51ca6eef70e81f0476d90a0163633a705f7) | Unit-Tests für die Post-Methoden von 'Upload A ProfilePicture' und 'Post a Survey' im Frontend hinzugefügt.

## Integration Tests

Zur Sicherstellung der korrekten Zusammenarbeit verschiedener Module und Komponenten wurden mehrere Integration-Tests durchgeführt. Nachfolgend eine Übersicht der durchgeführten Tests:

* Integrationstest für POST /api/surveys erstellen [#171](https://github.com/SEPMFWS422A/time2meet/issues/171) (Backend ↔ Datenbank)     
Test erfolgreich: Erfolgreiche Erstellung einer Umfrage, Validierungsfehler bei fehlerhaften Daten, Fehler bei fehlender Benutzer-ID 

* Integrationstest für POST /api/user/[id]/uploadProfilePic erstellen [#178](https://github.com/SEPMFWS422A/time2meet/issues/178) (Backend ↔ Datenbank)     
Test erfolgreich: Erfolgreiches hochladen eines Profilbilds, Validierungsfehler bei fehlerhaften Daten, Fehler bei fehlender Benutzer-ID 

## End-to-End Tests

Die E2E-Tests überprüfen den gesamten Ablauf zentraler Funktionen aus Sicht des Nutzers. Dabei werden verschiedene Interaktionen im System getestet, um sicherzustellen, dass alle Komponenten zusammen fehlerfrei funktionieren.

* Statischen Kalender Testen e2e [#20](https://github.com/SEPMFWS422A/time2meet/issues/20) (Zusammen erstellt mit: Mohamed, Ileana und Finn)  
Test erfolgreich: Login des Benutzers und Wechsel der Ansichten im Kalender.

* E2E Test for Uploading a Profile Picture [#167](https://github.com/SEPMFWS422A/time2meet/issues/167) 
Test erfolgreich: Der Benutzer kann sich erfolgreich einloggen, zu den Profileinstellungen navigieren, ein Profilbild hochladen und die Seite wird nach dem Upload korrekt neu geladen.

