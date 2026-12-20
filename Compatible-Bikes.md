# Compatible Bikes

## Which bikes have a BTU

OpenSAB works with Honda motorcycles that have a **BTU** (Bluetooth Telematics Unit), the module that handles the phone link and drives the dash projection. When you scan in OpenSAB, a bike with a BTU advertises a Bluetooth name starting with `HONDA BTU`.

Compatibility depends on whether your specific bike actually has the Bluetooth module installed from the factory. Honda sells the same model year with and without the BTU depending on the market. For example, some US-market 650 models shipped without a Bluetooth module even though European bikes from the same year have it. If your dash menu has no Bluetooth pairing option and nothing named `HONDA BTU` appears in a scan, the hardware is not there.

OpenSAB does not keep a hardcoded model whitelist. When it connects, it reads what the BTU reports about itself (see [[Vehicle Identity]]) and asks you the two things the hardware does not report.

Both metric (`km`, `°C`) and imperial (`miles`, `°F`) units are supported. Temperature defaults to `°F` on US-locale phones and `°C` elsewhere, and you can switch temperature and ride distance units manually in [[Settings]].

## Tested models

Only one motorcycle has been tested end to end so far: the **2024 Honda CB650R** (colour TFT cluster, left-hand four-way switch), paired with a Google Pixel 7.

Other Honda bikes with a BTU should work, but nobody has confirmed them yet. If you try OpenSAB on another model, please share what happens via [[Contributing Traces]].

## Reports from riders

Tried OpenSAB on your bike? Let us know how it went, even if everything worked on the first try. Open an issue using the **Compatibility report** template, or send a session log as described in [[Contributing Traces]], and we will add your bike to this table.

| Bike | Year | Cluster | Phone, Android | App version | Result | Notes |
|---|---|---|---|---|---|---|
| CB650R | 2024 | Colour TFT | Pixel 7 | 1.0.2 | Works | Development bike, ridden daily. |

**Result** values: *Works*, *Works with problems* (explain in Notes), *Does not pair*, or *Pairs, cluster shows nothing*.

## How OpenSAB handles untested bikes

When you connect to a bike for the first time, OpenSAB saves a small profile for it. You can edit these fields later under **Paired Motorcycles** in [[Settings]]:

| Field | Choices | Default |
|---|---|---|
| Name | Free text (up to the counter under the field) | The bike's series name |
| Type | Generic, Naked, Sport, Adventure, Touring, Custom, Scooter | Generic |
| Cluster | Colour, or Segments | Colour |

**Type** only picks the icon shown in the phone app. **Cluster** changes what OpenSAB sends over Bluetooth, because the BTU never reports whether its display is colour TFT or monochrome LCD segments. The app asks "Does your cluster show colours?" ("Yes, colour" or "No, it has segments") and adjusts frames accordingly:

- **Colour cluster:** frames use the full colour palette.
- **Segment cluster:** colours are mapped to black and white, and characters a segment display cannot render are transliterated to plain ASCII before sending (`sab/session/src/main/kotlin/com/opensab/sab/session/projection/VehicleFramePolicy.kt`).

OpenSAB also respects the display capabilities the BTU advertises (such as whether it supports indicators or pop-ups). If a cluster reports that it does not accept pop-ups, OpenSAB downgrades them to an indicator icon instead of pushing an unsupported frame (`sab/session/src/main/kotlin/com/opensab/sab/session/vehicle/VehicleCapabilities.kt`).

If you picked the wrong cluster type during setup, change it under **Paired Motorcycles** and reconnect for it to take effect. On a bike nobody has tried before, check [[Troubleshooting]] if the dash looks off or stays blank.
