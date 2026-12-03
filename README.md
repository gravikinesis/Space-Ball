# Space Ball

Top-down 5v5 wasteland sport. Draw paths with the mouse to move your players in real time.

**Play:** https://gravikinesis.github.io/space-ball/

## Play a friend online

No account needed. Both players open the link above, go to **Online → Play a friend**.
One presses **Host a match** and sends the invite link (or the 6-letter code).
The other opens the link (or types the code) and presses **Join**.

The two browsers connect directly to each other (WebRTC, via the free PeerJS service).
The host's browser runs the match; the friend's browser sends orders and shows the result.

## Files

- `index.html` – the whole game (three.js loaded from a CDN)
- `bruiser.json` – the 3D player model
- `vendor/peerjs.min.js` – PeerJS 1.5.5 (MIT) for the direct browser-to-browser link

The same `index.html` also runs as a claude.ai Artifact, where friend matches use the Artifact's live room instead.
