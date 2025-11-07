# Testing the WebSocket Server

## Option 1: Using wscat (Recommended)

`wscat` is a WebSocket client for the command line.

### Install wscat:
```bash
npm install -g wscat
```

### Test the server:

1. Start your server in one terminal:
```bash
npm start
```

2. Open another terminal and connect with wscat:
```bash
wscat -c ws://localhost:3000
```

3. Once connected, you'll see:
```
Connected (press CTRL+C to quit)
>
```

4. Send a message (JSON format):
```json
{"text": "Hello from wscat!"}
```

5. Open multiple wscat connections in different terminals to see the broadcast in action:

**Terminal 1:**
```bash
wscat -c ws://localhost:3000
> {"text": "Message from client 1"}
```

**Terminal 2:**
```bash
wscat -c ws://localhost:3000
> {"text": "Message from client 2"}
```

Both clients will receive all messages sent by any client!

---

## Option 2: Using websocat

`websocat` is another powerful WebSocket CLI tool.

### Install websocat:

**macOS (using Homebrew):**
```bash
brew install websocat
```

**Or download from:** https://github.com/vi/websocat/releases

### Test the server:

```bash
websocat ws://localhost:3000
```

Then type your messages:
```json
{"text": "Hello from websocat!"}
```

---

## Option 3: Using curl (for HTTP health check)

Test the health endpoint:
```bash
curl http://localhost:3000/health
```

Expected response:
```json
{
  "status": "ok",
  "connectedClients": 0,
  "uptime": 123.456
}
```

---

## Option 4: Using Node.js Script

Create a test client script:

**test-client.js:**
```javascript
const WebSocket = require('ws');

const ws = new WebSocket('ws://localhost:3000');

ws.on('open', () => {
  console.log('Connected to server');

  // Send a message every 2 seconds
  setInterval(() => {
    const message = {
      text: `Message at ${new Date().toLocaleTimeString()}`
    };
    console.log('Sending:', message);
    ws.send(JSON.stringify(message));
  }, 2000);
});

ws.on('message', (data) => {
  const message = JSON.parse(data);
  console.log('Received:', message);
});

ws.on('close', () => {
  console.log('Disconnected from server');
});

ws.on('error', (error) => {
  console.error('Error:', error);
});
```

Run it:
```bash
node test-client.js
```

Run multiple instances:
```bash
# Terminal 1
node test-client.js

# Terminal 2
node test-client.js

# Terminal 3
node test-client.js
```

---

## Option 5: Using Python

**test_client.py:**
```python
import asyncio
import websockets
import json
from datetime import datetime

async def test_client():
    uri = "ws://localhost:3000"

    async with websockets.connect(uri) as websocket:
        print("Connected to server")

        # Send a message
        message = {"text": f"Hello from Python at {datetime.now()}"}
        await websocket.send(json.dumps(message))
        print(f"Sent: {message}")

        # Receive messages
        while True:
            response = await websocket.recv()
            data = json.loads(response)
            print(f"Received: {data}")

asyncio.run(test_client())
```

Install dependencies:
```bash
pip install websockets
```

Run it:
```bash
python test_client.py
```

---

## Quick Test Scenarios

### Scenario 1: Basic Broadcast
1. Start server: `npm start`
2. Terminal 1: `wscat -c ws://localhost:3000`
3. Terminal 2: `wscat -c ws://localhost:3000`
4. Send message from Terminal 1: `{"text": "Hello!"}`
5. See it appear in Terminal 2

### Scenario 2: Multiple Clients
1. Start server
2. Open 5 wscat connections
3. Send messages from any client
4. Watch all clients receive every message

### Scenario 3: Client Count
1. Start server
2. Open wscat: `wscat -c ws://localhost:3000`
3. Watch the client count update
4. Open more connections and see the count increase
5. Close connections and see it decrease

### Scenario 4: Reconnection
1. Connect with wscat
2. Stop the server (CTRL+C)
3. Restart the server
4. Connect again with wscat
5. Everything works as expected

---

## Expected Message Flow

### When connecting:
```json
{
  "type": "system",
  "message": "Connected to WebSocket server",
  "timestamp": "2024-11-07T14:10:00.000Z",
  "clientCount": 1
}
```

### When another client connects:
```json
{
  "type": "clientCount",
  "count": 2,
  "timestamp": "2024-11-07T14:10:05.000Z"
}
```

### When a message is broadcast:
```json
{
  "type": "message",
  "data": {"text": "Hello everyone!"},
  "timestamp": "2024-11-07T14:10:10.000Z"
}
```

---

## Troubleshooting

**Connection refused:**
- Make sure the server is running (`npm start`)
- Check if port 3000 is available
- Try a different port: `PORT=8080 npm start` and connect to `ws://localhost:8080`

**Messages not broadcasting:**
- Ensure you're sending valid JSON: `{"text": "your message"}`
- Check server logs for error messages

**wscat not found:**
- Install globally: `npm install -g wscat`
- Or use npx: `npx wscat -c ws://localhost:3000`
