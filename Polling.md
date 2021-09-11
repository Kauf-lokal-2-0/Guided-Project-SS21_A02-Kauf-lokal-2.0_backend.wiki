# Polling API Spezifikation

### Anmerkung
* Wie bereits im fachlichen Teil erläutert, wurde in diesem Projekt eine entsprechende Swagger-Dokumentation gepflegt, diese kann
  [hier](http://79.171.179.211:443/swagger-ui.html#!) eingesehen werden.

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
