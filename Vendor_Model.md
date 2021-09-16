# Vendor Model

## Anmerkung
* Wie bereits im [fachlichen](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/API_Fachlich#swagger-konfiguration)
  Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.
  
* **Hinweis:** Der oben aufgeführte Swagger-UI-Link kann nur eingesehen werden, wenn das Backend ausgeführt wird. Entsprechende
Bilder zur Swagger-UI können im Wiki-Kapitel [Swagger API-Dokumentation](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/Swagger_API_Dokumentation#swagger-ui)
eingesehen werden, hierdurch erspart man sich die lokale Ausführung des Backends.

## Attribute
|     Datentyp    | Attributname |                     Anmerkungen                     |
|:---------------:|:------------:|:---------------------------------------------------:|
|       UUID      |      id      |                          -                           |
|      String     |     name     |                          -                           |
|     Integer     |  vendorScore |                     Gamification-Part                    |
|     Address     |    address   |                          -                           |
|      String     |     logo     |                          -                           |
|     String      | emailAddress |                          -                           |
|   OpeningTime   |  openingTime |                          -                           |
|      String     |  websiteURL  |                          -                           |
|      String     |     color    |                   Unternehmesfarbe                  |
|  VendorCategory |   category   | RESTAURANT, CLOTHES ... (siehe VendorCategory enum) |
|  Set < String > | detailImages |          Varianten-Bilder des Unternehmens          |
|  Set < Coupon > |    coupons   |                          -                           |
|  Set < Rating > |    ratings   |                          -                           |
| Set < Message > |   messages   |                          -                           |
|  Set < Event >  |    events    |                          -                           |
|   Set < Poll >  |     polls    |                          -                           |
