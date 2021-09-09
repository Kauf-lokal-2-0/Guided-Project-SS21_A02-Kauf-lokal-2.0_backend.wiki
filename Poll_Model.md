# Poll Model

## Anmerkung
* Wie bereits im [fachlichen](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/API_Fachlich#swagger-konfiguration)
  Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.
  
## Attribute
|      Datentyp      | Attributname |                              Anmerkungen                             |
|:------------------:|:------------:|:--------------------------------------------------------------------:|
|        UUID        |      id      |                                    -                                  |
|       String       |     title    |                                    -                                  |
|       String       |   imageURL   |                                    -                                  |
| Set < PollOption > |  pollOptions | Die jeweiligen Optionen, welche bei dieser Poll zur Verfügung stehen |
|       Vendor       |    vendor    |                                    -                                  |
