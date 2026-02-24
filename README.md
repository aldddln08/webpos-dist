# WebPOS — Distribution Build

This repository contains the **compiled and obfuscated** production build.
Source code is not included.

## Deploy

### Railway
Push this repo to Railway. Set environment variables from `server/.env.example`.

### Manual
```bash
cd server
npm install --omit=dev
node server.js
```

## Environment Variables
See `server/.env.example` for required configuration.
