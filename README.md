# UzRoulette — Node.js and WebRTC random video chat prototype

**UzRoulette** is an experimental browser-based, one-to-one video and text chat application with an Uzbek-language interface. It demonstrates peer matching, camera and microphone controls, and WebRTC signaling using Node.js, Express and Socket.IO. It is a developer prototype for controlled, consent-based testing, not a production-ready chat service.

[Browse source](https://github.com/ja7eg/uzroulett) · [Download source ZIP](https://github.com/ja7eg/uzroulett/archive/refs/heads/main.zip) · [O‘zbekcha](#ozbekcha)

## Features in the current source

| Feature | Implementation |
| --- | --- |
| Random one-to-one matching | In-memory waiting queue and partner assignment |
| Video and audio | Browser WebRTC peer connection |
| Text chat | Socket.IO messages between the matched participants |
| Next stranger | Disconnect and find another available partner |
| Media controls | Enable or disable camera and microphone tracks |
| Online counter | Connected Socket.IO client count |
| Interface | Uzbek labels, dark styling, responsive layout |

## Quick start (local development)

Requirements: Node.js and npm. Install the dependencies from the lockfile and run the server.

```bash
git clone https://github.com/ja7eg/uzroulett.git
cd uzroulett
npm ci
node server.js
```

Open `http://localhost:3000` in two browser windows in a controlled test with consenting participants. Allow browser camera and microphone permissions only if you want to test media. The server's current listening port is 3000.

## How it works

- `server.js`: Express static file serving, the matchmaking queue, partner messaging, and forwarding WebRTC signaling between paired sockets.
- `public/index.html`: HTML/CSS interface, Socket.IO client, WebRTC peer connections, media controls, text chat and responsive layout.
- `package.json` and `package-lock.json`: Express 5 and Socket.IO 4 dependencies.

Socket.IO handles matching, text messages and WebRTC offer/answer/candidate messages. The browser peer connection handles audio and video. The client uses public Google STUN servers; no TURN relay is configured.

## Important limitations and safety

- This is a prototype. No authentication, age checks, reporting, blocking, content moderation, or abuse-prevention system is implemented in the current source.
- A matched client may trigger a browser media-permission request even before the camera button is pressed. Camera and microphone toggles disable tracks, but do not stop the media stream completely.
- Do not expose the prototype to arbitrary users or minors. Public deployment needs safety design, consent and privacy controls, secure transport, moderation, and connection resilience.
- Some network configurations may fail without TURN. The matching queue runs in memory and is not designed for horizontal scaling.
- The browser generally requires a secure context (HTTPS or localhost) for camera and microphone access.
- The package's test script is a placeholder. No automated test suite or independently verified public demo is included in this repository.

## FAQ

**How can I study random video chat implementation with WebRTC?**  
This project is a compact example of Node.js matchmaking and Socket.IO signaling with browser RTCPeerConnection.

**Does UzRoulette support text chat?**  
Yes, the server forwards text messages to the connected partner within the current session.

**Can I deploy it as a public chat service?**  
Not safely in its current state. Authentication, consent, age-appropriate protections, reporting and moderation need to be designed and tested first.

**Where is the actual application source?**  
This repository, `ja7eg/uzroulett`, contains the client and server. The similarly named `uzroulette` repository does not currently contain the application.

## O‘zbekcha

UzRoulette — Node.js, Express, Socket.IO va WebRTC asosidagi birga-bir video, audio va matnli suhbat prototipi. Loyiha tasodifiy suhbatdosh ulash, onlayn foydalanuvchilar soni, kamera va mikrofon boshqaruvini namoyish etadi. U faqat rozilik asosidagi nazorat qilinadigan testlar uchun; ommaviy foydalanish uchun hali xavfsizlik va moderatsiya tizimlari tayyor emas.

Kodni o‘rganish va xatolar haqida xabar berish: [GitHub Issues](https://github.com/ja7eg/uzroulett/issues).
