# ESP32 emergency alert device

A physical push button lets a user initiate two requests without navigating a phone screen. The ESP32 connects to Wi-Fi, flashes an indicator, requests a voice call to a guardian and then requests an SMS to a separately configured number.

**Prototype for controlled demonstrations.** Network coverage, account permissions and provider delivery all affect the outcome. Keep an independent way to contact emergency services.

| Breadboard assembly | Prototype enclosure |
| --- | --- |
| <img src="images/hardware_setup.jpg" alt="ESP32 development board and push button on a breadboard" width="320"> | <img src="images/prototype_design.jpg" alt="Enclosure with a printed SOS control panel" width="260"> |

The enclosure shows the design concept. The firmware does not read GPS coordinates, forward location or dispatch emergency services.

## Signal path

```mermaid
flowchart TD
  A[Button pulls GPIO26 low] --> B[ESP32 running MicroPython]
  B --> C[GPIO2 indicator]
  B --> D[Wi-Fi and HTTPS]
  D --> E[Twilio Voice request]
  E --> F[Twilio SMS request]
```

[main.py](main.py) contains the pin setup, network connection, Twilio request functions and polling loop. [images](images) contains the hardware and demonstration material.

## Hardware and wiring

Use an ESP32 development board, a momentary normally open push button, breadboard, jumper wires and a USB data cable. Use USB power for the bench test. The photograph is a record of the build, not a battery wiring guide.

| Connection | Firmware behavior |
| --- | --- |
| Button between GPIO26 and GND | Internal pull-up keeps the input high until pressed |
| GPIO2 | Output pulses for about 0.3 seconds. Check whether your board has an LED on this pin. |
| Wi-Fi | Station mode attempts to connect at startup for about 15 seconds |

## Install and configure

1. Install ESP32 MicroPython firmware appropriate for the board. In Thonny, select the MicroPython ESP32 interpreter and the board's serial port.
2. Check that `import network, machine, time, ubinascii, urequests` succeeds at the device prompt. If `urequests` is absent, install a compatible MicroPython requests package exposing that module.
3. Configure a Twilio account with a sender that supports both voice and SMS. Check destination permissions and verify trial recipients where required.
4. Make a **private working copy outside the Git checkout**. Replace the placeholders in that copy only. This firmware reads constants directly and has no environment-file loader.

| Constant | Purpose |
| --- | --- |
| `WIFI_SSID`, `WIFI_PASSWORD` | Test network name and password |
| `twilio_sid` | Account SID for the API path |
| `twilio_api_key`, `twilio_api_secret` | API key SID and secret used for HTTP Basic authentication |
| `twilio_number` | Twilio sender |
| `guardian_number` | Consenting voice recipient |
| `victim_number` | Consenting SMS recipient, using the existing variable name |

Use international phone numbers with country codes. Never publish the configured file, serial output containing personal information or screenshots containing recipient details.

## Controlled bench test

1. Save the private copy to the board as `main.py` and restart it. Check the serial console for a successful Wi-Fi connection.
2. Use only consenting test recipients. A press can incur call and SMS charges. Press once and release promptly.
3. Observe the LED and the two HTTP status codes. Check the Twilio logs and confirm receipt with both recipients. Console messages alone cannot establish delivery.
4. Allow the five-second delay to expire. Holding the button down can trigger another sequence.

## Limitations and next steps

The code constructs form bodies manually. Check URL encoding of phone-number plus signs and TwiML if a request fails. The loop also continues after a failed Wi-Fi connection. Reconnection, release detection, explicit delivery checks and secure provisioning are priorities before field testing.

The build demonstrates the path from a hardware input to two cloud requests. Reliable emergency use would require separate reliability and safety validation.
