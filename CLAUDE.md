# CLAUDE.md — Delivery Tracker

## Project Overview

Delivery Tracker is a **monorepo** (Yarn workspaces) containing two packages:

- `packages/apiserver` — Node.js/Express REST API that scrapes carrier websites and normalizes tracking data
- `packages/client` — Nuxt.js (Vue 2) frontend hosted on GitHub Pages

**Live API**: `https://apis.tracker.delivery`
**Live Site**: `https://tracker.delivery`

---

## Repository Structure

```
delivery-tracker/
├── packages/
│   ├── apiserver/
│   │   ├── carriers/           # One directory per carrier (plugin system)
│   │   │   ├── kr.cjlogistics/
│   │   │   ├── us.ups/
│   │   │   └── ...             # 27 carriers total
│   │   ├── locales/            # i18n JSON files (en, ko, ja)
│   │   ├── test/
│   │   │   └── getTrack.js     # Mocha tests
│   │   ├── app.js              # Express app factory (routes + carrier loading)
│   │   ├── server.js           # Entry point — listens on $PORT (default 8080)
│   │   ├── Dockerfile
│   │   └── app.yaml            # Google App Engine config
│   └── client/
│       ├── assets/             # SCSS and images
│       ├── pages/
│       │   ├── index.vue       # Main tracking page
│       │   └── guide.vue       # API documentation page
│       ├── plugins/            # vue-highlightjs, i18n
│       ├── locales/            # i18n JSON files (en, ko, ja)
│       └── nuxt.config.js
├── .eslintrc.js                # Root ESLint config (Airbnb + Prettier + Vue)
├── .travis.yml                 # CI/CD: Travis builds + deploys
└── package.json                # Workspace root
```

---

## Development Setup

### Prerequisites
- Node.js 10 LTS
- Yarn (for workspace support)

### Install all dependencies
```bash
yarn install
```

### Run API server (dev mode with nodemon)
```bash
cd packages/apiserver
npm run dev
# Server starts on http://localhost:8080
```

### Run client (Nuxt dev server)
```bash
cd packages/client
npm run dev
# In dev mode, client points to http://localhost:8080 for API calls
```

### Build client for production
```bash
cd packages/client
npm run build
# Static output goes to dist/
```

### Run tests
```bash
cd packages/apiserver
npm test
# Uses Mocha — each test has a 5-second timeout
# NOTE: NODE_TLS_REJECT_UNAUTHORIZED=0 is set in CI (some carriers have cert issues)
```

### Lint
```bash
# From any package or root:
npm run lint
npm run lintfix   # auto-fix
```

---

## API Reference

Base URL: `https://apis.tracker.delivery` (prod) or `http://localhost:8080` (dev)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/carriers` | List all supported carriers |
| GET | `/carriers/:carrierId` | Get carrier metadata |
| GET | `/carriers/:carrierId/tracks/:trackId` | Fetch tracking info |

### Tracking Response Schema
```json
{
  "from": { "name": "S*", "time": "2024-01-01T09:00:00+09:00" },
  "to":   { "name": "R*", "time": "2024-01-03T14:30:00+09:00" },
  "state": { "id": "delivered", "text": "배달완료" },
  "item": "상품명",
  "progresses": [
    {
      "time": "2024-01-01T09:00:00+09:00",
      "location": { "name": "서울 HUB" },
      "status": { "id": "in_transit", "text": "상품이동중" },
      "description": "상품이동중"
    }
  ],
  "carrier": { "id": "kr.cjlogistics", "name": "CJ대한통운", "tel": "+8215881255" }
}
```

### Delivery State IDs (enum)
- `information_received` — Shipment registered
- `at_pickup` — Picked up by carrier
- `in_transit` — In transit
- `out_for_delivery` — Out for delivery
- `delivered` — Delivered

### Error Response Schema
```json
{ "code": 404, "message": "not supported carrier" }
```

---

## Carrier Plugin System

Carriers are auto-loaded by `app.js` at startup — every subdirectory under `packages/apiserver/carriers/` becomes a carrier.

### Carrier ID Convention
`<country_code>.<carrier_name>` — e.g., `kr.cjlogistics`, `us.ups`, `de.dhl`

### Carrier Module Interface

Every carrier directory must export an `index.js` with this shape:

```js
module.exports = {
  info: {
    name: 'Carrier Display Name',  // String, shown in UI
    tel: '+821012345678',           // String, E.164 format
  },
  getTrack,   // Function: (trackId: string) => Promise<TrackingInfo>
};
```

### getTrack Contract
- Input: `trackId` (string)
- Returns: `Promise` that resolves with tracking info object (matching the schema above, **without** the `carrier` field — app.js appends it)
- Rejects with `{ code: <HTTP status number>, message: <string> }` on error
- Must validate the `trackId` format and reject with `code: 400` for invalid formats
- HTTP scraping is the typical implementation pattern (axios + cheerio)

### Adding a New Carrier
1. Create `packages/apiserver/carriers/<id>/index.js`
2. Implement `info` and `getTrack` per the interface above
3. Map carrier-specific status codes to the standard 5-state enum
4. Add test cases in `packages/apiserver/test/getTrack.js`
5. Add carrier name translations to `packages/apiserver/locales/*.json` if needed

---

## Supported Carriers (27)

| Region | Carrier IDs |
|--------|-------------|
| South Korea | `kr.cjlogistics`, `kr.epost`, `kr.hanjin`, `kr.lotte`, `kr.cvsnet`, `kr.kdexp`, `kr.hdexp`, `kr.daesin`, `kr.cway`, `kr.chunilps`, `kr.cupost`, `kr.homepick`, `kr.honamlogis`, `kr.ilyanglogis`, `kr.kunyoung`, `kr.hanips`, `kr.logen`, `kr.slx` |
| Japan | `jp.yamato`, `jp.sagawa`, `jp.yuubin` |
| United States | `us.fedex`, `us.ups`, `us.usps` |
| International | `de.dhl`, `nl.tnt`, `un.upu.ems` |

---

## Frontend (Client)

### Tech Stack
- **Nuxt.js 2** (Vue 2, SSG mode with `generate.fallback: true`)
- **Buefy** (Bulma-based UI components)
- **vue-i18n** for localization (ko/en/ja)
- **vue-highlightjs** for code syntax highlighting in guide page

### API Base URL Configuration
Set via `nuxt.config.js`:
- Production: `https://apis.tracker.delivery` (or `$API_ENDPOINT` env var)
- Development: `http://localhost:8080`

### Pages
- `pages/index.vue` — Tracking page; reads carrier/track from URL hash (`#/:carrier_id/:track_id`)
- `pages/guide.vue` — API documentation, interactive test form, carrier list table

### Localization
Client locale files are in `packages/client/locales/`. UI strings, guide content, and error messages are all translated. Supported locales: `ko`, `en`, `ja`.

---

## Code Style

### ESLint Configuration
- Base: `eslint:recommended` + `airbnb-base`
- Vue: `plugin:vue/essential`
- Formatting: `plugin:prettier/recommended` (Prettier is the source of truth for formatting)
- ECMAScript 2018 (`ecmaVersion: 2018`)

### Key Conventions
- CommonJS modules (`require`/`module.exports`) throughout apiserver
- Promises (`.then`/`.catch`) used in carrier implementations — not async/await
- Error objects rejected as plain objects `{ code, message }`, not `Error` instances
- Carrier-specific text (e.g. status text) may remain in Korean; status `id` fields must be the standard English enum values
- Sender/recipient names are privacy-masked: only first character + `*` (e.g., `"홍*"`)
- Times are ISO 8601 strings with timezone offset (e.g., `+09:00` for KST)

---

## Deployment

### API Server → Google App Engine
- Config: `packages/apiserver/app.yaml`
- Runtime: `nodejs10`
- Key env vars set in `app.yaml`:
  - `NODE_TLS_REJECT_UNAUTHORIZED=0` (some carrier sites have cert issues)
  - `NODE_ENV=production`
- Deployed via Travis CI on push to `master`

### Client → GitHub Pages
- Built with `npm run build` (outputs to `dist/`)
- Deployed to `gh-pages` branch via Travis CI on push to `master`
- Custom domain: `tracker.delivery` (CNAME created during deploy)

### CI/CD (Travis CI)
`.travis.yml` runs 4 jobs:
1. **API test**: `npm test` in apiserver
2. **Client build**: `npm run build` in client
3. **API deploy**: GAE deploy (master only)
4. **Client deploy**: GitHub Pages deploy (master only)

---

## Environment Variables

| Variable | Package | Description |
|----------|---------|-------------|
| `PORT` | apiserver | Server listen port (default: `8080`) |
| `NODE_ENV` | both | `production` enables CSS extraction and prod API URL |
| `NODE_TLS_REJECT_UNAUTHORIZED` | apiserver | Set to `0` in CI and prod to bypass cert errors |
| `API_ENDPOINT` | client | Override API base URL at build time |

---

## Testing Guidelines

- Tests live in `packages/apiserver/test/getTrack.js`
- Framework: **Mocha** (no assertion library beyond Node's built-in `assert`)
- Each test case specifies `carrier`, `trackId`, and optionally `errorCode`
- If `errorCode` is set, the test expects the promise to reject with that HTTP code
- Timeout per test: **5000ms** (network calls to real carrier sites)
- Some carriers are commented out with `// TODO: need an available trackId` — leave those commented until valid IDs are available
- Do **not** add tests that require credentials or paid accounts
