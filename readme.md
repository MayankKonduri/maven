# MAVEN

**Control your TV with your voice or a hand gesture. No remote needed.**

MAVEN runs on a Raspberry Pi near your TV. It listens for commands, watches for hand signs, and sends the TV the same infrared signals your remote does. It understands speech and gestures on the Pi itself, so your voice and video aren't sent to the cloud.

I built it to help people who find small remote buttons hard to press, for example because of Parkinson's disease or arthritis.

<p align="center">
  <img src="docs/maven-device.jpg" width="640" alt="The finished MAVEN: a green circuit board with status lights and an infrared sensor, mounted on a Raspberry Pi with a camera cable and a small USB microphone">
</p>
<p align="center"><sub>The finished MAVEN: a custom circuit board on top of a Raspberry Pi.</sub></p>

**[See the full presentation (PDF)](docs/MAVEN-Presentation-Summer-2026.pdf)**

## What you can do

| Do this | What happens |
|---|---|
| Say **"Maven"**, then "turn on" or "power" | Turns the TV on or off |
| Say **"Maven"**, then "volume up" or "mute" | Changes the sound |
| Say **"Maven"**, then "next channel" | Changes the channel |
| Say **"Maven"**, then "home", "left" or "select" | Moves through the TV's menus |
| Hold up an **open palm** | Turns the TV on or off |
| **Thumbs up** or **thumbs down** | Turns the volume up or down |

After you say "Maven", a green light shows that it's listening. It keeps taking commands for 5 minutes, or until you say "bye". For gestures, hold your hand still for about 2 seconds.

<p align="center">
  <img src="docs/hand-tracking.png" width="420" alt="An open hand with MAVEN's 21 numbered tracking points drawn on the fingers, palm and wrist">
</p>
<p align="center"><sub>MAVEN tracks 21 points on your hand to recognize the gesture.</sub></p>

## How it works

<p align="center">
  <img src="docs/workflow.jpg" width="720" alt="Three steps. 1, initial setup: connect to MAVEN, learn the TV remote's infrared signals and store them locally. 2, user input: the camera detects gestures, the microphone captures voice and AI determines intent. 3, TV control: retrieve the saved command, send the infrared signal and the TV executes the action">
</p>

1. **Listen and watch.** A microphone and a camera pick up what you say and do.
2. **Understand.** Small AI models on the Pi turn speech into text and find your hand.
3. **Match.** MAVEN matches your words or gesture to a remote button.
4. **Send.** An infrared light sends that button's signal to the TV.

MAVEN learns the signals from your own remote, so it can work with most TVs that use an infrared remote.

## From breadboard to circuit board

| First version, wired by hand | The circuit board I designed |
|---|---|
| <img src="docs/breadboard.jpg" width="460" alt="A Raspberry Pi with a camera, connected by loose wires to a breadboard with lights and infrared parts"> | <p align="center"><img src="docs/circuit-board.jpg" width="225" alt="The bare green circuit board, labeled MAVEN v2.0"></p> |

## The phone app

Set MAVEN up from your phone. The app finds MAVEN on your Wi-Fi, learns the buttons from your TV remote, and can send them too. It opens in your phone's browser, so there's nothing to install on the phone.

| Connect | Teach it your remote |
|---|---|
| <img src="docs/app-connect.jpg" width="250" alt="The app showing MAVEN found, with a Connect button"> | <img src="docs/app-buttons.jpg" width="250" alt="The app connected to MAVEN, listing power, volume up, volume down and mute buttons that can be learned"> |

## What you need

- A Raspberry Pi with its camera module
- A USB microphone
- An infrared LED and an infrared receiver
- Optional: two status lights and a pairing button

The [wiring table](docs/HOW_IT_WORKS.md#-hardware--gpio) shows which pin each part uses.

## Run it

On the Raspberry Pi:

```bash
git clone https://github.com/MayankKonduri/maven.git
cd maven
sudo apt install -y python3-picamera2 pigpio
pip install flask flask-cors requests pigpio pyaudio faster-whisper onnxruntime opencv-python numpy
sudo systemctl start pigpiod
```

Then start each program in its own terminal, in this order:

```bash
python3 pi_server.py           # sends the infrared signals
python3 camera_server.py       # camera
python3 microphone_server.py   # microphone
python3 voice_assistant.py     # voice commands
python3 camera_assistant.py    # gestures
```

Open `http://<your-pi-address>:5000` in a browser to teach MAVEN the buttons on your remote.

**To use the phone app instead,** run it on a computer on the same Wi-Fi:

```bash
git clone https://github.com/MayankKonduri/maven.git
cd maven/app
pip install -r requirements.txt
python app.py
```

Open `http://<your-computer-address>:8080` on your phone, then hold MAVEN's button for 5 seconds to pair. The [app guide](app/README.md) has the details.

> **Use it on a home network you trust.** The live camera and microphone pages have no password, so anyone on the same network can open them.

Want the technical details? See [How it works](docs/HOW_IT_WORKS.md): the design, wiring, every voice command, settings, and how to keep it running.

## Startup School 2026

<p align="center">
  <img src="docs/startup-school-2026.png" width="420" alt="Orange ticket: Y Combinator presents Startup School 2026, Venkata Naga Mayank, Chase Center, SF, July 25-26">
</p>
<p align="center"><sub>My ticket to Y Combinator's Startup School 2026 in San Francisco.</sub></p>
