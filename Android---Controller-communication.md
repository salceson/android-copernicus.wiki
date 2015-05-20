# Android - Contoller Communication Protocol

## Android -> Controller

### Change lights message

```
POST /lights/
```
Request body:
```javascript
{
    "floor": "<floor>",
    "room": "<room>",
    "operation": "<operation>"
}
```
Where:
* floor is the number of the floor (`1` or `*`)
* room is either `kitchen` or `corridor` or `*`
* operation is either `on`, `off` or `toggle`

### Set alarm mode
```
POST /alarm/
```
Request body:
```javascript
{
    "mode": "<mode>"
}
```
Where:
* mode is either `on` or `off`

### Get alarm mode
```
GET /alarm/
```
Response:
```javascript
{
    "alarm": "<mode>"
}
```

Where:
* mode is either `on` or `off`

### Registering device
```
POST /device/
```
Request body:
```javascript
{
    "id": "<registration_id>"
}
```

Where:
* registration_id is the registration id from Google GCM API

## Controller -> Android

### Alarm triggered message
```javascript
{
    "status": "alarm_triggered",
    "floor": "<floor>",
    "room": "<room>"
}
```

Where:
* floor is the number of the floor (`1`)
* room is either `kitchen` or `corridor`