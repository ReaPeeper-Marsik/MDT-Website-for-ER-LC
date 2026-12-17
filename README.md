# ERLC Police MDT — Dispatch Terminal

A single-page dispatch terminal (MDT) for the **Liberty County (ERLC)** roleplay server. Officers pick a callsign, set their status and location (10-20), send radio codes, and receive dispatcher replies that are generated either locally or through Google Gemini.

The whole project is one file, `index.html`, with no build step and no dependencies other than Google Fonts.

## Features

- **Unit status**: Quick codes such as 10-8 (in service), 10-7 (off duty), 10-11, 10-15, 10-50, 10-80, 10-97, 10-6, and others. Status is detected from the message text and shown on the status panel.
- **Location (10-20)**: Pick from a list of locations (River City, Highway 55, Police Station, etc.) or type a phrase like "My 10-20 is ...".
- **Quick 10-code buttons**: Send standard messages to the radio with one click. The **10-33 Backup** button is for emergency calls.
- **Radio dispatch log**: A timestamped history of the unit's and the dispatcher's transmissions.
- **Local dispatcher**: Works offline without API keys. It answers recognized codes and simple phrases.
- **Gemini-powered dispatcher (optional)**: Free-form phrases and descriptions are handled by `gemini-2.5-flash`. If the API call fails, the local dispatcher takes over automatically.
- **Voice**: Dispatcher replies are read aloud via the Web Speech API (`speechSynthesis`), and push-to-talk (PTT) input uses `SpeechRecognition`.

## Getting Started

1. Download `index.html`.
2. Open it in a browser. For speech recognition, use **Chrome** or **Edge**, and either serve the file over HTTPS or open it on `localhost`.

No build or installation is required.

## Usage

| Action | How |
|---|---|
| Set callsign | **CALLSIGN** field in the header (default `EST-14`) |
| Change status | 10-code buttons on the right, or type in the TX bar |
| Set 10-20 | Choose a location and click **Set 10-20** |
| Send a message | Type in the TX bar and press **TX** or Enter |
| Voice input | Click **🎤 PTT** |
| Enable Gemini | Enter an API key in **Gemini API Key** and click **Save** |
| Clear the log | Click **Clear** above the log |

Example phrases: `Show me 10-8 on service`, `My 10-20 is River City`, `10-11 traffic stop`, `10-28 plate check`.

## Settings

- **Voice Dispatch**: Turns spoken dispatcher replies on or off.
- **Gemini AI**: Turns Gemini on or off. It only works when a key is saved.

## Data Storage

Everything is stored in the browser's `localStorage`:

- `erlc_mdt_callsign`: the last callsign used
- `erlc_mdt_gemini_key`: the Gemini API key

No data is sent anywhere except direct requests to the Google Generative Language API (when Gemini is enabled).

> **Warning:** The API key is stored in `localStorage` in plain text. Don't use this terminal on shared or public computers. Clear the key by saving an empty field when you no longer need it. The key is also sent in the request URL, so restrict its usage in Google AI Studio.

## Project Structure

```
index.html
├── <style>   — dark theme, two-column grid, responsive below 860px
├── <body>    — header, status and code panel, dispatch log, TX bar
└── <script>
    ├── applyTelemetryFromText()   — updates status and 10-20 from message text
    ├── buildLocalDispatchReply()  — local dispatcher using regex matching
    ├── fetchGeminiDispatch()      — Gemini request with the last 6 messages as history
    ├── processDispatch()          — chooses between Gemini and the local reply
    └── SpeechRecognition / TTS    — voice input and output
```

## Limitations

- Status and location detection is regex-based and can misfire on free text. For example, the word "at" may be picked up as a location.
- Speech recognition isn't available in every browser.
- Gemini replies are capped at 120 tokens and instructed to be one or two short sentences.
- This project is for roleplay only. It is not a real emergency communication system.

## License

Not specified. Add a `LICENSE` file if you plan to distribute the project.
