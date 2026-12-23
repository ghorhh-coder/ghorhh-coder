### Hi, I'm Ghor (`ghorhh-coder`)

Full-Stack & AI Product Engineer building TypeScript, Next.js, WebRTC, and MCP/agent tooling.

#### Open-Source Contributions
[![Effect-TS](https://img.shields.io/badge/Effect--TS-Merged_%2311696-111111?style=for-the-badge&logo=effect&logoColor=white)](https://github.com/Effect-TS/effect/pull/11696)
[![Taskade](https://img.shields.io/badge/Taskade-Merged_%23172-7C3AED?style=for-the-badge)](https://github.com/taskade/mcp/pull/172)
[![Taskade CLI](https://img.shields.io/badge/Taskade_CLI-Merged_%2311-7C3AED?style=for-the-badge)](https://github.com/taskade/cli/pull/11)

- **[Effect-TS/effect#11696](https://github.com/Effect-TS/effect/pull/11696)** — Fixed a `Router.blocked` resource leak in Effect's UI runtime by releasing the registration when its `Subscription` stops. *(Merged by Tim Smart, Founding Engineer at Effectful Technologies)*
- **[taskade/mcp#172](https://github.com/taskade/mcp/pull/172)** — Fixed OpenAPI-to-MCP codegen runtime to omit `undefined` keys and skip request bodies on `GET`/`HEAD`, preventing `fetch` failures on optional parameters. *(Merged by John Xie, Co-Founder & CEO at Taskade — YC S19)*
- **[taskade/cli#11](https://github.com/taskade/cli/pull/11)** — Added a path-appended OIDC Discovery 1.0 fallback with trailing-slash normalization and invalid-issuer handling in `taskade doctor`. *(Merged by John Xie, Co-Founder & CEO at Taskade — YC S19)*

#### Selected Projects
- **[Q-Link v3.0](https://q-link-v3-0.vercel.app/)** ([live](https://q-link-v3-0.vercel.app/) · [architecture](https://github.com/Q-Link-Platform/qlink-app.github.io)) — Full-stack real-time E2EE messaging, social, and WebRTC calling platform across Web, PWA, and Electron Desktop.
  - **Backend & Data:** Built with Next.js 16 (App Router), PostgreSQL (Supabase), multi-schema Prisma ORM, Upstash Redis (rate limiting & caching), NextAuth v4, and Zod v4 validation.
  - **Real-Time & Media:** Engineered P2P DTLS-SRTP WebRTC audio/video calling (`$0` origin media bandwidth) with polite-peer glare resolution, sub-25ms WSS MQTT signaling with dead-peer lease eviction (`TTL < 5s`), and HTTPS relay fallbacks.
  - **Edge & Security:** Zero-knowledge client-side E2EE controls, RFC 9110 ETag caching (`304 Not Modified`), and standalone Electron Windows builds with native tray alerts.
- **[@realsafe/sdk](https://github.com/ghorhh-coder/realsafe-sdk)** ([npm](https://www.npmjs.com/package/@realsafe/sdk) · [live lab](https://realsafe-web.vercel.app/lab)) — Zero-dependency TypeScript WebRTC mesh & client-side WebCrypto (`ECDH P-256` + `AES-256-GCM`) E2EE SDK for P2P chat, chunked file transfer, and media (39/39 automated crypto & protocol checks in CI).
- **[Developer Portfolio](https://portfolio-amber-iota-78.vercel.app/)** ([repo](https://github.com/ghorhh-coder/portfolio)) — Built with Next.js 16, React 19, TypeScript, Tailwind CSS v4, GSAP, and Lenis.

#### Stack & Contact
- **Core:** TypeScript, React, Next.js, Node.js, Tailwind CSS
- **Backend & Data:** Python, FastAPI, PostgreSQL, Prisma, Redis, Supabase, REST APIs, Vercel
- **Real-Time & AI:** WebRTC, WebCrypto, WebAssembly, Electron, MCP (Model Context Protocol), LangGraph, Vector DBs (pgvector / Pinecone), LLM Agents
- **Availability:** Open to global remote roles (UTC+5:30, with overlap for EU & US)
- **Contact:** [ghorhh473@gmail.com](mailto:ghorhh473@gmail.com) · [X (@GhorKamanSaaS)](https://x.com/GhorKamanSaaS)
