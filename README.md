# WebSocket Broadcast Server

A simple Node.js Express server with WebSocket support that broadcasts messages to all connected clients.

## Features

- Real-time WebSocket communication
- Broadcast messages to all connected clients
- Track connected client count
- Auto-reconnection on disconnect
- Beautiful web-based test client
- Health check endpoint

## Setup

1. Install dependencies:
```bash
npm install
```

2. Start the server:
```bash
npm start
```

Or for development with auto-reload:
```bash
npm run dev
```

3. Open your browser and navigate to:
```
http://localhost:3000
```

## API

### WebSocket Connection

Connect to: `ws://localhost:3000`

### Message Format

Send messages as JSON:
```javascript
{
  "text": "Your message here"
}
```

### Message Types Received

**System Message:**
```javascript
{
  "type": "system",
  "message": "Connected to WebSocket server",
  "timestamp": "2024-01-01T12:00:00.000Z",
  "clientCount": 1
}
```

**Broadcast Message:**
```javascript
{
  "type": "message",
  "data": { "text": "Hello everyone!" },
  "timestamp": "2024-01-01T12:00:00.000Z"
}
```

**Client Count Update:**
```javascript
{
  "type": "clientCount",
  "count": 5,
  "timestamp": "2024-01-01T12:00:00.000Z"
}
```

### HTTP Endpoints

**Health Check:**
```
GET /health
```

Response:
```javascript
{
  "status": "ok",
  "connectedClients": 3,
  "uptime": 123.456
}
```

## Usage Example

### Using JavaScript:

```javascript
const ws = new WebSocket('ws://localhost:3000');

ws.onopen = () => {
  console.log('Connected!');

  // Send a message
  ws.send(JSON.stringify({ text: 'Hello World!' }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Received:', data);
};
```

## Configuration

The server port can be configured using the `PORT` environment variable:

```bash
PORT=8080 npm start
```

Default port is `3000`.

## Testing

### Web Browser (Easiest)

1. Open multiple browser tabs to `http://localhost:3000`
2. Send a message from one tab
3. See the message appear in all tabs in real-time

### Command Line Testing

#### Using wscat (Recommended)

Install wscat:
```bash
npm install -g wscat
```

Connect to the server:
```bash
wscat -c ws://localhost:3000
```

Send messages:
```json
{"text": "Hello from wscat!"}
```

**Test broadcast:** Open multiple terminals with wscat connections and send messages - they'll appear in all terminals!

#### Using websocat

Install websocat:
```bash
brew install websocat
```

Connect:
```bash
websocat ws://localhost:3000
```

#### Using Node.js Test Client

Create `test-client.js`:
```javascript
const WebSocket = require('ws');

const ws = new WebSocket('ws://localhost:3000');

ws.on('open', () => {
  console.log('Connected to server');

  // Send a message
  ws.send(JSON.stringify({ text: 'Hello from Node.js!' }));
});

ws.on('message', (data) => {
  const message = JSON.parse(data);
  console.log('Received:', message);
});

ws.on('close', () => {
  console.log('Disconnected');
});
```

Run it:
```bash
node test-client.js
```

#### Test Health Endpoint

```bash
curl http://localhost:3000/health
```

Expected response:
```json
{
  "status": "ok",
  "connectedClients": 2,
  "uptime": 123.456
}
```

## Project Structure

```
websocket/
├── server.js           # Main server file
├── package.json        # Dependencies and scripts
├── public/
│   └── index.html     # Web client for testing
└── README.md          # This file
```
