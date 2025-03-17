# End-to-End Tests

## Eigene Tickets

1. **Ticket [#52](https://github.com/SEPMFWS422A/time2meet/issues/52):** Implementierung von End-to-End Tests für die Sign In Seite, um sicherzustellen, dass die Login Funktionalität reibungslos funktioniert und verschiedene Szenarien korrekt behandelt werden. Diese Tests wurden nach der ersten Implementierung der login Seite (Ticket [#49](https://github.com/SEPMFWS422A/time2meet/issues/49)) und der Backend Logik für die Login Seite (Ticket [#54](https://github.com/SEPMFWS422A/time2meet/issues/54)) erstellt. Commits:

   - **[197a311](https://github.com/SEPMFWS422A/time2meet/commit/197a3117bdee7b2cf132de59b3959c6f1283fad6)**

2. **Ticket [#53](https://github.com/SEPMFWS422A/time2meet/issues/53):** Implementierung von End-to-End Tests für die Registrierungsseite, um sicherzustellen, dass der Registrierungsprozess korrekt funktioniert und verschiedene Fehlerfälle abgefangen werden. Diese Tests wurden nach der ersten Implementierung der Registrierungsseite (Ticket [#50](https://github.com/SEPMFWS422A/time2meet/issues/50)) und der Backend Logik für die Login Seite (Ticket [#55](https://github.com/SEPMFWS422A/time2meet/issues/55)) erstellt. Commits:
   - **[76e46bf](https://github.com/SEPMFWS422A/time2meet/commit/76e46bf26529647bbf4897d4baac100b72875056)**

## Kollaborative Tickets

1. **Ticket [#20](https://github.com/SEPMFWS422A/time2meet/issues/20):** Implementierung von End-to-End Tests für den statischen Kalender, um sicherzustellen, dass die Kalenderdarstellung korrekt funktioniert und die Termine für den festgelegten Zeitraum richtig angezeigt werden. Dieses Tests wurden nach der Erstellung des statischen Kalenders (Ticket [#6](https://github.com/SEPMFWS422A/time2meet/issues/6)) entwickelt, um die vollständige Funktionalität zu überprüfen. Dieses Ticket wurde gemeinsam mit **Finn Katzenberger**, **Christian Huwendiek** und **Ileana Staimann** umgesetzt, und die Aufgabenverteilung war gleichmäßig (jeweils **25% Anteil**). Commits:
   - **[f22e18c](https://github.com/SEPMFWS422A/time2meet/commit/f22e18c9e77c462b940ccf5f776ec5d1ef77bdc2)**

# Integration Tests

1. **Ticket [#168](https://github.com/SEPMFWS422A/time2meet/issues/168):** Implementierung von Integrationstests für die Authentifizierungs APIs, um sicherzustellen, dass die Login und Registrierungsfunktionen zuverlässig arbeiten und Fehlerfälle korrekt behandelt werden. Zwei test Dateien sind implementiert, das erste für login API ('/api/userauth/login') und das zweite für Registrierung API ('/api/userauth/signup'). Zusätzlich habe ich die Testumgebung ('jest.setup.ts') angepasst, um die Integrationstests korrekt auszuführen.
   Commits:

   - **[a42096c](https://github.com/SEPMFWS422A/time2meet/commit/a42096cd5612e9f6516ba8eb7bc2572c914d32b8)**

2. **Ticket [#169](https://github.com/SEPMFWS422A/time2meet/issues/169):** Implementierung von Integrationstests für die Groups API, um sicherzustellen, dass die Abruf und Erstellungsfunktionen korrekt arbeiten und alle relevanten Fehlerfälle abgedeckt sind.
   Commits:

   - **[dfcea96](https://github.com/SEPMFWS422A/time2meet/commit/dfcea9688ab29800fd3628fe268baee36f3603de)**

3. **Ticket [#170](https://github.com/SEPMFWS422A/time2meet/issues/170):** Implementierung von Integrationstests für die GroupById API, um sicherzustellen, dass Gruppen korrekt abgerufen und gelöscht werden können und dass Zugriffsberechtigungen ordnungsgemäß geprüft werden.
   Commits:

   - **[67f6adf](https://github.com/SEPMFWS422A/time2meet/commit/67f6adf1f46f71a87bbc36ffcc0e5ef7c18a1f06)**

# Unit Tests

1. **Ticket [#155](https://github.com/SEPMFWS422A/time2meet/issues/155):** Implementierung von Unit Tests für die Groups API Routen '/api/groups' (GET und POST), um sicherzustellen, dass die Abruf und Erstellungsfunktionen korrekt funktionieren. Zusätzlich wurden Jest Konfiguration angepasst, um die Tests durchführen zu können. Commits:

   - **[a995290](https://github.com/SEPMFWS422A/time2meet/commit/a995290fd6a31d2934da54043f562c97eeb5e2c2)**
   - **[41099cd](https://github.com/SEPMFWS422A/time2meet/commit/41099cd40ad9dbae5d2dfd21049e5226c68dcb04)**

2. **Ticket [#156](https://github.com/SEPMFWS422A/time2meet/issues/156):** Implementierung von Unit Tests für die Groups API Routen '/api/groups/:id' (GET und DELETE), um sicherzustellen, dass die Abruf- und Löschfunktionen einer Gruppe anhand der Gruppen ID korrekt funktionieren und Fehlerfälle richtig behandelt werden. Commits:

   - **[e58a8c2](https://github.com/SEPMFWS422A/time2meet/commit/e58a8c2f3d6917f2869f6480c35279c5402f7594)**
   - **[a1cf575](https://github.com/SEPMFWS422A/time2meet/commit/a1cf57525b851bdec91377554fc2ef8791ca07e5)**

3. **Ticket [#157](https://github.com/SEPMFWS422A/time2meet/issues/157):** Implementierung von Unit Tests für die PATCH API Routen '/api/groups/:id/add-admin', '/api/groups/:id/remove-admin' und '/api/groups/:id/update', um sicherzustellen, dass das Hinzufügen und Entfernen von Admins sowie das Aktualisieren von Gruppen Korrekt funktioniert und Fehlerfällerichtig behandelt werden. Commits:

   - **[9f3ed99](https://github.com/SEPMFWS422A/time2meet/commit/9f3ed99b1987ebd2648bee7c97b6a7b7d62d234a)**

4. **Ticket [#158](https://github.com/SEPMFWS422A/time2meet/issues/158):** Implementierung von Unit Tests für die API Route '/api/groups/favourite', um sicherzustellen, dass das Hinzufügen und Entfernen von Gruppen zu den Favoriten eines Benutzers korrekt funktioniert. Commits:

   - **[70a14b3](https://github.com/SEPMFWS422A/time2meet/commit/70a14b3ac58eaf9dd2d1d38827d5b3bdb6cf886c)**

5. **Ticket [#159](https://github.com/SEPMFWS422A/time2meet/issues/159):** Implementierung von Unit Tests für die Helper Funktionen 'getUserID' und 'getGroup' in Datei '/lib/helper.ts', um sicherzustellen, dass sie korrekt arbeiten und Fehlerfälle richtigbehandeln. Commits:

   - **[7256f11](https://github.com/SEPMFWS422A/time2meet/commit/7256f115c401d587463779cb8a33cdebe530f6dc)**

6. **Ticket [#161](https://github.com/SEPMFWS422A/time2meet/issues/161):** Implementierung von Unit Tests für die User Authentifizierungs APIs ('/api/userauth/login', '/api/userauth/logout', '/api/userauth/signup'), um sicherzustellen, dass die Login-, Logout- und Registrierungsfunktionen zuverlässig funktionieren und Fehlerfälle richtig behandelt werden. Commits:
   - **[18cc092](https://github.com/SEPMFWS422A/time2meet/commit/18cc0924e4bf2d09f3ab7f6a8eb929fc65225859)**
   - **[4399e8a](https://github.com/SEPMFWS422A/time2meet/commit/4399e8a1afcb639cd8322aa4a915b18309063848)**

# Code und Test Reviews sowie Pair Programming im Rahmen der Qualitätssicherung

Im Rahmen meiner Arbeit habe ich mehrere Reviews durchgeführt, die sich auf Code, Tests und gemeinsame Implementierungen (Pair Programming) bezogen. Ziel dieser Reviews war es, die Code Qualität, Testabdeckung und Wartbarkeit der Anwendung zu verbessern.

## Code Reviews

Ich habe Code Reviews durchgeführt, um sicherzustellen, dass der Code klar, efiziet und frei von unnötigen Elementen ist. Dabei habe ich folgende Aspekte geprüft:

- **Lesbarkeit und Klarheit:** Sicherstellen, dass der Code verständlich und gut strukturiert ist.
- **Entfernung unnötiger Debugging Ausgaben:** Identifikation und Entfernung von überflüssigen console.log Befehlen oder nicht mehr relevanten Kommentaren.
- **Optimierungsvorschläge:** Verbesserungsvorschläge eingebracht, um den Code effizienter und wartbarer zu gestalten (Tickets [#108](https://github.com/SEPMFWS422A/time2meet/issues/108), [#126](https://github.com/SEPMFWS422A/time2meet/issues/126)).
- **Best Practices:** Sicherstellen, dass der Code den Projektstandard entspricht.

Tickets: [#108](https://github.com/SEPMFWS422A/time2meet/issues/108), [#126](https://github.com/SEPMFWS422A/time2meet/issues/126), [#37](https://github.com/SEPMFWS422A/time2meet/issues/37), [#68](https://github.com/SEPMFWS422A/time2meet/issues/68), [#133](https://github.com/SEPMFWS422A/time2meet/issues/133), [#100](https://github.com/SEPMFWS422A/time2meet/issues/100).

## Test Reviews

Zusätzlich habe ich Tests überprüft, um die Zuverlässigkeit und Korrektheit der Implementierung zu gewährleisten. Dabei habe ich folgende Punkte bewertet:

- **Testabdeckung:** Sicherstellen, dass die wichtigsten Funktionen ausreichend durch End-to-End Tests oder User Experience Testing abgedeckt sind.
- **Test-Klarheit:** Sicherstellen, dass Testsfälle klar und verständlich formuliert sind.

Tickets: [#24](https://github.com/SEPMFWS422A/time2meet/issues/24), [#23](https://github.com/SEPMFWS422A/time2meet/issues/23), [#57](https://github.com/SEPMFWS422A/time2meet/issues/57), [#59](https://github.com/SEPMFWS422A/time2meet/issues/59), [#56](https://github.com/SEPMFWS422A/time2meet/issues/56).

## Pair Programming und Live Reviews

Neben klassischen Code und Test Reviews habe ich in mehreren Tickets mit anderen Studierenden (Kürsat Darcan, Finn Katzenberger, Timo Neuhaus, Ileana Staimann und Christian Huwendiek) Pair Programming durchgeführt. Dabei haben wir:

- Gemeinsam Code geschrieben und direkt überprüft, um Fehler frühzeitig zu erkennen.
- Best Practices in Echtzeit angewendet, um eine konsistente Code Qualität sicherzustellen.
- Schnelle Feedback Schleifen eröglicht, wodurch Probleme effizient gelöst werden konnten.
- Gegenseitiges Wissen geteilt, was zur besseren Code Wartbarkeit und Team Erfahrung beigetragen hat.

Tickets: [#97](https://github.com/SEPMFWS422A/time2meet/issues/97), [#99](https://github.com/SEPMFWS422A/time2meet/issues/99), [#101](https://github.com/SEPMFWS422A/time2meet/issues/101), [#103](https://github.com/SEPMFWS422A/time2meet/issues/103), [#106](https://github.com/SEPMFWS422A/time2meet/issues/106), [#21](https://github.com/SEPMFWS422A/time2meet/issues/21), [#124](https://github.com/SEPMFWS422A/time2meet/issues/124).
