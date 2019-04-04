# Communication with the daemon
**Disclaimer**: _The communication with the daemon is made possible by sockets. Currently this method of communication is unprotected so opening this port to your network is a possible security risk. The safest way of communicating with the daemon is from the Raspberry Pi itself._

## Communication protocol
The communication protocol is ZeroMQ. This is a distributed messaging system that makes it possible to connect your code in any language, on any platform.

### Connection example using Python
The following example shows how to connect to the daemon from the Raspberry Pi itself. When the port has been opened to the network it is possible to connect to the daemon externally by changing the localhost (127.0.0.1) to the network IP of the Raspberry Pi.
~~~python
import zmq

context = zmq.Context()
socket = context.socket(zmq.REQ)
socket.connect('tcp://127.0.0.1:5555')

# This command returns data of all gpio connected sensors
socket.send_json({
    'action': 'sensor.list',
    'payload': {
        'connection_types': ['gpio']
    }})

print(socket.recv())
~~~

## Communication format
The format chosen for communication is JSON. All communication will be in JSON format for ease of serialization and 
understanding.

### Request structure
The request structure looks like this
~~~json
{
	"action": "<action>",
	"payload": "<corresponding payload object>"
}
~~~
where the action is one of the following actions (payload specifications are described per function.)

| Action          | Description                                                |
|-----------------|------------------------------------------------------------|
| sensor.list     | Gets information about the sensors connected to the daemon |
| sensor.add      | Adds a sensor to the system                                |
| sensor.delete   | Deletes a sensor from the system                           |
| sensor.edit     | Edits a sensor in the system                               |





