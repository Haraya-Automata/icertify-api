# iCertify API

Backend REST API for **iCertify**, a bulk e-certificate generator and verification platform built with Node.js and Express.js.

**Role:** Lead Full-Stack Developer (`Haraya Automata`) | **Live Site:** [icertify.vercel.app](https://icertify.vercel.app)  
**Related Repos:** [icertify-site](https://github.com/Haraya-Automata/icertify-site) (Web Client) | [icertify-apps-script](https://github.com/Haraya-Automata/icertify-apps-script) (Drive & Sheets Scripts)

## How It Works

```mermaid
sequenceDiagram
    participant Client as icertify-site
    participant API as icertify-api (Express)
    participant GAS as icertify-apps-script
    Client->>API: POST /generate (PDF template + names + layout)
    API-->>Client: Returns /logging/:id (SSE log stream URL)
    Client->>API: GET /logging/:id (EventSource)
    API->>GAS: Request new shared Google Drive folder
    loop Each Recipient
        API->>API: Auto-scale name + embed QR via pdf-lib & qrcode
        API->>GAS: Upload PDF blob & append Google Sheets audit row
        API-->>Client: Stream live progress message via SSE
    end
```

1. **Template Upload & Validation:** `POST /generate` receives the uploaded PDF template in memory (`multer`), validates CORS origin, rate limits, and form fields, and immediately returns a unique `/logging/:id` stream URL.
2. **Dynamic PDF & QR Generation:** Uses `pdf-lib` to auto-scale font sizes for long recipient names and `qrcode` to embed a unique Base64 verification QR code pointing to `icertify.vercel.app/verify.html`.
3. **Real-Time Progress Streaming:** Streams live step-by-step generation and upload status back to the browser over Server-Sent Events (`text/event-stream`).
4. **Automated Cloud Storage & Audit Logs:** Invokes the companion Google Apps Script endpoints to create a shared Drive folder, upload each PDF, and log issuance metadata to Google Sheets.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/start` | Health check and cold-start wake-up endpoint |
| `POST` | `/generate` | Accepts multipart PDF template and customization fields; returns SSE stream path |
| `GET` | `/logging/:id` | Server-Sent Events stream delivering live per-certificate generation and upload logs |

## Tech Stack

- **Runtime & Framework:** Node.js, Express.js
- **PDF & QR Generation:** `pdf-lib`, `qrcode`, `multer`
- **Security & Streaming:** `cors`, `express-rate-limit`, Server-Sent Events (SSE)
- **Cloud Integration:** Google Apps Script (Google Drive & Google Sheets)

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the server (defaults to `PORT=3001`):
   ```bash
   npm start
   ```
   Or run with auto-reload during development:
   ```bash
   npm run dev
   ```
