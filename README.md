# Protoface Realtime Node SDK

Node.js and React SDK for adding a Protoface Realtime avatar to a voice AI web app.

## About Protoface

Protoface provides low-cost APIs for frontier LLMs, generative media, and realtime avatars. Power coding agents, generate video, images, audio, and 3D assets, or add a live avatar to your voice agent—all with one API key. Pay as you go, with no required subscription.

For text generation and coding agents, start with [LLM Quickstart](https://docs.protoface.com/guides/llm-inference).

Get a **free** API key at [protoface.com](https://protoface.com/?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=protoface-sdk-node).

Read the docs at [docs.protoface.com](https://docs.protoface.com/?utm_source=github&utm_medium=referral&utm_campaign=github_docs&utm_content=protoface-sdk-node).

To see complete app examples for OpenAI Realtime, Vapi, ElevenLabs, Agora, and other providers, visit the [quickstart repo](https://github.com/protoface-ai/protoface-quickstart).

## Installation

```bash
npm install protoface-client
```

## Usage

Create a client with your Protoface avatar details and LiveKit room credentials, then start the session after your media elements are mounted.

```ts
import { ProtofaceClient } from "protoface-client";

const client = new ProtofaceClient({
  apiKey: "PROTOFACE-API-KEY",
  avatarId: "av_stock_001",
  livekitUrl: "wss://YOUR-LIVEKIT-PROJECT.livekit.cloud",
  roomName: "room_123",
  participantToken: "BROWSER-PARTICIPANT-TOKEN",
  workerToken: "PROTOFACE-WORKER-TOKEN",
  videoElement,
  audioElement
});

await client.start();
```

Keep API keys and LiveKit secrets on your server in production. The browser should receive short-lived room credentials from your own route.

## React

React apps can use the hook export for the same client lifecycle.

```ts
import { useProtofaceClient } from "protoface-client/react";
```

The hook exposes `start`, `stop`, `sendAudioData`, `listenToMediaStreamTrack`, `clearBuffer`, `status`, and `error`.

## Protoface-Run Conversations

For conversations created from a Protoface embed ID, use `protoface-client/react` or `protoface-client/conversation`. This flow never exposes Protoface API keys, worker tokens, or LiveKit room credentials to your browser code.

```tsx
import { ProtofaceAvatar, useProtofaceConversation } from "protoface-client/react";

export function Conversation() {
  const conversation = useProtofaceConversation({ embedId: "YOUR_EMBED_ID" });

  return (
    <>
      <ProtofaceAvatar conversation={conversation.conversation} />
      <button onClick={() => void conversation.requestPermissions()}>
        Allow device access
      </button>
      <button onClick={() => void conversation.acceptConsent()}>
        Continue
      </button>
      <button onClick={() => void conversation.start()}> 
        Start conversation
      </button>
    </>
  );
}
```

Your UI owns the visible flow: device access, privacy acknowledgement, ready-to-begin state, avatar placement, transcript display, and errors. The SDK coordinates setup, LiveKit connection, media attachment, microphone publishing, optional computer vision snapshots, events, and cleanup.

## How It Works

The package connects a browser app to a Protoface avatar session:

1. Your server creates or returns the LiveKit room credentials.
2. `ProtofaceClient.start()` connects the browser to the avatar session.
3. Your voice provider produces assistant audio.
4. The app passes that audio to Protoface so the avatar speaks naturally.

Audio bytes sent with `sendAudioData` should be PCM16, 16 kHz, mono. If your provider exposes a browser `MediaStreamTrack`, pass it to `listenToMediaStreamTrack`.

## Protoface: More Quickstarts

Protoface integrates with popular voice AI platforms.

Clone a starter repo, add your keys to the environment file, and run.

If an SDK or plugin is available separately, we've linked to it instead.

| Platform | Link |
| --- | --- |
| LiveKit | [Plugin](https://github.com/livekit/agents/tree/main/livekit-plugins/livekit-plugins-protoface) [Official Docs](https://docs.livekit.io/agents/models/avatar/plugins/protoface/)|
| Pipecat | [Plugin](https://github.com/protoface-ai/protoface-plugin-pipecat) [Official Docs](https://docs.pipecat.ai/api-reference/server/services/video/protoface)|
| Protoface Managed Conversations | [Starter Repo](https://github.com/protoface-ai/protoface-quickstart-conversations) |
| Agora | [Starter Repo](https://github.com/protoface-ai/protoface-quickstart-agora) |
| Vapi | [Starter Repo](https://github.com/protoface-ai/protoface-quickstart-vapi) |
| ElevenLabs Agents | [Starter Repo](https://github.com/protoface-ai/protoface-quickstart-elevenlabs-agents) |
| OpenAI Realtime | [Starter Repo](https://github.com/protoface-ai/protoface-quickstart-openai-realtime) |
| VideoSDK | [Starter Repo](https://github.com/protoface-ai/protoface-quickstart-videosdk) |
| Python | [SDK](https://github.com/protoface-ai/protoface-sdk-python) |
| Node.js | [SDK](https://github.com/protoface-ai/protoface-sdk-node) |
