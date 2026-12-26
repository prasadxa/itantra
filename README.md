<p align="center"><img src="docs/brand/itantra-logo.png" width="88" alt="iTantra logo"></p>

<h1 align="center">iTantra</h1>

<p align="center"><b>An offline voice messenger for Android, in 9 Indian languages and English.</b><br>
Speak on one phone. It turns your speech into text, sends the text, and the other phone reads it aloud. No internet needed.</p>

<p align="center">
  <img src="docs/brand/screens/dark_main.png" width="23%" alt="Talk screen with a hold to talk button">
  <img src="docs/showcase/images/01_alert_card.png" width="23%" alt="A flood warning in Hindi shown as a red alert card">
  <img src="docs/showcase/images/08_hindi_ui.png" width="23%" alt="Settings screen in Hindi">
  <img src="docs/showcase/images/07_metrics.png" width="23%" alt="Metrics screen with speed and memory use">
</p>
<p align="center"><sub>Real screenshots from an Android phone: talk, flood alert, Hindi settings, live metrics.</sub></p>

| | |
|---|---|
| **Speech recognition** | **11 to 14 times faster than real time** on a Snapdragon 870 phone |
| **Languages** | Hindi, Gujarati, Marathi, Kannada, Malayalam, Tamil, Telugu, Odia, Bengali and English |
| **Small phones** | A low-memory mode that kept running with only about **1.7 GB of memory free** |
| **Tests** | **202 unit tests** for the app code |

**Why text and not audio?** When mobile networks fail in a flood or an earthquake, the links that remain are slow. A sentence of text is far smaller than the same sentence as sound, so it can still get through.

[Website and APK](https://itantra-106.pages.dev) · [Demo video](docs/showcase/iTantra_explainer.mp4) · [Phone screen recordings](docs/showcase/clips) · [Design notes](docs/design.md)

## How it works

```mermaid
flowchart LR
    M["Phone A<br/>microphone"] --> S["Speech to text,<br/>cut at each pause"]
    S -- "text over Wi-Fi<br/>or Bluetooth LE" --> N["Clean up numbers,<br/>dates and money"]
    N --> P["Text to speech"]
    P --> O["Phone B<br/>speaker"]
```

- **All the speech work happens on the phones.** Only text crosses the link.
- **Urgent alerts jump the queue.** They play at alarm volume and can't be cut off by a normal message.
- **It speaks in the language it was sent in.** The app doesn't translate.
- **Messages can be encrypted.** Phones pair with a QR code.

## What I built

The speech models are open source, and I didn't train any (see [Credits](#credits)). I built what turns them into an app:

| Part | What it does | Code |
|---|---|---|
| Speech input | Records, finds pauses and runs recognition | [`stt/`](stt) |
| Speech output | Runs two speech engines, buffers the audio, and unloads models that aren't in use | [`tts/`](tts) |
| Text clean-up | Reads numbers, dates and money correctly in 10 languages | [`text/`](text) |
| Link | Wi-Fi and Bluetooth LE, compact messages, pairing and encryption | [`transport/`](transport) |
| App | Talk screen, alerts, history, metrics, in 10 languages | [`app/`](app) |
| Control room | A Python gateway and dashboard that joins as another phone | [`tools/gateway/`](tools/gateway) |

**The hardest part was memory.** Speech models are large, and Android closes apps that use too much. The low-memory mode uses fewer threads, loads a voice only when it's needed, and unloads it after 60 seconds without use. To test it without a small phone, I wrote a tool that fills the memory of a big one: [`tools/lowram/`](tools/lowram).

## Results

Measured on a vivo I2202 (Snapdragon 870, Android 14, 12 GB), in low-memory mode, with 10 recorded clips, one per language. Raw data: [`results-20260930-013303.json`](tools/lowram/results-20260930-013303.json).

| | Normal | About 3 GB free | About 1.7 GB free |
|---|---|---|---|
| Clips that returned text | 10 of 10 | 10 of 10 | 10 of 10 |
| Recognition time ÷ clip length, median | 0.088 | 0.072 | 0.072 |
| Recognition time per clip, median | 0.77 s | 0.62 s | 0.62 s |
| App closed by Android | No | No | No |

A value of 0.072 means one second of speech takes 0.072 seconds to recognise.

## What isn't proven yet

- **Two real phones together.** Wi-Fi was tested between a phone and a computer acting as the second phone. Bluetooth is coded, but a two-phone test is still to do.
- **Accuracy.** These figures are speed only. "Returned text" doesn't mean that every word was right.
- **Real small phones.** The memory was limited on a 12 GB phone. A cheaper phone also has a slower processor.
- **Speech output in low-memory mode.** The first sound took about 3 to 6 seconds, and playback sometimes paused to load.
- **Long-range radio bridge.** The code in [`firmware/`](firmware) compiles, but hasn't run on a real board.

## Run it

**On a phone (Android 8 or newer, 64-bit):** get the APK and the model installer from the [website](https://itantra-106.pages.dev). The models take about 1.2 GB.

**From source:** you need JDK 17, the Android SDK (API 37) and NDK 28.2.

```bash
git clone https://github.com/prasadxa/itantra.git
cd itantra
tts/src/main/cpp/fetch_deps.sh   # downloads the C++ speech engine source
./gradlew test                   # unit tests
./gradlew :app:assembleDebug     # builds the APK
```

**Without a phone:** the gateway demo starts two simulated phones. See [`tools/gateway/README.md`](tools/gateway/README.md).

**Stack:** Kotlin, Jetpack Compose, C++ (JNI), sherpa-onnx, llama.cpp, Bluetooth LE, Python

## Credits

- **Speech to text:** SraVaani 1.0, ARTPARK at IISc
- **Text to speech:** Indic-Mio, SPRING Lab at IIT Madras, and VITS Rasa 13, AI4Bharat
- **Voice activity detection:** Silero VAD
- **Runtimes:** sherpa-onnx, llama.cpp and mio-tts-cpp
- **Test clips:** Google FLEURS

Built by [Prasad Dhanade](https://github.com/prasadxa) as a prototype for Smart India Hackathon 2026, problem statement 26173.
