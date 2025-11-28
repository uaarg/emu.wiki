# uav -> frontend
- set current mode to idle
```
{
    "type": "status",
    "status": "mode",
    "value": "Idle"
}
```
- new image to show. also updates image count
```
{
    "type": "status",
    "status": "new_img",
    "value": "http://url_to_image..."
}
```

- send current uav status on website load (connection started)
```
{
    "type": "load",
    "uavStatus": {
        "connection": "",
        "mode": "",
        "imageCount": "",
        "timeSinceMessage": ""
        "logs": [...{"severity": "normal..", "message": "msg string"}]
    },
    "imageURL": "http://abc.com"
}
```

## logs
- new incoming log, varying levels of severity
```
{
    "type": "log",
    "message": "log text",
    "severity": "normal"
}
```
```
{
    "type": "log",
    "message": "log text",
    "severity": "warning"
}
```
```
{
    "type": "log",
    "message": "log text",
    "severity": "error"
}
```

# frontend -> uav
## send command to UAV
- try to connect drone
```
{
    "type": "command",
    "command": "connect"
}
```
- request photo
```
{
    "type": "command",
    "command": "take_photo"
}
```