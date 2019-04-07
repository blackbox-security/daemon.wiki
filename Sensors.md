# Sensors
Documentation for the sensor part of the daemon process

## Actions
| Action                              | Description                                                |
|-------------------------------------|------------------------------------------------------------|
| [sensor.list](#listing-the-sensors) | Gets information about the sensors connected to the daemon |
| [sensor.add](#adding-a-sensor)      | Adds a sensor to the system                                |
| [sensor.edit](#editing-a-sensor)    | Edits a sensor from the system                             |
| [sensor.delete](#deleting-a-sensor) | Deletes a sensor from the system                           |

## Listing the sensors
Get information about the sensors connected to the daemon
### Payload options
| Parameter | Description | Type | Required |
|-----------|-------------|------|----------|
| connection_types | List with connection types to return. Possibilities are 'gpio' and 'network' | List/Array | Yes |

## Adding a sensor
There are two possibilities for attaching a sensor to the system. One is via the network (See [Blackbox Network Sensor](https://github.com/blackbox-security/network-sensor/wiki) for more info about that one) and via the GPIO pins of the Raspberry Pi
### GPIO
### Network
## Editing a sensor
## Deleting a sensor


