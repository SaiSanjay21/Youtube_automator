# 🎬 Reddit to YouTube Automation Workflow

> **Automated AI-Powered Video Creation Pipeline** - Transform Reddit posts into engaging YouTube videos with AI avatars, all triggered via Telegram.

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![Telegram](https://img.shields.io/badge/Telegram-Trigger-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://telegram.org/)
[![YouTube](https://img.shields.io/badge/YouTube-Upload-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/)

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Workflow Description](#-workflow-description)
- [Architecture Diagram](#-architecture-diagram)
- [Prerequisites](#-prerequisites)
- [Setup Guide](#-setup-guide)
- [Usage](#-usage)
- [Node Details](#-node-details)
- [Troubleshooting](#-troubleshooting)
- [License](#-license)

---

## 🎯 Overview

This n8n workflow automates the entire process of creating YouTube videos from Reddit content. Simply send a Reddit post URL via Telegram, and the workflow will:

1. **Extract content** from the Reddit post and comments
2. **Generate an engaging script** using Google Gemini AI
3. **Create a voiceover** using ElevenLabs text-to-speech
4. **Generate an AI avatar video** using HeyGen
5. **Upload the video** to YouTube
6. **Notify you** via Telegram with the video link

---

## 📋 Workflow Description

### Workflow Name: `i to a` (Idea to Avatar)

This workflow transforms Reddit discussions into polished YouTube videos through a fully automated pipeline. It leverages multiple AI services to handle content extraction, script writing, voice synthesis, and avatar video generation.

### Key Features

| Feature | Description |
|---------|-------------|
| 🤖 **AI Script Writing** | Google Gemini generates engaging Instagram/YouTube-style scripts |
| 🎙️ **Voice Synthesis** | ElevenLabs creates natural-sounding voiceovers |
| 👤 **AI Avatar** | HeyGen generates realistic avatar videos |
| 📱 **Telegram Control** | Trigger and receive notifications via Telegram |
| 📤 **Auto Upload** | Automatically uploads to YouTube with title |

---

## 🗺️ Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                          REDDIT TO YOUTUBE AUTOMATION WORKFLOW                              │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

 ┌──────────────────┐
 │                  │
 │    TELEGRAM      │
 │    TRIGGER       │───┐
 │                  │   │
 └──────────────────┘   │
                        ▼
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  PHASE 1: TEXT EXTRACTION                                                    │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │                                                                              │
 │   ┌─────────────┐     ┌─────────────┐     ┌──────────────────────────────┐  │
 │   │   Edit      │     │   AI Agent  │     │  Structured Output Parser    │  │
 │   │   Fields    │────▶│  (Gemini)   │◀────│  (Extract link, subreddit,   │  │
 │   │             │     │             │     │   postId)                    │  │
 │   └─────────────┘     └──────┬──────┘     └──────────────────────────────┘  │
 │                              │                                              │
 └──────────────────────────────┼──────────────────────────────────────────────┘
                                │
                   ┌────────────┴────────────┐
                   ▼                         ▼
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  PHASE 2: REDDIT DATA EXTRACTION                                             │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │                                                                              │
 │   ┌─────────────┐                    ┌─────────────────────────────────────┐ │
 │   │  Get Reddit │                    │  Get Many Comments in Post          │ │
 │   │    Post     │                    │                                     │ │
 │   └──────┬──────┘                    └──────────────┬──────────────────────┘ │
 │          │                                          │                        │
 │          │                                          ▼                        │
 │          │                           ┌─────────────────────────────────────┐ │
 │          │                           │  JavaScript Code                    │ │
 │          │                           │  (Extract comment content & replies)│ │
 │          │                           └──────────────┬──────────────────────┘ │
 │          │                                          │                        │
 │          │                                          ▼                        │
 │          │                           ┌─────────────────────────────────────┐ │
 │          │                           │  Edit Fields                        │ │
 │          │                           │  (Format comments data)             │ │
 │          │                           └──────────────┬──────────────────────┘ │
 │          │                                          │                        │
 │          └────────────────┬─────────────────────────┘                        │
 │                           ▼                                                  │
 │                    ┌─────────────┐                                           │
 │                    │    MERGE    │                                           │
 │                    │  (Combine)  │                                           │
 │                    └──────┬──────┘                                           │
 │                           │                                                  │
 └───────────────────────────┼──────────────────────────────────────────────────┘
                             │
                             ▼
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  PHASE 3: SCRIPT GENERATION                                                  │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │                                                                              │
 │   ┌─────────────────────────────────────────────────────────────────────┐   │
 │   │                         AI AGENT 1                                  │   │
 │   │   ┌─────────────────────────────────────────────────────────────┐   │   │
 │   │   │  Google Gemini Chat Model                                   │   │   │
 │   │   │  • Writes engaging scripts for Instagram/YouTube reels      │   │   │
 │   │   │  • Less than 175 words with engaging hook and CTA           │   │   │
 │   │   │  • Natural human-like writing style                         │   │   │
 │   │   └─────────────────────────────────────────────────────────────┘   │   │
 │   │                              │                                      │   │
 │   │                              ▼                                      │   │
 │   │   ┌─────────────────────────────────────────────────────────────┐   │   │
 │   │   │  Structured Output Parser                                   │   │   │
 │   │   │  Output: { "script": "...", "title": "..." }                │   │   │
 │   │   └─────────────────────────────────────────────────────────────┘   │   │
 │   └─────────────────────────────────────────────────────────────────────┘   │
 │                                                                              │
 └───────────────────────────────────────────────────────────────────────────────┘
                             │
                             ▼
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  PHASE 4: AVATAR VIDEO CREATION                                              │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │                                                                              │
 │ ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌───────────────┐  │
 │ │  ElevenLabs  │   │   HeyGen     │   │   HeyGen     │   │    Wait       │  │
 │ │    TTS       │──▶│   Upload     │──▶│   Avatar     │──▶│  (3 minutes)  │  │
 │ │              │   │   Asset      │   │   Creation   │   │               │  │
 │ └──────────────┘   └──────────────┘   └──────────────┘   └───────┬───────┘  │
 │                                                                   │         │
 │                                                                   ▼         │
 │                                       ┌──────────────┐   ┌───────────────┐  │
 │                                       │   Download   │◀──│  Fetch HeyGen │  │
 │                                       │    Video     │   │    Video      │  │
 │                                       └──────┬───────┘   └───────────────┘  │
 │                                              │                              │
 └──────────────────────────────────────────────┼──────────────────────────────┘
                                                │
                                                ▼
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  PHASE 5: YOUTUBE UPLOAD                                                     │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │                                                                              │
 │   ┌─────────────────────────────────────────────────────────────────────┐   │
 │   │                      YouTube Upload                                 │   │
 │   │   • Category: Science & Technology (28)                             │   │
 │   │   • Region: India (IN)                                              │   │
 │   │   • Title: Generated by AI                                          │   │
 │   └─────────────────────────────────────────────────────────────────────┘   │
 │                                                                              │
 └───────────────────────────────────────────────────────────────────────────────┘
                                                │
                                                ▼
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │  PHASE 6: NOTIFICATION                                                       │
 ├──────────────────────────────────────────────────────────────────────────────┤
 │                                                                              │
 │   ┌─────────────────────────────────────────────────────────────────────┐   │
 │   │                  Telegram Notification                              │   │
 │   │   "Video uploaded successfully!! Here is the link: [YouTube URL]"   │   │
 │   └─────────────────────────────────────────────────────────────────────┘   │
 │                                                                              │
 └──────────────────────────────────────────────────────────────────────────────┘
```

### Simplified Flow Diagram

```
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│Telegram │────▶│  Reddit │────▶│  Gemini │────▶│ElevenLabs────▶│ HeyGen  │────▶│ YouTube │
│ Trigger │     │   API   │     │   AI    │     │   TTS   │     │  Avatar │     │ Upload  │
└─────────┘     └─────────┘     └─────────┘     └─────────┘     └─────────┘     └─────────┘
     │                                                                                │
     │                                                                                │
     └──────────────────────────── Notification ◀─────────────────────────────────────┘
```

---

## 📋 Prerequisites

Before setting up this workflow, ensure you have:

### Software Requirements

- [n8n](https://n8n.io/) - Workflow automation platform (self-hosted or cloud)
- Node.js 18+ (if self-hosting n8n)

### Required API Accounts & Credentials

| Service | Purpose | Sign-up Link |
|---------|---------|--------------|
| **Telegram Bot** | Trigger workflow & notifications | [BotFather](https://t.me/botfather) |
| **Reddit API** | Fetch posts and comments | [Reddit Apps](https://www.reddit.com/prefs/apps) |
| **Google Gemini** | AI script generation | [Google AI Studio](https://aistudio.google.com/) |
| **ElevenLabs** | Text-to-speech conversion | [ElevenLabs](https://elevenlabs.io/) |
| **HeyGen** | AI avatar video generation | [HeyGen](https://www.heygen.com/) |
| **YouTube API** | Video upload | [Google Cloud Console](https://console.cloud.google.com/) |

---

## ⚙️ Setup Guide

### Step 1: Install n8n

**Option A: Docker (Recommended)**
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

**Option B: npm**
```bash
npm install n8n -g
n8n start
```

### Step 2: Import the Workflow

1. Open n8n in your browser (`http://localhost:5678`)
2. Click on **"Workflows"** in the sidebar
3. Click **"Import from File"**
4. Select the `workflow.json` file
5. Click **"Import"**

### Step 3: Configure Credentials

Navigate to **Settings → Credentials** and add the following:

#### 3.1 Telegram API
```
1. Message @BotFather on Telegram
2. Create a new bot with /newbot
3. Copy the API token
4. Add as "Telegram account" in n8n
```

#### 3.2 Reddit OAuth2
```
1. Go to https://www.reddit.com/prefs/apps
2. Create a new app (script type)
3. Note the client ID and secret
4. Configure OAuth2 in n8n with:
   - Client ID
   - Client Secret
   - Username & Password
```

#### 3.3 Google Gemini (PaLM) API
```
1. Visit https://aistudio.google.com/
2. Generate an API key
3. Add as "Google Gemini(PaLM) Api account" in n8n
```

#### 3.4 ElevenLabs API
```
1. Sign up at https://elevenlabs.io/
2. Go to Profile → API Keys
3. Generate a new API key
4. Add as "ElevenLabs account" in n8n
5. Note your preferred voice ID
```

#### 3.5 HeyGen API
```
1. Sign up at https://www.heygen.com/
2. Go to Settings → API
3. Generate an API key
4. Update the HTTP Request nodes with your API key
5. Note your avatar_id for video generation
```

#### 3.6 YouTube OAuth2
```
1. Create a project in Google Cloud Console
2. Enable YouTube Data API v3
3. Create OAuth2 credentials
4. Configure in n8n with client ID/secret
5. Authorize the application
```

### Step 4: Update Node Configurations

After importing, update these nodes with your specific values:

| Node | Parameter | Description |
|------|-----------|-------------|
| `Convert text to speech` | `voice` | Your ElevenLabs voice ID |
| `HeyGen Upload Asset` | `x-api-key` | Your HeyGen API key |
| `Heygen Avatar Creation` | `avatar_id` | Your HeyGen avatar ID |
| `Fetch Heygen Video` | `x-api-key` | Your HeyGen API key |

### Step 5: Activate the Workflow

1. Click on the workflow name to open it
2. Toggle the **"Active"** switch in the top-right corner
3. The Telegram webhook will now listen for messages

---

## 🚀 Usage

### Triggering the Workflow

1. **Open Telegram** and find your bot
2. **Send a Reddit post URL** with optional context:

```
https://www.reddit.com/r/technology/comments/abc123/amazing_new_discovery/

This is a great post about technology
```

### Example Input

```
https://www.reddit.com/r/sheffield/comments/1nf7kh6/guys_the_impossible_happened/

Add your own opinion or context here (optional)
```

### Expected Output

1. **Processing Time**: ~5-10 minutes (depending on video generation)
2. **Telegram Response**: 
   ```
   Video uploaded successfully!! Here is the link: https://www.youtube.com/watch?v=VIDEOID
   ```

### Workflow Stages

| Stage | Duration | Description |
|-------|----------|-------------|
| 1. Text Extraction | ~5 sec | Extract Reddit URL components |
| 2. Reddit Fetch | ~10 sec | Get post content and comments |
| 3. Script Generation | ~15 sec | AI generates video script |
| 4. Voice Synthesis | ~30 sec | Convert script to audio |
| 5. Avatar Creation | ~3 min | Generate HeyGen avatar video |
| 6. Video Upload | ~1 min | Upload to YouTube |
| 7. Notification | ~2 sec | Send Telegram message |

---

## 🔧 Node Details

### Complete Node List

| # | Node Name | Type | Description |
|---|-----------|------|-------------|
| 1 | Telegram Trigger | Trigger | Listens for incoming messages |
| 2 | Edit Fields | Transform | Extracts message text |
| 3 | AI Agent | AI | Parses Reddit URL with Gemini |
| 4 | Google Gemini Chat Model | AI | LLM for text parsing |
| 5 | Structured Output Parser | AI | Formats AI output as JSON |
| 6 | Get a post | Reddit | Fetches post content |
| 7 | Get many comments | Reddit | Fetches all comments |
| 8 | Code in JavaScript | Code | Processes comment data |
| 9 | Edit Fields1 | Transform | Formats comment data |
| 10 | Merge | Flow | Combines post and comments |
| 11 | AI Agent1 | AI | Generates video script |
| 12 | Google Gemini Chat Model1 | AI | LLM for script writing |
| 13 | Structured Output Parser1 | AI | Formats script and title |
| 14 | Convert text to speech | ElevenLabs | Generates voiceover |
| 15 | HeyGen Upload Asset | HTTP | Uploads audio to HeyGen |
| 16 | Heygen Avatar Creation | HTTP | Creates avatar video |
| 17 | Wait | Flow | Waits 3 min for processing |
| 18 | Fetch Heygen Video | HTTP | Gets video status/URL |
| 19 | Download Video | HTTP | Downloads video file |
| 20 | Upload a video | YouTube | Uploads to YouTube |
| 21 | Send a text message | Telegram | Sends confirmation |

---

## 🔍 Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **Telegram not triggering** | Verify bot token and webhook URL |
| **Reddit API errors** | Check OAuth2 credentials are valid |
| **Gemini quota exceeded** | Upgrade API plan or add retry logic |
| **ElevenLabs voice error** | Verify voice ID exists in your account |
| **HeyGen video pending** | Increase wait time (default: 3 min) |
| **YouTube upload fails** | Re-authorize OAuth2 credentials |

### Debugging Tips

1. **Enable Executions**: Settings → Executions → Save failed executions
2. **Check Logs**: Review n8n logs for detailed error messages
3. **Test Nodes**: Use "Execute Node" to test individual nodes
4. **Webhook URL**: Ensure your n8n instance is publicly accessible

---

## 📊 Estimated Costs (Per Video)

| Service | Cost Estimate |
|---------|---------------|
| Google Gemini | Free tier / ~$0.001 |
| ElevenLabs | ~$0.02 - $0.05 |
| HeyGen | ~$0.50 - $1.00 |
| YouTube | Free |
| **Total** | **~$0.52 - $1.06** |

---

## 🛡️ Security Notes

⚠️ **Important Security Considerations:**

1. **API Keys**: Never commit API keys to version control
2. **Credentials**: Use n8n's credential encryption
3. **Webhook Security**: Use HTTPS for production
4. **Rate Limiting**: Implement rate limits to prevent abuse
5. **Content Review**: Consider adding content moderation

---

## 📜 License

This project is provided as-is for educational and personal use. Please ensure compliance with all API terms of service.

---

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

---

<p align="center">
  Made with ❤️ using <a href="https://n8n.io/">n8n</a>
</p>
