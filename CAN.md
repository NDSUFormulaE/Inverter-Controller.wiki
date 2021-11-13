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
`SAE J1939` is a CAN protocol for communication in large vehicles. This data is based on [this](https://www.csselectronics.com/pages/j1939-explained-simple-intro-tutorial) more in-depth `CSS-Electronics` example.

It has a few key characteristics:
- uses `29-bit` extended identifiers
- broadcast and data requests supported
- Message Identifiers consist of `Parameter Group Numbers (PGN)` or `Suspect Parameter Numbers (SPN)`
- `Transport Protocol` support of messages up to `1785 bytes`

`J1939` supports `250k` and `500k` baud rates, we use `500k` in our applications

## PGNs
A smaller `18-bit` sub-string of the overall `29-bit` CAN Identifier.
<img src="https://cdn.shopify.com/s/files/1/0579/8032/1980/files/j1939-pgn-18-bit-extended-can-identifier-pdu.svg?v=1633690039"/>

In our application our PGN is some `16-bit` number such as `0xFE00` which gets `bit-wise or'd` with the destination address.
  - So to send this message to the inverter with an address of `0xA2` you would use the value `0xFEA2`.

See [this](https://youtu.be/vlqxu9ojbHg?t=378) video example for how to decode J1939 messages.

## Transport Protocol
There are two types of transport protocol messages:
  1. Connection Mode (destined for a specific controller).
  2. Broadcast Announce Message (BAM) (for the whole network).

The `PD400 Inverter` uses the `BAM` type so that is what we will discuss here.

BAM Process:
  1. A BAM Announcement is sent out by the controller with a PGN of `0xEC00`
    - The data will be this format:

        [0x32,`Message Size LSB in bytes`, `Message Size MSB in bytes`, `Number of Packets`, 0xFF, `PGN LSB`, `PGN Middle Byte`, `PGN MSB`]
  
  2. Data Packets are Sent with a PGN of `0xEB00`
    - The data will be this format, with **unused data bytes being `0xFF`** until all packets are sent

        [`Number in packet seq`,`Data Byte`, `Data Byte`, `Data Byte`,`Data Byte`, `Data Byte`, `Data Byte`, `Data Byte`]

**BAM Transport Protocol does not require an `ACK` packet from the recieving unit at any point**

