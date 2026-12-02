# Compatible Bikes

## Which bikes have a BTU

OpenSAB works with Honda motorcycles that carry a **BTU** (Bluetooth Telematics Unit), the module
that talks to the phone and drives the instrument cluster. A bike with a BTU shows up in the app's
scan as a Bluetooth device whose name starts with `HONDA BTU`.

There is no list of supported models inside the app. The app does not look the bike up anywhere: it
reads what the BTU reports about itself (see [[Vehicle Identity]]) and asks you the two things the
BTU does not say.

## Tested

**Only one bike has been tested: the Honda CB650R (2024)**, with its colour TFT cluster
and left-hand four-way switch. The phone used was a Google Pixel 7.

No other model has been tried. Other BTU bikes may work, but nobody has confirmed it. If you try
one, please share what you see: [[Contributing Traces]].

## Reports from riders

If you have tried OpenSAB on your bike, please tell us how it went, even if it just works. Open an
issue with the **Compatibility report** template, or send a log as described in
[[Contributing Traces]]. Each report adds a row here.

| Bike | Year | Cluster | Phone, Android | App version | Result | Notes |
|---|---|---|---|---|---|---|
| CB650R | 2024 | Colour TFT | Pixel 7 | 1.0.2 | Works | The development bike, ridden daily. |

**Result** is one of: *Works*, *Works with problems* (say which in Notes), *Does not pair*,
*Pairs, cluster shows nothing*.

## What happens on an untested bike

The app is built so that an unknown bike degrades instead of failing.

**You describe the bike once.** The first time you pick a bike, the app asks about its cluster and
saves a profile for it with three fields. Once the bike has connected, you can change them any time
under **Paired Motorcycles** in [[Settings]]:

| Field | Choices | Default |
|---|---|---|
| Name | Free text, up to the limit shown under the field | The bike's series name |
| Type | Generic, Naked, Sport, Adventure, Touring, Custom, Scooter | Generic |
| Cluster | Colour, or Segments | Colour |

The type only changes the icon shown in the app. **Cluster** is the one that changes behaviour:
the app asks "Does your cluster show colours?" with the answers "Yes, colour" and "No, it has
segments". Nothing over Bluetooth tells the app which one it is, so it relies on your answer.

**Colour cluster.** Screens are drawn with their full colours.

**Segment cluster.** Every colour is folded to black and white, and text the display cannot show is
converted to plain characters before it is sent
(`sab/session/src/main/kotlin/com/opensab/sab/session/projection/VehicleFramePolicy.kt`).

**Whatever the bike declares.** The BTU also says which display layers it accepts (indicators,
pop-ups). The app follows it: if the bike does not accept pop-ups, a pop-up would be shown as an
indicator icon instead of interrupting the screen. No feature sends pop-ups today
(`sab/session/src/main/kotlin/com/opensab/sab/session/vehicle/VehicleCapabilities.kt`).

If you picked the wrong cluster type, change it under **Paired Motorcycles**. It applies on the
next connection.

Even so, none of this replaces testing: on a bike nobody has tried, expect surprises, and see
[[Troubleshooting]].
