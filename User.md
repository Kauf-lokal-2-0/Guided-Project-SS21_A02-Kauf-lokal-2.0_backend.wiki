# User API Spezifikation

### Anmerkung
* Wie bereits im fachlichen Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.

* **Hinweis:** Der oben aufgeführte Swagger-UI-Link kann nur eingesehen werden, wenn das Backend ausgeführt wird. Entsprechende
  Bilder zur Swagger-UI können im Wiki-Kapitel [Swagger API-Dokumentation](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/Swagger_API_Dokumentation#swagger-ui)
  eingesehen werden, hierdurch erspart man sich die lokale Ausführung des Backends.

## REST API

## GET

### Einen speziellen User erhalten
```  
GET:[Server URL]:[Server PORT]/user/{id}
```
* Request: *String id*
* Response: *User-DTO*

### Alle User erhalten
```  
GET:[Server URL]:[Server PORT]/user
```
* Request: *empty*
* Response: *Liste von User-DTOs*

### Einen dummy User erhalten
```  
GET:[Server URL]:[Server PORT]/user/dummy
```
* Request: *empty*
* Response: *User-DTO*

## POST

### Einen neuen User erstellen
```  
POST:[Server URL]:[Server PORT]/user
```
* Request: *User-DTO*
* Response: *User-DTO*

### Coupon als Favorit zu einem User hinzufügen
```  
POST:[Server URL]:[Server PORT]/user/{id}/coupon
```
* Request: *String id, CouponDTO couponDTO*
* Response: *UserDTO*

### Coupon als Favorit zu einem User hinzufügen
```  
POST:[Server URL]:[Server PORT]/user/{id}/vendor
```
* Request: *String id, VendorDTO vendorDTO*
* Response: *UserDTO*

## PUT

### Einen User aktualisieren
```  
PUT:[Server URL]:[Server PORT]/user
```
* Request: *User-DTO*
* Response: *User-DTO*

## DELETE

### Einen User über seine ID löschen
```  
DELETE:[Server URL]:[Server PORT]/user/{id}
```
* Request: *String id*
* Response: *empty*

---

## DTO

### User-DTO
- UUID id
- Integer level
- Integer experience
- String firstName
- String lastName
- String email
- Address address
- Set < Rating > ratings
- Set < UUID > favoriteVendorsIDs
- Set < UUID > favoriteCouponIDs
- Set < Experience > experiences
