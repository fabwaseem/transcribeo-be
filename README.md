# Transcribeo API

REST API that returns YouTube transcripts for a video, a playlist or a channel. It powers the [Transcribeo](https://github.com/fabwaseem/transcribeo) web app.

## Features

- `POST /api/youtube/transcript` accepts a `videoId`, `playlistId` or `channelId` (ID or handle)
- Optional `custom` mode with `minLength` to merge short caption lines into longer, cleaner segments
- Batch processing of playlists and channels
- API-key authentication with allowed origins, burst rate limits, daily and monthly limits, total call cap and a per-call video limit, all stored per key
- Request usage logged to the database
- Videos and transcripts cached in PostgreSQL
- Swagger UI at `/api/docs`
- Helmet, compression, CORS and strict request validation enabled globally

## Tech stack

NestJS 11, TypeScript, Prisma (PostgreSQL), `youtubei.js`, `youtube-sr`, `youtube-transcript`, with a small Python helper (`py-get-transcript`, built on `youtube-transcript-api`).

## Quick start

```bash
git clone https://github.com/fabwaseem/transcribeo-be.git
cd transcribeo-be
npm install
cp .env.example .env            # set DATABASE_URL
pip install -r py-get-transcript/requirements.txt
npx prisma migrate deploy
npm run start:dev
```

The API listens on `PORT` (default 3000). Create a row in the `ApiKey` table and send its key in the `x-api-key` header.

```bash
curl -X POST http://localhost:3000/api/youtube/transcript \
  -H "Content-Type: application/json" \
  -H "x-api-key: <your key>" \
  -d '{"videoId": "dQw4w9WgXcQ", "custom": true, "minLength": 10}'
```

Production: `npm run build && npm run start:prod`. `nixpacks.toml` enables the Python and Node providers for Nixpacks-based hosts.

## Environment variables

| Name | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string used by Prisma |
| `PORT` | Port to listen on |

## License

[MIT](LICENSE)

Built by [Waseem Anjum](https://fabwaseem.com).
