# Fachliche API-Erläuterung
Für die allgemeine Kommunikation existieren verschiedene Controller, welche für die allgemeinen CRUD-Operationen zuständig sind.
Wichtig sind hier die DTOs (Data-Transfer-Objects), welche vom Frontend an das Backend übergeben werden können, um schreibende Zugriffe zu ermöglichen 
(auch gegenseitig möglich). Eine genauere Auflistung der APIs ist im technischen API-Kapitel zu finden.

Die APIs verarbeiten die verschiedenen Informationen mithilfe der Services, diese "mappen" die verschiedenen DTOs in Objekte, 
bzw. die verschiedenen Objekte in DTOs. Die verschiedenen CRUD-Operationen werden über die jeweiligen Repositorys getätigt.
## Swagger Konfiguration
In dem Ordner **../common/config/** kann eine **SwaggerConfig**-Datei eingesehen werden. Diese beschreibt den Konfigurationspunkt
für eine Swagger-Dokumentation. Die Swagger-Dokumentation wurde im laufe des Projektes im Backend gepflegt. Die Dokumentation
kann durch **http://localhost:8080/swagger-ui.html** jederzeit aufgerufen und über ein erstelltes UI eingesehen und bedient werden.
Zukünftige Teams sollten diese Dokumentation weiterhin pflegen, eine entsprechende Dokumentation zu Swagger kann [hier](https://swagger.io/docs/) 
eingesehen werden.

**Hinweis:** Der oben aufgeführte Swagger-UI-Link kann nur eingesehen werden, wenn das Backend ausgeführt wird. Entsprechende 
Bilder zur Swagger-UI können im Wiki-Kapitel [Swagger API-Dokumentation](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/Swagger_API_Dokumentation#swagger-ui) 
eingesehen werden, hierdurch erspart man sich die lokale Ausführung des Backends.
## Zusatz: Exceptions
In diesem Projekt wurde nur eine Exception umgesetzt (EntityNotFoundException). Für zukünftige Teams, welche das Projekt weiter
ausbauen möchten, empfehlen wir die Implementierung von weiteren Exceptions.
## Zusatz: Tests
Im Laufe des Projektes wurden einige Tests bezüglich bestehender Funktionalitäten implementiert. Zukünftige Teams sollten diese Strategie weiter führen. Neue 
Funktionalitäten sollten weiterhin getestet werden, um eine optimale Funktionsweise zu garantieren.
## Zusatz: Überarbeiteter Branch
Der Branch "Falah_Review" beinhaltet eine verbesserte und strukturiertere Version des Backends. Je nach belieben kann der main-branch oder dieser überarbeitete branch verwendet werden.
