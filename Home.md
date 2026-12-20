# OpenSAB

OpenSAB is an open-source Android app for Honda motorcycles equipped with a Bluetooth Telematics Unit (BTU). Your phone draws the instrument cluster screens over Bluetooth Low Energy and reads the left-hand handlebar switches back. Everything runs directly between your phone and the bike, without any cloud backend or account.

## For riders

- **Getting started:** [[Installing]], [[Compatible Bikes]], [[Pairing Your Bike]], and [[Permissions]].
- **On the bike:** [[Using The Cluster]], [[Music]], [[Calls]], [[Messages]], [[Navigation]], [[Weather]], and [[Voice And Sounds]].
- **Extras:** [[Ride Log]], [[Local AI]], [[Crash Detection]], and [[Garage Door]].
- **Help:** [[Settings]], [[Troubleshooting]], and [[FAQ]].

## For developers

- **Codebase:** [[Architecture]], [[Invariants]], [[Session Lifecycle]], and [[Writing A Page]].
- **Workflow:** [[Building And Testing]], [[Contributing]], and [[Contributing Traces]].

## Protocol documentation

Start with [[Protocol Overview]] for the complete wire-level specification of the BLE transport, security handshake, function assignment, projection frames, receipts, and handlebar inputs, with byte vectors checked against the test suite.

The protocol docs are self-contained and detailed enough to build independent clients for other platforms, including iOS.
