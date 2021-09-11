# Sonarcloud
Im Laufe des Projektes wurde zur Verdeutlichung von Fehlern und Schwachstellen das Tool Sonarcloud in Verbindung mit SonarLint verwendet.

Diese Tools werden im folgenden näher erläutert und durch verschiedene Beispiele veranschaulicht.

**Hinweis:** Auf der unteren Ebene dieser Wiki-Seite kann eine Anleitung gefunden werden, wie man SonarLint installiert und wie man sich bezüglich Sonarcloud verhalten muss.

## Anmerkung
In diesem Projekt wurde lediglich eine Sonarcloud-Instanz für das Frontend angelegt, da hier die meiste Repository-Aktivität herrschte.
Innerhalb des Gesamtteams wurde geregelt, dass sich das Backend um die Initialisierung von Sonarcloud kümmert und das Tool anschließend pflegt.

## Einleitung
Für die kommenden Erklärungen wurde ein Beispielhafter Code entwickelt. Dieser kann im folgenden eingesehen werden.

![Code Beispiel](images/code_without_any_code_quality_tool.PNG "Einfaches Code-Beispiel")

## Basis für SonarLint und SonarCloud - SonarQube
- Open-Source-Software zur Durchführung statischer Analysen.
- Scannt Code, identifiziert Probleme, protokolliert sie in einer zentralen Datenbank und bietet Dashboards an.
- Über 20 Programmiersprachen out of the box:
    - Java
    - C, C++, C#, Objective-c
    - Python
    - PHP
    - ...
- Kann mehrere Projekte einzeln überwachen, mehrere Module unter jedem Projekt.
- Dashboards bieten einen Überblick über jedes Projekt - Aufschlüsselung von Problemen, Trends im Zeitverlauf.
- Messungen geben Aufschluss über Sicherheit, Wartbarkeit, Zuverlässigkeit, Komplexität, Code-Duplizierung und mehr.
- Verwendung von Qualitätsprofilen mit benutzerdefinierten Regeln.
- Quality Gates - grün/rot je nach den festgestellten Problemen.
- Direkte Sicht auf Codeprobleme.
- Integriert sich in gängige Continuous Integration (CI) Engines und Build-Systeme.

### Measures
- Zuverlässigkeitsmessungen - wie viele Fehler befinden sich im Code und wie schwerwiegend sind die Fehler (wie komplex?).
- Wartbarkeit - wie viele technische Schulden gibt es im Code?
- Sicherheit - die Anzahl der im Code vorhandenen Schwachstellen.
- Komplexität - wie schwer ist der Code zu verstehen? (Ist es möglich, den Code zu vereinfachen?)
- Dokumentation - sinnvolle Kommentare oder kommentierter Code.
- Duplikate - Anzahl der duplizierten Codezeilen.
- Abdeckung - Zeilenabdeckung, Bedingungsabdeckung, um festzustellen, ob der Code ausgeführt wird.

## Tool - SonarLint
SonarLint ist ein lokales IDE-Plugin auf Basis von SonarQube, das die aktuelle Code-Qualität misst. SonarLint sollte mit einer zentralen Datenbank verwendet werden. Die Datenbank kann SonarQube (eigener Server) oder SonarCloud (öffentliche Datenbank) sein. SonarLint kann einfach
als Plugin von jeder gängigen IDE heruntergeladen und installiert werden. Eine manuelle Ausführung ist nicht notwendig, da das
Tool automatisch nach Fehlern jeglicher Art sucht und diese in der entsprechenden SonarLint-Konsole anzeigt. 
Das folgende Bild zeigt die Analyse mit SonarLint.

![SonarLint](images/Code_with_sonarLint.PNG "Durch SonarLint analysierter Code")

Die automatische Fehlergenerierung kann in der SonarLint-Konsole eingesehen werden.

![SonarLint console](images/code_with_sonarLint_details.PNG "SonarLint Konsole")

## Cloud-based-tool - SonarCloud
Während SonarQube hauptsächlich auf einem eigenen Server implementiert und konfiguriert werden kann (wenige Vorteile, aber sehr komplex), basiert SonarCloud
auf dem SaaS-Prinzip (Software as a Service). Hier hat man die Möglichkeit, das eigene Projekt
auf einer Open Source Plattform zu veröffentlichen, um dort die Funktionen von SonarQube zu nutzen. Man muss sich nicht um bestimmte Dienste oder
Infrastrukturprobleme kümmern, denn diese Arbeit wird für einen übernommen.

Die kostenlose Version von SonarCloud hat jedoch den Nachteil, dass das eigene Projekt öffentlich sichtbar ist. Für ein privates
Projekt muss eine monatliche Gebühr entrichtet werden. Diese Gebühr ist abhängig von der Anzahl der Codezeilen. Das folgende Bild zeigt das SonarCloud
Dashboard, in dem man einen Überblick über die Code-Qualität des Projekts erhält.  
Das Dashboard zeigt auch die Änderungen, die seit der letzten Analyse vorgenommen wurden (gelb).

![SonarCloud Dashboard](images/sonarcloud_dashboard.PNG "Sonarcloud-dashboard")

Im "Issues"-Tab werden die verschiedenen Probleme aufgelistet, die sich seit der letzten Analyse im Projekt befinden. Verschiedene Filter können
auf der linken Seite angewendet werden. Die Issues selbst können einzelnen Projektbeteiligten zugeordnet werden. Außerdem 
können sie in verschiedene Kategorien sortiert werden.

![Issues-tab](images/sonarcloud_issues.PNG "Sonarcloud issues")

Die zuvor erwähnten Messungen können im "Measures"-Tab angezeigt werden. Auf der linken Seite können die Eigenschaften der 
Messungen (wie bereits im Kapitel SonarQube erwähnt) eingesehen und nach ihnen gefiltert werden.

![Measures](images/sonarcloud_measures.PNG "Sonarcloud Messungen")

Im Tab "Code" kann der Code des aktuellen Projekts eingesehen werden. Hier kann man den eigentlichen Quellcode einsehen, 
um die vorhandenen Statistiken anzuzeigen (zum Beispiel kann man sehen, wer welchen Quellcode geschrieben hat).

![Code-tab](images/sonarcloud_code.PNG "Projektcode in Sonarcloud")

Sonarcloud kann jederzeit über [sonarcloud.io](https://sonarcloud.io) aufgerufen und eingesehen werden (nur, wenn man Mitglied im richtigen Repository bzw. der richtigen Organisation ist und wenn diese Sonarcloud verwendet). Wann genau eine Analyse
gestartet wird, ist in der jeweiligen branch-.yml-Datei unter .github/workflows definiert.

## Cleaned code
Eine Kombination der zuvor erwähnten Code-Qualitäts-Tools (SonarLint und SonarCloud) führt zu einer generellen Codereduktion
als auch zu einer besseren Lesbarkeit des Quellcodes.

![Final Code](images/cleanedcode.PNG "Durch SonarLint und Sonarcloud gesäuberter Code")

## SonarLint and SonarCloud installieren
- **SonarLint**: Ein plugin, welches in die jeweilige IDE installiert wird.
    - Für IntelliJ: **File -> settings -> Plugins -> Nach SonarLint suchen-> Install**
    - Das plugin wird den aktuellen Code jederzeit scannen. Zusätzlich hat man die Möglichkeit, den Code auch manuell analysieren zu lassen. 
      Hier bietet die SonarLint-Konsole auf der unteren Seite eine Option. Der Tab "Analyze" auf der oberen Seite bietet ebenfalls eine Option, 
      den Code manuell analysieren zu lassen.
- **SonarCloud**: Die automatische Analyse auf Sonarcloud startet jedes mal, sobald Änderungen auf dem **main-branch** vorgenommen wurden. 
  Das Repository wird jederzeit durch Sonarcloud überwacht, sobald eine Änderung an diesem **main-branch** vorgenommen wurde, 
  wird eine entsprechende Analyse ausgelöst.

## Literatur
- [SonarQube Dokumentation + SonarLint](https://docs.sonarqube.org/latest/)
- [SonarQube](https://www.sonarqube.org/)
- [SonarCloud](https://sonarcloud.io/projects)
