# Vendor API Spezifikation

### Anmerkung
* Wie bereits im fachlichen Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann 
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.

* **Hinweis:** Der oben aufgeführte Swagger-UI-Link kann nur eingesehen werden, wenn das Backend ausgeführt wird. Entsprechende
  Bilder zur Swagger-UI können im Wiki-Kapitel [Swagger API-Dokumentation](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/Swagger_API_Dokumentation#swagger-ui)
  eingesehen werden, hierdurch erspart man sich die lokale Ausführung des Backends.

## REST API

## GET

### Einen speziellen Vendor erhalten
```  
GET:[Server URL]:[Server PORT]/vendor/{id}
```
* Request: *String id*
* Response: *Vendor-DTO*

### Alle Vendors erhalten
```  
GET:[Server URL]:[Server PORT]/vendor
```
* Request: *empty*
* Response: *Liste von Vendor-DTOs*

### Alle Ratings eines speziellen Vendors erhalten
```  
GET:[Server URL]:[Server PORT]/vendor/{id}/rating
```
* Request: *String id*
* Response: *Liste von Rating-DTOs*

### Alle Messages eines Vendors erhalten
```  
GET:[Server URL]:[Server PORT]/vendor/{id}/message
```
* Request: *String id*
* Response: *Liste von Message-DTOs*

### Alle Kategorien eines speziellen Vendors erhalten
```  
GET:[Server URL]:[Server PORT]/vendor/categories
```
* Request: *empty*
* Response: *Liste von VendorCategory-DTOs*

## POST

### Einen neuen Vendor erstellen
```  
POST:[Server URL]:[Server PORT]/vendor
```
* Request: *Vendor-DTO*
* Response: *Vendor-DTO*

### Einem Vendor einen Coupon hinzufügen
```  
POST:[Server URL]:[Server PORT]/vendor/{id}/coupon
```
* Request: *String id, CouponDTO*
* Response: *VendorDTO*

### Einem Vendor eine Message hinzufügen
```  
POST:[Server URL]:[Server PORT]/vendor/{id}/message
```
* Request: *String id, messageDTO*
* Response: *Vendor-DTO*

## PUT

### Einen Vendor aktualisieren
```  
PUT:[Server URL]:[Server PORT]/vendor
```
* Request: *Vendor-DTO*
* Response: *Vendor-DTO*

## DELETE

### Einen Vendor über seine ID löschen
```  
DELETE:[Server URL]:[Server PORT]/vendor/{id}
```
* Request: *String id*
* Response: *empty*

---

## DTO

### Vendor-DTO
- UUID id
- String name
- double vendorScore
- String logo
- String websiteURL
- String color
- VendorCategory category
- Address address
- String emailAddress 
- OpeningTime openingTime
- Set < String > detailImages
- Set < Coupon > coupons
- Set < Rating > ratings
- Set < Message > messages
- Set < Event > events

### VendorCategory-DTO
- VendorCategory vendorCategory

### Rating-DTO
- UUID id
- float ratingScore
