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
  - Commit: [342803d](https://github.com/SEPMFWS422A/time2meet/commit/342803deff848137b0422607836661853bff1af1), Anteil am Commit: 100%  
Test erfolgreich: Überprüfung der Authentifizierung mit gültigen und ungültigen Anmeldeinformationen, Validierung der Eingaben sowie das Entfernen von Duplikaten und das Hinzufügen des Erstellers bei den Teilnehmenden.

* Unit Tests for Profile Picture Upload [#160](https://github.com/SEPMFWS422A/time2meet/issues/160)
  - Commit: [2aa69a1](https://github.com/SEPMFWS422A/time2meet/commit/2aa69a1857cf139d32c4744a68ea1c5aeb6c2e29), Anteil am Commit: 100%  
  - Commit: [c900e59](https://github.com/SEPMFWS422A/time2meet/commit/c900e59760b06621a69f32c3f85843540f527db6), Anteil am Commit: 100%  
Test erfolgreich: Hochladen eines Bildes, Überprüfung der Authentifizierung mit gültigen und ungültigen Anmeldeinformationen, Validierung der Eingaben.

* Unit Test for SurveyHelper Method [#166](https://github.com/SEPMFWS422A/time2meet/issues/166)  
  - Commit: [8d56911](https://github.com/SEPMFWS422A/time2meet/commit/8d56911146a7d69c998841527962d64dfc6e6588), Anteil am Commit: 100%  
Test erfolgreich: Überprüfung der Funktionalitäten wie z. B. das Zusammenfügen der Eingaben oder das Formatieren von Eingaben

* Unit-Tests für die Post-Methoden von Upload A 'ProfilePicture' und 'Post a Survey' im Frontend. Der commit wurde im Ticket [#164](https://github.com/SEPMFWS422A/time2meet/issues/164) gemacht.
  - [1e4ca51](https://github.com/SEPMFWS422A/time2meet/commit/1e4ca51ca6eef70e81f0476d90a0163633a705f7), Anteil am Commit: 100%  | Unit-Tests für die Post-Methoden von 'Upload A ProfilePicture' und 'Post a Survey' im Frontend hinzugefügt.

## Integration Tests

Zur Sicherstellung der korrekten Zusammenarbeit verschiedener Module und Komponenten wurden mehrere Integration-Tests durchgeführt. Nachfolgend eine Übersicht der durchgeführten Tests:

* Integrationstest für POST /api/surveys erstellen [#171](https://github.com/SEPMFWS422A/time2meet/issues/171) (Backend ↔ Datenbank)  
  - Commit: [1c43c6d](https://github.com/SEPMFWS422A/time2meet/commit/1c43c6d48378f1b71e6a8f14864fa96212ab9e06), Anteil am Commit: 100%      
Test erfolgreich: Erfolgreiche Erstellung einer Umfrage, Validierungsfehler bei fehlerhaften Daten, Fehler bei fehlender Benutzer-ID 

* Integrationstest für POST /api/user/[id]/uploadProfilePic erstellen [#178](https://github.com/SEPMFWS422A/time2meet/issues/178) (Backend ↔ Datenbank)
  - Commit: [fb90df1](https://github.com/SEPMFWS422A/time2meet/commit/fb90df102c0d655549a37dd34041053459ff9abb), Anteil am Commit: 100% 
  - Commit: [582dd96](https://github.com/SEPMFWS422A/time2meet/commit/582dd96808c3959ef0828bb26cb09ab0cd862d85), Anteil am Commit: 100%       
Test erfolgreich: Erfolgreiches hochladen eines Profilbilds, Validierungsfehler bei fehlerhaften Daten, Fehler bei fehlender Benutzer-ID 

## End-to-End Tests

Die E2E-Tests überprüfen den gesamten Ablauf zentraler Funktionen aus Sicht des Nutzers. Dabei werden verschiedene Interaktionen im System getestet, um sicherzustellen, dass alle Komponenten zusammen fehlerfrei funktionieren.

* Statischen Kalender Testen e2e [#20](https://github.com/SEPMFWS422A/time2meet/issues/20) (Zusammen erstellt mit: Mohamed, Ileana und Finn)  
  - Commit: [f22e18c](https://github.com/SEPMFWS422A/time2meet/commit/f22e18c9e77c462b940ccf5f776ec5d1ef77bdc2), Anteil am Commit: 25% | Wechseln der Ansichten
  - Commit: [4bf693b](https://github.com/SEPMFWS422A/time2meet/commit/4bf693bd7f207142110ea60fc0693fc7e53819ec), Anteil am Commit: 100% | Login des Benutzers
Test erfolgreich: Login des Benutzers und Wechsel der Ansichten im Kalender.

* E2E Test for Uploading a Profile Picture [#167](https://github.com/SEPMFWS422A/time2meet/issues/167) 
  - Commit: [b09668a](https://github.com/SEPMFWS422A/time2meet/commit/b09668a4246c0878113973351faf73a22d77ac40), Anteil am Commit: 100%
Test erfolgreich: Der Benutzer kann sich erfolgreich einloggen, zu den Profileinstellungen navigieren, ein Profilbild hochladen und die Seite wird nach dem Upload korrekt neu geladen.

