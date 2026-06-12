# FIFA World Cup Live Streaming Setup (Ace Link for macOS)

## Official Repository
- https://github.com/blaise-io/acelink

---

## Overview

This guide explains how to set up **Ace Link** on macOS using Docker and stream live content via a media player such as VLC.

---

## Prerequisites

### 1. Docker Desktop

Ensure that **Docker Desktop** is installed and running on your system, as Ace Link depends on Docker for backend services.

Download Docker Desktop from the official website and complete the installation before proceeding.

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

> **Important:** This process must remain active while streaming. Do not close the terminal session.

---

## Streaming Instructions

### Step 1: Obtain Content ID

Search for the desired event and retrieve the **Content ID** from:

- https://search-ace.stream

---

### Step 2: Launch VLC Media Player

Open **VLC Media Player** on your macOS device.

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

#### Example:

```text
http://localhost:6878/ace/getstream?id=1234567890abcdef
```

---

### Step 5: Start Playback

Click **Open** to begin streaming the live content.

---

## Troubleshooting

### Docker Service Not Running
- Confirm Docker Desktop is active
- Verify running containers:
```bash
docker ps
```

---

### Stream Not Loading
- Validate the Content ID
- Restart the Docker container if required

---

### VLC Playback Issues
- Ensure port `6878` is not blocked or in use
- Restart VLC and retry the stream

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

### Stop Running Container
Terminate the process using:
```text
Ctrl + C
```

---

## Stream URL Format

```text
http://localhost:6878/ace/getstream?id=<CONTENT_ID>
```

Replace `<CONTENT_ID>` with the identifier obtained from the source platform.

---

## Notes

- The Docker container must remain running during streaming sessions.
- A stable internet connection is required for uninterrupted playback.
- Compatible media players include VLC, MPV, and IINA.
