# Event API Spezifikation

### Anmerkung
* Wie bereits im fachlichen Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.

* **Hinweis:** Der oben aufgeführte Swagger-UI-Link kann nur eingesehen werden, wenn das Backend ausgeführt wird. Entsprechende
  Bilder zur Swagger-UI können im Wiki-Kapitel [Swagger API-Dokumentation](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/Swagger_API_Dokumentation#swagger-ui)
  eingesehen werden, hierdurch erspart man sich die lokale Ausführung des Backends.

## REST API

## GET

### Alle Events erhalten
```  
GET:[Server URL]:[Server PORT]/event
```
* Request: *empty*
* Response: *Liste von Event-DTOs*

### Alle Event-Typen erhalten
```  
GET:[Server URL]:[Server PORT]/event/types
```
* Request: *empty*
* Response: *Liste von EventTypes-DTOs*

### Alle Vendor-Events erhalten
```  
GET:[Server URL]:[Server PORT]/event?vendorId={id}
```
* Request: *String id*
* Response: *Liste von Event-DTOs*

---

## DTO

### Event-DTO
- UUID id
- EventTypes eventTypes
- UUID refId
- UUID vendorId
- Date created

### EventTypesDTO
- EventTypes eventTypes
