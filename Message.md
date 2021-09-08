# Message API Spezifikation

### Anmerkung
* Wie bereits im fachlichen Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.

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
