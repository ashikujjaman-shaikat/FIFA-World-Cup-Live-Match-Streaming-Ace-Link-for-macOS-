# FIFA World Cup Live Streaming Setup (Ace Link for macOS)

## Official Repository
- https://github.com/blaise-io/acelink

---

## Overview

This guide explains how to set up **Ace Link** on macOS using Docker and stream live sports content via media players such as VLC.

---

## Prerequisites

### 1. Docker Desktop

Ensure Docker Desktop is installed and running on your system, as Ace Link depends on Docker for backend services.

Download and install Docker Desktop from the official website before proceeding.

---

### 2. Install Ace Link (Homebrew)

Install Ace Link using Homebrew:

```bash
brew install --cask ace-link
```

---

### 3. Run Ace Link Docker Container

Start the Ace Link service using the following command:

```bash
docker run --platform=linux/amd64 --rm -p 6878:6878 blaiseio/acelink
```

> **Important:** Keep this terminal session running while streaming. Do not close it.

---

## Streaming Instructions

### Step 1: Obtain Content ID

Search for the desired live event or channel and retrieve the **Content ID** from:

- https://search-ace.stream

For better streaming selection, you may consider searching for the following sports channels:

- FOX Sports 1 HD [US] 
- FOX Sports HD [US]
- **BeIN Sports 1 [BE]** *(Recommended for FIFA World Cup live matches)*  
  - Channel ID: `bba1905fcd1c4975aec544047bf8e4cd23ce3fe0`
- BeIN Sports 2 [BE]
- BeIN Sports 3 [BE]
- beIN SPORTS HABER [TR]
- BeIN Movies Turk
- beIN Sports 1 HD [Middle East]
- Sky Sports Main Event [UK]
- ESPN HD [US / International coverage]

> ⚠️ Channel availability may vary depending on region and stream source.

---

### Step 2: Launch VLC Media Player

Open **VLC Media Player** on macOS.

---

### Step 3: Open Network Stream

Navigate to:

```text
File → Open Network
```

---

### Step 4: Configure Stream URL

Enter the following URL in VLC, replacing `YOUR_CONTENT_ID` with the actual Content ID:

```text
http://localhost:6878/ace/getstream?id=YOUR_CONTENT_ID
```

---

### Example

```text
http://localhost:6878/ace/getstream?id=1234567890abcdef
```

---

### Step 5: Start Playback

Click **Open** to begin streaming the live content.

---

## Troubleshooting

### Docker Service Not Running
- Ensure Docker Desktop is running
- Verify with:
```bash
docker ps
```

---

### Stream Not Loading
- Validate the Content ID
- Restart the Docker container if needed

---

### VLC Playback Issues
- Ensure port `6878` is not blocked or already in use
- Restart VLC and retry

---

## Useful Commands

### Start Ace Link Container
```bash
docker run --platform=linux/amd64 --rm -p 6878:6878 blaiseio/acelink
```

### Check Running Containers
```bash
docker ps
```

### Stop Container
Press:
```text
Ctrl + C
```

---

## Stream URL Format

```text
http://localhost:6878/ace/getstream?id=<CONTENT_ID>
```

---

## Notes

- The Docker container must remain running during streaming sessions
- A stable internet connection is required for uninterrupted playback
- Supported media players: VLC, MPV, IINA
