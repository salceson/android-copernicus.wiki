# Android - Contoller Communication Protocol

## Android -> Controller

### Change lights message

```
lights;<floor>;<room>;<operation>
```
Where:
* floor is the number of the floor (`1`)
* room is either `kitchen` or `corridor`
* operation is either `on`, `off` or `toggle`

### Get lights status message

```
getlights;<floor>
```
Where:
* floor is the number of the floor (`1`)

Response:
```
lights_status;<kitchen_state>;<corridor_state>
```
Where:
* kitchen_state is either `on` or `off`
* corridor_state is either `on` or `off`

### Set alarm mode
```
alarm;<mode>
```

Where:
* mode is either `on` or `off`

### Get alarm mode
```
getalarm;
```
Response:
```
alarm_status;<mode>
```

Where:
* mode is either `on` or `off`

## Controller -> Android

### Alarm triggered message
```
alarm_triggered;<floor>;<room>
```

Where:
* floor is the number of the floor (`1`)
* room is either `kitchen` or `corridor`