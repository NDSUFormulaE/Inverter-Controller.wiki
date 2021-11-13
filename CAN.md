# Hardware Level
`CAN` is a `multi-master` `two-wire differential pair` `serial-bus` standard.
  - `multi-master`: Multiple devices on the bus can start communication instead of a one `master` device asking the other devices if they have any new information.
  - `two-wire differential pair`: The signal read at either end of the pair of wires is the difference in the voltage between the two wires.

     <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/42/Differential_signal_transmission.svg/2560px-Differential_signal_transmission.svg.png" width="700" />

    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/1a/ISO11898-2.svg/744px-ISO11898-2.svg.png" width="800"/>

  - `serial-bus`: While multiple units can be connected to the same bus, only one may send data any any time.

## Wiring
`CAN` wiring is usually a twisted pair of one `yellow` and one `green` wire.

<img src="https://cdn.shopify.com/s/files/1/0579/8032/1980/files/twisted-can-bus-wiring-harness-high-low-green-yellow.svg?v=1633690039" width="400" />

`CAN High` is yellow (think "the sun is high in the sky").

`CAN Low` is green (think the ground is green).

These wires are terminated by a `120 Ohm` resistor on either end.

## Bus Layout
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/bc/CAN_ISO11898-2_Network.png/800px-CAN_ISO11898-2_Network.png"/>

This diagram shows that there must be exactly two `120 Ohm` resistors, one at each end of the bus.

# J1939 Protocol