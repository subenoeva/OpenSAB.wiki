# OpenSAB

OpenSAB is an open Android app that pairs with the Bluetooth Telematics Unit (BTU) of recent Honda
motorcycles. It draws the instrument cluster screen from the phone and reads the handlebar switches
back. No cloud, no account, no root: the bike renders what the phone sends, and the phone decides
everything else.

## Where to start

- **I ride.** Install the app, pair the bike and learn the switches: [[Installing]], then
  [[Pairing Your Bike]] and [[Using The Cluster]]. Every ride is recorded on the phone: [[Ride Log]].
- **I build.** How the code is laid out and how to change it safely: [[Architecture]], then
  [[Building And Testing]] and [[Contributing]].
- **I want the protocol.** The wire format, frame by frame, with byte vectors checked against the
  test suite: [[Protocol Overview]].
