# Poll-Option Model

## Anmerkung
* Wie bereits im fachlichen Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.
  
## Attribute
|   Datentyp   |    Attributname   |                        Anmerkungen                        |
|:------------:|:-----------------:|:---------------------------------------------------------:|
|     UUID     |         id        |                            -                               |
|    String    |       title       |                            -                               |
|      int     | totalAmountVoters | Gesamtanzahl der User die für diese Option gestimmt haben |
| Set < User > |       users       |      Die User, welche für diese Option gestimmt haben     |
