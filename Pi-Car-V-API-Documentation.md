# Socket API Endpoints

* `drive`
Rotates the back wheels takes a value that represents a percent of power between -100 and 100 where negative values reverse. 
* `steer`
Controls the angle of the front wheels, takes a value between 0 and 180 where 90 is center steering.
* `pan`
Controls the pan of the camera values of 0 to 180, 90 is center
* `tilt`
Controls the Tilt of the camera values of 0 to 180, 90 is center

## Accessing Endpoints

### Python

`pip install socketio`
`pip install python-socketio`

```py
import socketio

#connecting to the PiCar
sio = socketio.Client()
sio.connect('http://<PICAR IP>:3000')

#to send a command to the PiCar use 
sio.emit('endpoint', <number>)

#for example to make the car go forward at 50% speed
sio.emit('drive', 50)
````

### JavaScript

`npm install socket.io-client`

```js
import { io } from "socket.io-client";

//connecting to the PiCar
const socket = io("http://<PICAR IP>:3000");

//to send a command to the PiCar use
socket.emit("endpoint", number);

//for example to make the car go forward at 50% speed
socket.emit("drive", 50);
```

# Video Stream API

The video stream is created using the MJPG Streamer
https://github.com/meinside/rpi-mjpg-streamer

We can access the stream through `http://<PICAR IP>:8080`

## Accessing Video Stream

### Python

```py
import cv2 as cv

# display stream from ip camera
cap = cv.VideoCapture('http://<PICAR IP>:8080/?action=stream')

# display the captured frame
while True:
    ret, frame = cap.read()
    cv.imshow('frame', frame)
    if cv.waitKey(1) & 0xFF == ord('q'):
        break
```
