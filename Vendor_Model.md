# Vendor Model

## Anmerkung
* Wie bereits im fachlichen Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.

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
