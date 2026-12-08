# ⚔️ KnightCut

### AI-Powered Video Clipping & Editing Studio

Turn long videos and live streams into engaging, captioned short-form videos with AI.

**KnightCut** is an AI-powered video clipping and editing platform designed to automatically identify engaging moments, generate short clips, add dynamic captions, and prepare content for social media.

Built for content creators, streamers, and video editors who want to create more content with less manual effort.

---

## ✨ Features

- **AI-Powered Clip Detection:** Automatically identifies engaging moments in long videos.
- **Multi-Platform Video Support:** Supports YouTube, Twitch, Kick, and uploaded video files.
- **Automatic Transcription:** Converts speech into text locally.
- **Smart AI Titles:** Generates engaging titles and hooks for selected clips.
- **Dynamic Captions:** Adds word-by-word captions with multiple visual styles.
- **Vertical Video Conversion:** Automatically formats clips into a 9:16 aspect ratio.
- **Live Stream Clipping:** Records live streams and identifies potential highlights.
- **Creator Workspaces:** Manage individual creators, settings, and clipping preferences.
- **Social Media Publishing:** Supports publishing workflows for YouTube, Instagram, and TikTok.
- **Multiple AI Providers:** Connect different AI services or local models.
- **Private Local Storage:** Keep videos, clips, and application data on your own infrastructure.
- **Self-Hosting:** Run KnightCut on your computer or deploy it to your own server.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application |
| FastAPI | Backend server |
| HTML, CSS, JavaScript | Frontend |
| FFmpeg | Video processing and rendering |
| yt-dlp | Video retrieval |
| sherpa-onnx | Speech recognition |
| NVIDIA Parakeet | English speech transcription |
| Chroma / AI integrations | As configured by the application |
| PostgreSQL / SQLite | Data storage |
| Docker | Deployment |
| AI APIs | Intelligent clip selection and title generation |

## 🚀 Getting Started

### Prerequisites

Install the following:

- Python 3.10 or newer
- FFmpeg
- Git
- An API key from a supported AI provider

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project

```bash
cd KnightCut
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root.

```env
KNIGHTCUT_AI_PROVIDER=gemini
KNIGHTCUT_AI_MODELS=gemini-2.5-flash
KNIGHTCUT_AI_KEY=your_api_key_here

KNIGHTCUT_ACCOUNTS=0
KNIGHTCUT_DATA=./data
```

Use the variable names supported by your installed KnightCut version.

### 5. Run KnightCut

```bash
python -m studio.server
```

### 6. Open the application

Visit:

```text
http://127.0.0.1:8765
```

Configure your AI provider from the dashboard before generating clips.

## 🤖 Supported AI Providers

KnightCut is designed to work with multiple AI providers.

| Provider | Service |
|---|---|
| Gemini | Google |
| OpenAI | OpenAI |
| Grok | xAI |
| Groq | Groq |
| OpenRouter | OpenRouter |
| Claude | Anthropic |
| DeepSeek | DeepSeek |
| Mistral | Mistral |
| Ollama | Local AI |
| LM Studio | Local AI |
| Custom | OpenAI-compatible APIs |

A compatible AI model and valid credentials are required for AI-powered clip selection.

## 🎬 How It Works

1. Provide a video URL or upload a video file.
2. KnightCut processes and transcribes the audio.
3. AI analyzes the transcript and identifies engaging moments.
4. The application extracts selected video segments.
5. Captions, titles, and visual formatting are applied.
6. Finished clips are available for review and publishing.

## 📂 Project Structure

```text
KnightCut/
│
├── studio/
│   ├── server.py
│   ├── ai.py
│   └── ...
│
├── web/
│   ├── HTML files
│   ├── CSS files
│   └── JavaScript files
│
├── tests/
│
├── deploy/
│
├── tools/
│
├── secrets/
│
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── .gitignore
├── LICENSE
├── TRADEMARKS.md
├── DEPLOY.md
└── README.md
```

## 🐳 Docker Deployment

KnightCut can also be deployed using Docker.

```bash
docker compose up -d --build
```

For detailed server deployment instructions, see [DEPLOY.md](DEPLOY.md).

## 🔐 Security & Privacy

KnightCut is designed with privacy and security in mind.

- API keys should be stored in environment variables.
- Sensitive credentials should never be committed to GitHub.
- User data is stored in separate application storage.
- Passwords are stored using secure password hashing.
- Local speech transcription runs on your own machine.
- Account authentication can be enabled for shared deployments.

**Important:** Enable authentication before exposing a self-hosted installation to other users or the public internet.

## 🧪 Running Tests

Run the test suite:

```bash
python tests/run.py
```

## 📋 Responsible Usage

Users are responsible for ensuring that they have the necessary rights and permissions to download, process, edit, and publish videos.

Please respect copyright laws, platform terms of service, and the rights of original content creators.

## 🗺️ Roadmap

- [x] AI-powered clip detection
- [x] Automatic transcription
- [x] Dynamic captions
- [x] Vertical video rendering
- [x] Multiple AI provider support
- [x] Creator workspaces
- [x] Live stream clipping
- [ ] More advanced caption customization
- [ ] Improved AI highlight detection
- [ ] Additional editing capabilities
- [ ] More publishing integrations

## 👨‍💻 Author

**Avinash Kumar Singh**

Creator and Developer of KnightCut.

## 📄 License

KnightCut is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.

Third-party libraries, models, and assets remain subject to their respective licenses.

---

<p align="center">
  **KnightCut — Create More. Edit Less.**
</p>
