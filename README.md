<div align="center">

<img src="public/logo.png" alt="NexTalk logo" width="96" height="96" />

# NexTalk

### Team chat that feels instant, stays private, and actually summarizes itself.

Real-time messaging, HD video calls, end-to-end encrypted DMs and community servers, with an AI co-pilot that catches you up on what you missed.

<br />

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white)

![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)
![Platforms](https://img.shields.io/badge/platforms-web%20%7C%20iOS%20%7C%20Android-blue?style=flat-square)

[**Live Demo**](https://nextalk-website.vercel.app/) · [**Features**](#-features) · [**Quick Start**](#-quick-start) · [**Architecture**](#-architecture) · [**Report a Bug**](../../issues)

<br />

<!-- Replace with a real screenshot or a short demo GIF -->
<img src="docs/screenshots/hero.png" alt="NexTalk app preview" width="90%" />

</div>

<br />

## 📖 Table of Contents

- [Why NexTalk](#-why-nextalk)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Quick Start](#-quick-start)
- [Environment Variables](#-environment-variables)
- [Mobile App](#-mobile-app)
- [Project Structure](#-project-structure)
- [Scripts](#-scripts)
- [Contributing](#-contributing)
- [License](#-license)

<br />

## 💡 Why NexTalk

Most team chat tools make you pick: fast, private, or smart. NexTalk tries to do all three.

- **Fast.** Messages travel over WebSockets, with a Redis adapter so the server can scale beyond one instance.
- **Private.** Direct messages are encrypted in your browser with AES-256-GCM before they ever leave it.
- **Smart.** Come back to 400 unread messages? One click gives you a summary and a list of action items.

<br />

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 💬 Instant Messaging
Real-time delivery over WebSockets with Redis adapter for horizontal scaling. Reactions, typing indicators, and presence built in.

</td>
<td width="50%" valign="top">

### 🤖 AI Co-Pilot
Smart chat summaries and action items, powered by Llama 3.1 through Groq.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📹 Voice & Video Calls (In Development)
Real-time voice and video calls with screen sharing and mute controls. Currently being migrated to LiveKit for production reliability. See [Roadmap](#-roadmap) for status.

</td>
<td width="50%" valign="top">

### 🔐 End-to-End Encryption
AES-256-GCM encryption for direct messages using X25519 key exchange. Server stores only ciphertext. See [docs/SECURITY.md](docs/SECURITY.md) for the honest threat model.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏠 Servers & Channels
Community servers with text and voice channels, roles, and shareable invite links.

</td>
<td width="50%" valign="top">

### 📁 File Sharing
Drag-and-drop uploads with inline previews, stored on Cloudinary.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎨 Dual Theme
**Taupe Black** (dark) and **Taupe White** (light), with smooth transitions between them.

</td>
<td width="50%" valign="top">

### 📱 Mobile App
React Native (Expo) companion app that shares the same backend as the web app.

</td>
</tr>
</table>

<br />

## 🧰 Tech Stack

| Layer | Technology |
|:------|:-----------|
| **Frontend** | Next.js 16 (App Router + Turbopack), React 19, TailwindCSS v4 |
| **Backend** | Next.js API Routes, Express + Socket.io (always-on server) |
| **Database** | PostgreSQL (Railway/Supabase) via Prisma ORM with connection pooling |
| **Auth** | Clerk (SSO, OAuth, session management) |
| **Real-time** | Socket.io with Redis adapter (Upstash) |
| **AI** | Groq SDK (Llama 3.1) for chat summarization |
| **Storage** | Cloudinary (images, files, documents) |
| **State** | Zustand + TanStack React Query |
| **Calling** | Live Kit (planned for V2) - migrating from mediasoup | Real-time voice/video | **Mobile** | Expo SDK 53 + React Native with Expo Router |

<br />

## 🏗️ Architecture

> **Important**: The web app is deployed on **Vercel** (serverless), but Socket.io and mediasoup **require an always-on server** (Railway/Fly.io/VPS) with UDP support. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the complete deployment topology.

```mermaid
flowchart TB
    subgraph Clients
        W[Web App<br/>Next.js]
        M[Mobile App<br/>Expo]
    end

    subgraph "Vercel (Serverless)"
        API[Next.js API Routes]
    end
    
    subgraph "Always-On Server"
        WS[Socket.io Server]
        SFU[mediasoup SFU<br/>UDP 10000-10100]
    end

    subgraph Services
        DB[(PostgreSQL<br/>Pooled)]
        R[(Redis<br/>Upstash)]
        C[Clerk Auth]
        G[Groq<br/>Llama 3.1]
        CL[Cloudinary]
    end

    W -->|HTTPS| API
    M -->|HTTPS| API
    W <-->|WSS| WS
    M <-->|WSS| WS
    W <-.WebRTC UDP.-> SFU
    M <-.WebRTC UDP.-> SFU

    API --> DB
    API --> G
    API --> CL
    API --> C
    WS --> R
    WS --> DB
    SFU -.part of.-> WS
```

**Key points:**
- **Vercel**: Hosts the Next.js web app (static + serverless functions)
- **Always-On Server**: Hosts Socket.io + mediasoup SFU (Railway/Fly.io/VPS with public IP)
- **Messages flow**: Client → Socket.io → DB → Redis pub/sub → All clients
- **DMs**: Encrypted client-side with AES-256-GCM; server stores ciphertext only
- **Voice/Video**: mediasoup SFU architecture (not peer-to-peer mesh) for scalability

For detailed architecture, data flows, security model, and deployment guide, see **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

<br />

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- A PostgreSQL database ([Railway](https://railway.app) or [Supabase](https://supabase.com))
- A [Clerk](https://clerk.com) account
- An [Upstash Redis](https://upstash.com) database
- A [Cloudinary](https://cloudinary.com) account
- A [Groq](https://console.groq.com) API key for AI summaries

### Setup

```bash
# 1. Clone and install
git clone https://github.com/your-username/nextalk.git
cd nextalk
npm install

# 2. Configure environment
cp .env.example .env.local
# open .env.local and fill in your keys

# 3. Set up the database
npx prisma db push

# 4. Run it
npm run dev
```

Then open **[http://localhost:3000](http://localhost:3000)** and you're in.

<br />

## 🔑 Environment Variables

Copy `.env.example` to `.env.local` and fill in each service. The exact variable names live in `.env.example`; the groups are:

| Service | What you need |
|:--------|:--------------|
| **Database** | PostgreSQL connection string from Railway or Supabase (use **pooled** connection for serverless) |
| **Clerk** | Publishable key and secret key |
| **Redis** | Upstash REST URL and token (use **TLS** endpoint: `rediss://`) |
| **Groq** | API key |
| **Cloudinary** | Cloud name, API key, API secret |
| **Socket Server** | URL of your always-on Socket.io server (e.g., `https://socket.example.com`) |
| **mediasoup** | Public IP address for `MEDIASOUP_ANNOUNCED_IP` (required for production voice/video) |
| **TURN Server** *(optional)* | TURN server credentials for restrictive NAT traversal (coturn, Twilio, or Cloudflare Calls) |

> **Never commit `.env.local`.** It's already in `.gitignore`.

<br />

## 📱 Mobile App

The mobile app lives in `/mobile` and talks to the same backend, so accounts, servers, and messages stay in sync across devices.

```bash
cd mobile
npm install
npx expo start
```

Scan the QR code with **Expo Go** on your phone, or press `i` / `a` to open an iOS or Android simulator.

<br />

## 📂 Project Structure

```
nextalk/
├── app/                    # Next.js App Router pages & API routes
│   ├── (auth)/             # Sign-in / sign-up
│   ├── (main)/             # Authenticated app
│   ├── api/                # REST API endpoints
│   └── page.tsx            # Landing page
├── components/             # React components
├── hooks/                  # Custom hooks (socket, presence, voice)
├── lib/                    # Utilities (Prisma, Redis, AI, crypto)
├── server/                 # Socket.io WebSocket server
├── prisma/                 # Database schema
├── mobile/                 # React Native (Expo) mobile app
└── public/                 # Static assets
```

<br />

## 🔧 Scripts

| Command | What it does |
|:--------|:-------------|
| `npm run dev` | Start Next.js + Socket.io |
| `npm run build` | Production build |
| `npm run db:push` | Push the Prisma schema to the database |
| `npm run db:studio` | Open Prisma Studio |

<br />

## 🗺️ Roadmap

### V2 Development (In Progress)

NexTalk V2 is focused on **production readiness** with measurable reliability, privacy, and team memory features.

**Phase 0: Audit & Baseline** ✅
- Establish ground truth about current state
- Create performance baselines
- Document security model
- Set up CI/CD pipeline

**Phase 1: Reliable Messaging** (Next)
- Event sourcing with sequence numbers
- Idempotent message sends
- Transactional outbox pattern
- Deterministic chaos testing (1,000 seeds)
- Target: Zero message loss, p95 latency <300ms

**Phase 2: UI/UX Overhaul**
- Keyboard-first navigation (Cmd+K palette)
- Virtualized message lists
- Optimistic UI with proper states
- Lighthouse CI integration
- Target: LCP <2.0s, bundle <180 KB

**Phase 3: LiveKit Integration**
- Replace mediasoup with LiveKit
- Production-ready voice/video calls
- Token-based call authentication
- Call state webhooks

**Phase 4: Decision Log (Team Memory)**
- AI extracts decisions from threads
- pgvector semantic search
- Conflict detection (supersedes/contradicts)
- Eval harness with precision/recall metrics

**Phase 5: Verifiable Privacy**
- Safety numbers for key verification
- Key-change detection
- Consent-gated AI for DMs
- Privacy receipts

**Phase 6: Production Deploy**
- Observability (pino, Prometheus, Sentry)
- Load testing at scale
- Grafana dashboards
- Resume-worthy metrics document

See [docs/AUDIT.md](docs/AUDIT.md) for detailed findings and [docs/BASELINE.md](docs/BASELINE.md) for performance baselines.

<br />

## 🤝 Contributing

Contributions are welcome. To get started:

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-idea`
3. Commit your changes: `git commit -m "Add your idea"`
4. Push the branch: `git push origin feature/your-idea`
5. Open a Pull Request

Found a bug or have a feature request? [Open an issue](../../issues).

<br />

## 📜 License

Released under the [MIT License](LICENSE).

<br />

<div align="center">

**If NexTalk helped you or you just like it, a ⭐ on the repo means a lot.**

</div>
