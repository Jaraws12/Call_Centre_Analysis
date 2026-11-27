# 📞 Call Centre Analysis

An end-to-end tool for analysing call-centre conversations. Upload a call recording, get a speaker-labelled transcript (agent vs. client) with timestamps, and use the structured output to review how calls are handled.

<!-- TODO: add a 1-line tagline, e.g. "Turn raw call audio into searchable, speaker-labelled transcripts." -->

<!-- TODO: add a screenshot or GIF of the UI here, e.g. ![Demo](public/media/images/demo.png) -->

---

## ✨ Features

- **Audio upload**: submit call recordings through a web interface (saved to `uploads/`)
- **Speaker diarization**: separates each call into distinct speakers (`SPEAKER_00`, `SPEAKER_01`, …)
- **Role labelling**: each utterance is tagged as `AGENT` or `CLIENT`
- **Timestamped transcript**: every segment carries start and end times in seconds
- **Structured JSON output**: results are stored in a machine-readable format (see [Output format](#-output-format)) for downstream analysis
- <!-- TODO: add any others you built, e.g. sentiment, call summary, keyword extraction, dashboard charts -->

---

## 🧱 Architecture

The project combines a **Node.js web app** with a **Python processing layer**.

```
┌──────────────┐   upload    ┌──────────────┐   audio    ┌────────────────────┐
│   Browser    │ ──────────▶ │  Node server │ ─────────▶ │  Python (app.py)   │
│   (views/)   │ ◀────────── │   (app.js)   │ ◀───────── │  transcription +   │
└──────────────┘   results   └──────────────┘  JSON      │  diarization       │
                                                         └────────────────────┘
```

<!-- TODO: confirm how Node and Python communicate (HTTP call, child process, shared folder?) and update the diagram -->

### Project structure

```
Call_Centre_Analysis/
├── app.js                  # Node.js server entry point
├── app.py                  # Python entry point (audio processing)
├── python_files/           # Python helper modules
├── middleware/             # Express middleware
├── models/                 # Data models
├── views/                  # Front-end templates
├── public/media/images/    # Static assets
├── uploads/                # Uploaded call recordings
├── labels.json             # Sample output: labelled transcript
├── package.json            # Node dependencies
├── Requirements.txt        # Python dependencies
└── README.md
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Server | Node.js |
| Processing | Python |
| Front end | <!-- TODO: EJS / Handlebars / React? --> |
| Database | <!-- TODO: MongoDB / none? --> |
| Speech / ML | <!-- TODO: Whisper, pyannote, etc. --> |

---

## 🚀 Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- Python 3.9+
- <!-- TODO: ffmpeg, MongoDB, GPU, API keys — whatever is required -->

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Jaraws12/Call_Centre_Analysis.git
cd Call_Centre_Analysis

# 2. Install Node dependencies
npm install

# 3. Install Python dependencies
pip install -r Requirements.txt
```

### Configuration

<!-- TODO: list any environment variables, e.g. -->
```bash
# .env
PORT=3000
# HF_TOKEN=...        # if using pyannote / Hugging Face models
# MONGO_URI=...       # if using a database
```

### Run

```bash
# Start the Python service
python app.py

# In a second terminal, start the web server
node app.js
```

Then open **http://localhost:3000** <!-- TODO: confirm port -->.

---

## 📄 Output format

Processed calls are represented as a list of labelled segments. Each segment records who spoke, what was said, and when:

```json
{
  "labels": [
    {
      "category": "SPEAKER_TYPE",
      "value": "AGENT",
      "text": " Thank you for calling Martha's Flowers. How may I assist you?",
      "start": 0,
      "end": 62,
      "metadata": {
        "speaker_id": "SPEAKER_00",
        "start_time": 0,
        "end_time": 3.26
      }
    }
  ]
}
```

| Field | Meaning |
|-------|---------|
| `category` | Type of label (`SPEAKER_TYPE`) |
| `value` | `AGENT` or `CLIENT` |
| `text` | Transcribed utterance |
| `start` / `end` | Character offsets in the full transcript |
| `metadata.speaker_id` | Diarization speaker ID |
| `metadata.start_time` / `end_time` | Position in the audio, in seconds |

`labels.json` in this repo is a full worked example: a ~108-second florist order call split into agent and client turns.

---

## 📊 Example use cases

- Measure **talk-time ratio** between agent and client
- Find **long silences** or slow responses using timestamps
- Check call-script **compliance** (greeting, confirmation, closing)
- Feed transcripts into sentiment or topic models

---

## 🗺️ Roadmap

- [ ] Sentiment analysis per speaker
- [ ] Call summarisation
- [ ] Dashboard for aggregate metrics
- [ ] Batch upload
<!-- TODO: edit to match your real plans -->

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

## 📜 License

<!-- TODO: add a LICENSE file (MIT is a common default) and name it here -->

## 👤 Author

**Swaraj** · [@Jaraws12](https://github.com/Jaraws12)
<!-- TODO: add team name / collaborators if this was a team project -->
