# Projektmanagement und Zusammenarbeit:

- Teilnahme an Weekly Meeting, bei denen wichtige Themen wie technische Herausforderungen und Kundenanforderungen besprochen wurden. Ich habe aktiv zur Diskussion beigertragen, indem ich technische Lösungen für Probleme vorgeschlagen und offene Fragen zu Anforderungen geklärt.
- Beteiligung an Kunden-Review Terminen. Basierend auf dem Kundenfeedback habe ich Anpassungen an bestehenden Features vorgenommen.
- Teilnahme an Retrospektive Meeting am 05.03.2025: Während der Retrospektiven habe ich mit meine Kommilitonen Herausforderungen aus dem letzten Sprint analysiert, Verbesserungsvorschläge eingebracht und gemeinsam mit dem Team maßnahmen zur Prozessoptimierung definiert.
- Nutzung von Github zur Verwaltung von Aufgaben: Ich habe Tickets in unserem Github Repository erstellt und bearbeitet, um den Entwicklungsprozess strukturiert zu halten. Zudem habe ich den Status von Aufgaben regelmäßig aktualisiert und durch aktive Zusammenarbeit und Diskussionen in Team Meetings sichergestellt, dass die Anforderungen realistish umsetzbar sind.

# Teilnahme am Workshop: Führung, Feedback und Verhandlung

Ich habe an dem Workshop am 26.02.2025 teilgenommen, der sich mit Führungskompetenzen, effektivem Feedback nach der Kim-Scott_Methode und Verhandlungstechniken beschäftigte.

- Führung: Ich habe gelernt, wie man als Entwickler nicht nur technische, sondern auch zwischenmenschliche Verantwortung übernimmt, um effektiver mit Teammitgliedern und Stakeholdern zu kommunizieren.
- Feedback: Der Schwerpunkt lag auf Radical Candor, einer Methode für ehrliches, aber empathisches Feedback. Ich habe durch Simulationen Techniken erlernt, um konstruktive Kritik zu geben und anzunehmen, ohne die zwischenmenschliche Beziehung zu belasten.
- Verhandlung: Im Workshop wurden Strategien für erfolgreiche Verhandlungen in Proekten und im Arbeitsalltag vermittelt, zum Beispiel das Finden von Win-Win Lösung und das ordentlich kommunizieren.

# Entwicklung und Technische Beiträge:

## Eigene Tickets

1. **Ticket [#104](https://github.com/SEPMFWS422A/time2meet/issues/104):** Implementierung von API-Endpunkten zur Verwaltung von Gruppen, einschließlich Abruf der Gruppendaten, Erstellung neuer Gruppen, Aktualisierung von Gruppendetails, Hinzufügen von Mitgliedern sowie der Vergabe und Verwaltung von Administratorrechten.
   Commits:

   - **[ba6101b](https://github.com/SEPMFWS422A/time2meet/commit/ba6101bd0c5dd77201bd689bde14fdacaec5d924):** Implementierung group API Endpunkt.
   - **[1cf1faf](https://github.com/SEPMFWS422A/time2meet/commit/1cf1fafa68477f188865f5bda4b3f77f34154c17):** Überarbeitung des Codes basierend auf Review Feedback.
   - **[540ea4c](https://github.com/SEPMFWS422A/time2meet/commit/540ea4c9b9517585b3567474fdf0560efb94bd44)** und **[7d56e80](https://github.com/SEPMFWS422A/time2meet/commit/7d56e8073c5e3b90b6e70c44a1dafc4c4523644e):** Aktualisierung von Datei 'src/app/api/groups/[id]/route.ts'.
   - **[7d56e80](https://github.com/SEPMFWS422A/time2meet/commit/7d56e8073c5e3b90b6e70c44a1dafc4c4523644e):** Weitere Aktualisierung von Datei 'src/app/api/groups/[id]/route.ts'.

2. **Ticket [#49](https://github.com/SEPMFWS422A/time2meet/issues/49):** Implementierung einer Login Seite, die Nutzern eine intuitive und funktionale Möglichkeit bietet, sich in der Anwendung anzumelden. Verwendung der **shadcn/UI Library** für UI Komponenten wie Input Felder, Labels und Button.
   Commits:

   - **[bd0a94c](https://github.com/SEPMFWS422A/time2meet/commit/bd0a94c9c457a4e676069c97936081c75dd7941b)**

3. **Ticket [#50](https://github.com/SEPMFWS422A/time2meet/issues/50):** Implementierung einer Registrierungsseite, die es neuen Nutzern ermöglicht, ein Konto zu erstellen.
   Commits:

   - **[e5a7aab](https://github.com/SEPMFWS422A/time2meet/commit/e5a7aab4e2fc904aa544d0b95ec49e72a4f57d95)**

4. **Ticket [#54](https://github.com/SEPMFWS422A/time2meet/issues/54):** Implementierung der Backend Logik für die Login Seite, um Benutzeranmeldungen zu verarbeiten. Der Fokus lag auf der Validierung von Benutzeranmeldedaten sowie einer sicheren und effizienten Fehlerbehandlung basierend auf statische Users Daten. Das Ziel hier war es, eine MVP zu entwickeln um die in dem ersten Kundentermin zu präsentieren.
   Commits:

   - **[f57c403](https://github.com/SEPMFWS422A/time2meet/commit/f57c403132e3c8ed164b0c5a2e90c47a55a41994)**

5. **Ticket [#55](https://github.com/SEPMFWS422A/time2meet/issues/55):** Implemetierung der Backend Logik für die Registrierungsseite, um neue Benutzer zu validieren und zu registrieren. Der Fokus lag auf der Datenvalidierung, Fehlerbehandlung und Speicherung der Benutzerdaten in dem users.json Datei. Wie bei Ticket #54 wurde diese Ticket implementiert für MVP.
   Commits:

   - **[0ee97e8](https://github.com/SEPMFWS422A/time2meet/commit/0ee97e86ecd6618fb1edd3723561d8b9aa1b707f)**

6. **Ticket [#71](https://github.com/SEPMFWS422A/time2meet/issues/71):** Behebung eines Darstellungsfehlers im Kalender, bei dem Zeilenumbrüche in den Event Beschreibungen nicht korrekt angezeigt wurden. Zusätzlich wurden kleinere Anpassungen an der Darstellung von Events vorgenommen, um zwischen ganztägige und zeitbasierte Events zu unterscheiden.
   Commits:

   - **[df2cda5](https://github.com/SEPMFWS422A/time2meet/commit/df2cda511900895afb03589b07250c4ab8fd635d)**

7. **Ticket [#77](https://github.com/SEPMFWS422A/time2meet/issues/77):** Nach Rückmeldung des Kunden im ersten Review Termin wurde die Farbe für zeitdefinierte Events angepasst, um die visuelle Erfahrung zu verbessern. Statt der bisherigen Farbe sollten diese Events in Magenta Farbe dargestellt werden.
   Commits:

   - **[05a8484](https://github.com/SEPMFWS422A/time2meet/commit/05a8484e254a6fdee15884cc03f3ef658fff3ba3)**

8. **Ticket [#122](https://github.com/SEPMFWS422A/time2meet/issues/122):** Integration der Group API Endpoints in die Gruppenliste Ansicht, um Nutzern eine dynamische und interaktive Anzeige ihrer Gruppen zu ermöglichen. Dabei wurden Funktionen zur Gruppenerstellung, Favoritenverwaltung und Filterung umgesetzt.
   Commits:

   - **[d74d7b6](https://github.com/SEPMFWS422A/time2meet/commit/d74d7b6f81a7847fffce8dccfef8781a22ffbb9c):** Implementierung der Group API in die Gruppenlise Ansicht.
   - **[d97bef3](https://github.com/SEPMFWS422A/time2meet/commit/d97bef3c7a9823f8d1245b38d1a4a00651ca0f19):** Fehlerbehebungen und Verbesserungen umgesetzt.

9. **Ticket [#135](https://github.com/SEPMFWS422A/time2meet/issues/135):** Implementierung einer API zur Speicherung von Umfrageantworten, damit Teilnehmer ihre Antworten abgeben können und diese korrekt in der Datenbank gespeichert werden.
   Commits:

   - **[8406cee](https://github.com/SEPMFWS422A/time2meet/commit/8406ceee14ab11e8a2642cd618dc9ef1690278da)**

10. **Ticket [#109](https://github.com/SEPMFWS422A/time2meet/issues/109):** Implementierung einer vollständigen Authentifizierungslogik mit Registrierung, Login und Logout. Die Authentifizierung erfolgt über JWT-Tokens mit sicherer Speicherung und Validierung.
    Commits:

    - **[e1574bb](https://github.com/SEPMFWS422A/time2meet/commit/e1574bb1621cbf09a43c7398fca2981ec473412f)**

## Kollaborative Tickets

1. **Ticket [#21](https://github.com/SEPMFWS422A/time2meet/issues/21):** Implementierung einer MongoDB Datenbank für die Time2meet Anwendung. Ziel war es, eine stabile Datenbankverbindung herzustellen, die als Grundlage für die Speicherung und Verwaltung von Anwendungsdaten dient. Dieses Ticket wurde gemeinsam mit **Kürsat Darcan** und **Timo Neuhaus** umgesetzt, und die Aufgabenverteilung war gleichmäßig (jeweils **33,3% Anteil**).
   Commits:

   - **[f28372d](https://github.com/SEPMFWS422A/time2meet/commit/f28372d84a78790cbfc96963c7b554484a026ac5):** Erstellung der MongoDB-Verbindungslogik ('mongodb.ts'), um eine sichere Verbindung zwischen der Anwendung und der Datenbank herzustellen. Implementierung eines ersten API Endpunkt ('/api/data.ts'), um die Datenbankverbindung mit statischen Testdaten zu prüfen.
   - **[a5a44c6](https://github.com/SEPMFWS422A/time2meet/commit/a5a44c66571285d8792975fa6d080b4756a650e6):** Kleine Anpassung in dem API Endpunkt ('/api/data.ts').

2. **Ticket [#6](https://github.com/SEPMFWS422A/time2meet/issues/6):** Implementierung eines statischen Kalenders für den MVP Termin. Dabei wurde eine geeignete Lösung für die Kalenderfunktionalität gesucht und schließlich die **Fullcalendar Library** als optimale Wahl identifiziert und in time2meet implementiert. Der Kalender dient als Grundlage für zukünftige Erweiterungen und dynamische Terminverwaltung. Dieses Ticket wurde gemeinsam mit **Finn Katzenberger** und **Christian Huwendiek** umgesetzt, und die Aufgabenverteilung war gleichmäßig (jeweils **33,3% Anteil**).
   Commits:

   - **[6adc183](https://github.com/SEPMFWS422A/time2meet/commit/6adc18373b2176661c0d32052e0d054e01c0f47b):** Recherche und Evaluierung verschiedener Kalenderlösungen, um eine flexible und anpassbare Library für unser Projekt zu finden. Entscheidung für Fullcalendar Library, basierend auf Funktionalität, Anpassbarkeit und Integration in unser Projekt. Integration der Fullcalendar Library in das Projekt und Erstellung eines ersten Kalender Prototyps mit statischen Events in page.tsx
   - **[6a1454e](https://github.com/SEPMFWS422A/time2meet/commit/6a1454eec5f9f75eda4694741f83efadc6f947e3):** Refactoring des Kalenders. Extraktion des Kalenders in eine eigenständige Komponent.

3. Implementierung von Mongoose-Schemas für die wichtigsten Entitäten der Anwendung, um eine strukturierte Speicherung und Verwaltung der Daten in der MongoDB Datenbank zu ermöglichen. Die folgenden Tickets wurden gemeinsam mit **Kürsat Darcan** und **Timo Neuhaus** bearbeitet, wobei jeder einen Anteil von 33,3% hatte:

   - **Ticket [#97](https://github.com/SEPMFWS422A/time2meet/issues/97):** Definition und Implementierung des Benutzer Schemas (User). Commits:
     - **[af0367e](https://github.com/SEPMFWS422A/time2meet/commit/af0367e3328deb7a150d73014db881de21615f8b)**
     - **[649e2c8](https://github.com/SEPMFWS422A/time2meet/commit/649e2c84a5f7e765957746b3362efb1af70cbf19)**
     - **[1015f05](https://github.com/SEPMFWS422A/time2meet/commit/1015f05368055e2ece34866310ea96be8c8de79c)**
   - **Ticket [#99](https://github.com/SEPMFWS422A/time2meet/issues/99):** Definition und Implementierung des Event Schemas (Event). Commits:
     - **[7f58152](https://github.com/SEPMFWS422A/time2meet/commit/7f581520ac8531e454fba992a0b7e5c50f6396b1)**
   - **Ticket [#101](https://github.com/SEPMFWS422A/time2meet/issues/101):** Definition und Implementierung des Umfragen Schemas (Survey). Commits:
     - **[d5c7203](https://github.com/SEPMFWS422A/time2meet/commit/d5c7203a68af9c43d330606792c6a1fae2801aed)**
   - **Ticket [#103](https://github.com/SEPMFWS422A/time2meet/issues/103):** Definition und Implementierung des Gruppen Schemas (Survey). Commits:
     - **[c1c8e92](https://github.com/SEPMFWS422A/time2meet/commit/c1c8e929a695689a893f470aa9587257e93325d0)**

4. **Ticket [#124](https://github.com/SEPMFWS422A/time2meet/issues/124):** Beim Logout konnte der Benutzer durch den Browser Zurück Button wieder auf die vorherige Seite zugreifen und weiterhin Daten einsehen. Dieses Verhalten wurde als **Sicherheitsproblem** identifiziert und in diesem Ticket behoben, sodass Benutzer nach dem Logout komplett ausgeloggt bleiben und keinen Zugriffmehr auf geschützte Inhalte haben. Dieses Ticket wurde gemeinsam mit **Kürsat Darcan** durch Pair Programming bearbeitet, wobei jeder einen Anteil von 50% hat. Commits:
   - **[0fd9568](https://github.com/SEPMFWS422A/time2meet/commit/0fd95687de0796ea9a0ffab097bb282463da446a)**

## Direkte Commits ohne Ticket-Bezug

1. Mob Programming: **[1a44bf1](https://github.com/SEPMFWS422A/time2meet/commit/1a44bf16aa1b8b71612d0dcb6dbe81ebcd67ad58)**, **[c9f2979](https://github.com/SEPMFWS422A/time2meet/commit/c9f2979f285c95ca7e9e6f5aed9d03b3efaa006f)**

2. Commit **[8f4e8cf](https://github.com/SEPMFWS422A/time2meet/commit/8f4e8cf298a7c0462816bfc9c19915165ac09de7):** In diesem Commit wurden die Schema Models angepasst und die Datei **'mongodb.ts'**, die die **MongoDB Library** verwendet, entfernt und durch **'dbConnect.ts'** ersetzt, das stattdessen **Mongoose Library** für die Datenbankverbindung nutzt. Der Grund für diese Änderung war, dass die direkte Verwendung des MongoDB-Clients eine niedrigere Abstraktionsebene bietet und kein Schema Management unterstützt, was zusätzliche Validierungslogik für Datenstruktur erfordert. Zudem kann es passieren, dass bei jeder API Route Anfrage eine neue Verbindung zur Datenbank aufgebaut wird, weil es kein automatisches Verbindungs-Caching vorhanden ist.
   Durch die Umstellung auf Mongoose bietet die Anwendung nun:

   - Ein strukturiertes ORM (Object-Relational Mapping) für die Arbeit mit Datenbankmodellen.
   - Integrierte Datenvalidierung durch Mongoose-Schemas.
   - Verbindungs-Caching, um eine stabiliere Performance und weniger Parallele Datenbankverbindung.

3. Commit **[cc410fe](https://github.com/SEPMFWS422A/time2meet/commit/cc410fe790ce92f33ae49718173a3626c1a06df3):** In diesem Commit wurde der Logout Button zur Navbar hinzugefügt und die Backend Logik für den Logout implementiert. Zusätzlich wurde die Logout-API-Route angebunden, sodass beim klicken auf den Button die Authentifizierung beendet und die JWT Token entfernt wird.
