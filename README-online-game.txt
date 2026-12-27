TIẾN LÊN MIỀN NAM — ONLINE ROOM VERSION

Files:
- index.html: browser game interface
- server.js: Node.js + Socket.IO server (required for online rooms)

Run locally:
1. Install Node.js (LTS).
2. Put index.html and server.js in the same folder.
3. Open a terminal in that folder and run:
   npm init -y
   npm install express socket.io
   node server.js
4. Open http://localhost:3000

For friends on other networks/devices:
- Deploy this folder to a Node.js hosting service that supports WebSockets.
- Share the deployed HTTPS website URL with friends.
- Do not share localhost; localhost only works on the same device.

Notes:
- Four human seats; room creator is host; host starts when all four are connected.
- Room state, card dealing, turn validation, and card-play validation are handled by the server.
- This starter version keeps rooms in server memory. Restarting the server clears rooms.
- Reconnection recovery and full scoring/optional house rules from the original single-player version are not yet included.
