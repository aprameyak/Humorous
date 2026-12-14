# Humorous Web

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=next.js&logoColor=white&style=for-the-badge)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB&style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge)

## About

**Humorous Web** is the companion web application for the Humorous iOS app — a TikTok-style AI-powered joke feed. Built with **Next.js** and **TypeScript**, it provides a public-facing landing page, support resources, and a privacy policy for App Store listing requirements. It also hosts LaughALot, an AI joke generator.

## Features

- Landing page for the Humorous iOS app
- Support page with contact information and help resources
- Privacy policy page for App Store compliance
- LaughALot page at `/laughalot` that generates a joke from a topic, or a random one, through `/api/chat`
- Fast, server-side rendered pages via Next.js App Router

## Technology Stack

- **Frontend**: Next.js, React, TypeScript
- **AI**: Google Gemini
- **Hosting**: Cloudflare Workers via OpenNext

## Deployment

Visit the live site at [https://humorousadmin.aprameyakannan.com](https://humorousadmin.aprameyakannan.com)

## Environment Variables

| Variable          | Required            | Purpose                                                                                          |
| ----------------- | ------------------- | ------------------------------------------------------------------------------------------------ |
| `GEMINI_API_KEY`  | Yes (for LaughALot) | Google Gemini API key used by `/api/chat` to generate jokes. Without it, the generator returns a 500 error. The landing, support, and privacy pages do not need this key. |

The webapp does not use Supabase keys. Those belong to the iOS app, not this site.

Create a `.env.local` file in `webapp/` (Next.js loads it automatically, and it is gitignored):

```
GEMINI_API_KEY=your-gemini-key
```

## Local Development

Requires Node.js 20 or newer and npm.

```bash
cd webapp
npm install
# create .env.local with GEMINI_API_KEY (see above)
npm run dev
```

Open <http://localhost:3000>. The landing, support, privacy, and `/laughalot` pages are served locally; the joke generator calls `/api/chat`, which reads `GEMINI_API_KEY` from `.env.local`.

## Production Deployment

`npm run deploy` builds the app with OpenNext and deploys it to Cloudflare Workers (see `open-next.config.ts` and `wrangler.jsonc`).
