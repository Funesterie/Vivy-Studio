# Vivy Studio

An independent, self-hostable creative assistant template. The interface is in French and responsive. It starts with a blank memory, no personal accounts, no media, no existing credentials and no external calls in demo mode. This is a new clean implementation, not a byte-for-byte export of a production service.

## Start locally (free demo)

Requires Node.js 22.16 or later. Run:

```sh
npm ci
npm test
npm run build
npm start
```

Open `http://127.0.0.1:8076`. The demo verifies the UI and local storage. It is not a real LLM and produces no audio. `npm run dev` starts the Vite UI separately; keep the API running with `npm start`.

## Configure your own integrations

Copy `.env.example` to `.env` and set your own values. Do not commit `.env` or `studio-data/`. No provider is contacted until configured and requested from the interface.

- **Conversation:** set `VIVY_LLM_BASE_URL` to your own OpenAI-compatible API base ending in `/v1`, `VIVY_LLM_MODEL` and (if required) `VIVY_LLM_API_KEY`. A local compatible model can be used without API fees. Each browser session has an isolated history.
- **Memory:** by default notes/chat/job history are stored locally in `studio-data/`. To use Neo4j, create a NEW dedicated database and service account; set `VIVY_NEO4J_URI`, `VIVY_NEO4J_DATABASE`, `VIVY_NEO4J_USER`, `VIVY_NEO4J_PASSWORD`. The application creates its own `VivyStudioSession` constraint and never imports any previous graph. Do not point the app at an existing production graph.
- **Multimedia:** audio/video/image files are previewed locally in the browser. Image analysis requires a model supporting the OpenAI-compatible `image_url` input, configured as `VIVY_VISION_MODEL`; an image is sent to that provider only after the user presses Analyze. Audio/video content analysis is not implemented in this initial version.
- **Music:** creation of an original song plan is separate from conversation. The optional Suno-compatible integration uses the third-party SunoAPI service ([documentation](https://docs.sunoapi.org/suno-api/quickstart)). It is disabled by default. Supply your own key, model, and a valid callback URL you control, then explicitly enable `VIVY_SUNO_ENABLE_PAID=true`. The application polls only the task IDs belonging to the current session; configure a callback receiver on your own infrastructure if your provider requires one. There is no automatic paid retry, no voice ID or music bundled. Confirm credits each time before submitting. Use only material you are authorized to use. Actual provider calls, callback configuration and real Neo4j integration require credentials and were not exercised in the offline test suite.

## Self-hosting safely

Use a reverse proxy with HTTPS and a private access token of at least 32 characters (`VIVY_ACCESS_TOKEN`). Set `VIVY_PUBLIC_ORIGIN` to the exact HTTPS origin and keep the server bound to the loopback interface behind the proxy (recommended). The app has an HttpOnly same-site session, a private token login for a small shared installation, bounded inputs, same-origin API checks, and per-session storage. This is a starter for private or trusted-user deployments, not audited multi-tenant SaaS. Before opening it to untrusted public users, implement individual accounts, quotas, stronger rate limiting, database backup/retention, provider abuse controls and a security review. Keep the data and keys separate per instance. Do not reuse the original production service or any memory, voice, provider accounts, media or credentials.

## Scope and licenses

Original implementation; no production code, Git history, images, voices, audio, user identity or data were copied. Dependencies retain their own licenses. The distribution contains source and offline tests; no generated media. The API adapters follow the documented protocol and are opt-in. The app is designed to be rebranded and configured independently.
