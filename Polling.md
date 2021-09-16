# Polling API Spezifikation

### Anmerkung
* Wie bereits im fachlichen Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.

* **Hinweis:** Der oben aufgeführte Swagger-UI-Link kann nur eingesehen werden, wenn das Backend ausgeführt wird. Entsprechende
  Bilder zur Swagger-UI können im Wiki-Kapitel [Swagger API-Dokumentation](https://github.com/Kauf-lokal-2-0/Guided-Project-SS21_A02-Kauf-lokal-2.0_backend/wiki/Swagger_API_Dokumentation#swagger-ui)
  eingesehen werden, hierdurch erspart man sich die lokale Ausführung des Backends.
  

## REST API

## GET

### Einen speziellen Poll erhalten
```  
GET:[Server URL]:[Server PORT]/poll/{id}
```
* Request: *String id*
* Response: *Poll-DTO*

### Alle Polls erhalten
```  
GET:[Server URL]:[Server PORT]/poll
```
* Request: *empty*
* Response: *Liste von Poll-DTOs*

### Hat ein User gevotet?
```  
GET:[Server URL]:[Server PORT]/userVoted/{voteId}/{userId}
```
* Request: *UUID voteID, UUID userId*
* Response: *Boolean*

## POST

### Ein User bewertet eine Option
```  
POST:[Server URL]:[Server PORT]/poll/{voteId}/vote/{voteOptionId}
```
* Request: *UUID voteId, UUID voteOptionId, UserDTO user DTO*
* Response: *Poll-DTO*

---

## DTO

### Poll-DTO
- UUID id
- String title
- int totalAmountVoters
- String imageURL
- UUID vendorId
- Set < PollOptionDTO > votingOptions

### PollOption-DTO
- UUID id
- String title
- int totalAmountVoters
- Set < UUID > users
