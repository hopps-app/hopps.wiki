Die Definition of Done (DoD) ist eine Team-Vereinbarung, in der festgehalten wird, welche Arbeitsschritte durchgeführt werden müssen, damit ein Product Backlog Item (PBI) potenziell auslieferbar ist. Die Arbeitsschritte gelten dabei für alle PBIs in gleicher Weise und zahlen auf die Qualität des PBIs ein.

# Definition of Done (DoD) – Beispiel für ein Standard-Softwareentwicklungsprojekt
## 1. Entwicklung abgeschlossen
Der Code für die User Story / das Feature / den Bugfix ist implementiert.

Der Code wurde lokal getestet und funktioniert gemäß den Akzeptanzkriterien.

Der Produkt-Owner oder der Kunde hat das Feature in der Kickerlo abgenommen.

## 2. Code-Qualität sichergestellt
Code Reviews wurden durchgeführt und alle Anmerkungen wurden adressiert.

Der Code entspricht den Team-internen Coding Guidelines (z.B. Namenskonventionen, Architekturregeln).

Statische Codeanalyse-Tools (z.B. SonarQube, ESLint) zeigen keine schwerwiegenden Fehler oder Verstöße.

Im Backend nutzen wir einheitlich den Formatter unter `/formatter`

Im Frontend nutzen wir einheitlich die `eslint.config`

## 3. Automatisierte Tests
Alle relevanten Unit-Tests wurden geschrieben und erfolgreich in der CI/CD ausgeführt.

Wenn der neu implementierte Code Konsument eines anderen Services in unserem Einflussbereich, muss ein entsprechender Pact Test geschrieben werden.

Bestehende Tests wurden angepasst, falls Änderungen dies erforderten.

Die Testabdeckung bleibt auf dem vereinbarten Niveau (z.B. ≥ 80% für kritische Module).

Automatisierte UI Tests (z.B. Cypress) sind nicht erforderlich.

## 4. Build & Deployment
Das Feature wird über eine CI/CD in ein deploybares Artefakt integriert.
Ausnahme: Auf Devl ist immer der letzte Entwicklungsstand.

Der Build-Prozess läuft fehlerfrei durch.

Das Feature wurde erfolgreich in der Kickerlo Stage nach Semantic Versionen Prinzipien deployt.

## 5. Dokumentation
Die technische Dokumentation (in Form einer README.md im jeweiligen Ordner der Komponente) wurde aktualisiert, um als Entwickler die Komponente lokal starten zu können.

Die Architekturdokumentation `/docs` wurde aktualisiert und in Form von editierbaren draw.io pngs abgelegt.

(Todo: Release Notes von Github verstehen und eventuell hier mit aufnehmen)


## 7. Nicht-funktionale Anforderungen geprüft

Nicht funktionale Anforderungen, die anderweitig (tbd) definiert sind, sind eingehalten.

Kein Minor Relase mit Sicherheitsrisiken > 7 wird in einer Minor Version deployt.

