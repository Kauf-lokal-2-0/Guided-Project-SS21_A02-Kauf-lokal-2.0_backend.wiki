# Message API Spezifikation

### Anmerkung
* Wie bereits im fachlichen Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.

* **Hinweis:** Der oben aufgeführte Swagger-UI-Link kann nur eingesehen werden, wenn das Backend ausgeführt wird. Entsprechende
  Bilder zur Swagger-UI können im Wiki-Kapitel [Swagger API-Dokumentation](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/Swagger_API_Dokumentation#swagger-ui)
  eingesehen werden, hierdurch erspart man sich die lokale Ausführung des Backends.

## REST API

## GET

### Eine spezielle Message erhalten
```  
GET:[Server URL]:[Server PORT]/message/{id}
```
* Request: *String id*
* Response: *Message-DTO*

### Alle Messages erhalten
```  
GET:[Server URL]:[Server PORT]/message
```
* Request: *empty*
* Response: *Liste von Message-DTOs*

## POST

### Eine neue Message erstellen
```  
POST:[Server URL]:[Server PORT]/message
```
* Request: *Message-DTO*
* Response: *Message-DTO*

## PUT

### Eine Message aktualisieren
```  
PUT:[Server URL]:[Server PORT]/message
```
* Request: *Message-DTO*
* Response: *Message-DTO*

## DELETE

### Eine Message über eine ID löschen
```  
DELETE:[Server URL]:[Server PORT]/message/{id}
```
* Request: *String id*
* Response: *empty*

---

## DTO

### Message-DTO
- UUID id
- String title
- String message
- String imageURL
- UUID vendorId
- Date created
