# KoalDav Frontend

KoalDav is a personal productivity and finance project for keeping goals, habits, and money in one place. This repository contains the React interface. The companion [KoalDav backend](https://github.com/KoalDav-Sokleng/Backend-koaldav) provides the Spring Boot REST API and stores data in PostgreSQL.

## Preview

![KoalDav sign-in screen with email and password fields](docs/images/sign-in.png)

*The sign-in screen running locally in Chromium, captured with Playwright MCP.*

## What’s available

- Sign-in and account registration screens at `/login` and `/register`.
- A responsive app layout at `/` with a desktop sidebar and a mobile menu.
- Habit and finance components and API modules are in the codebase. Their pages and the goal navigation are still awaiting route integration.

The frontend uses React, Vite, React Router, Tailwind CSS, and Axios.

## Run locally

Use Node.js **20.19+ within the 20.x release line**, or **22.12+**, with npm.

```bash
git clone https://github.com/KoalDav-Sokleng/frontend-koaldav.git
cd frontend-koaldav
npm ci
npm install --no-save --package-lock=false axios
```

The API client imports Axios, which is currently missing from `package.json`. The last command installs it locally for development.

For a frontend-only preview, copy [`.env.example`](.env.example) to `.env.local` and keep `VITE_MOCK_AUTH=true`. Then start Vite and open the sign-in screen at <http://localhost:5173/login>.

```bash
npm run dev
```

Enter a valid-looking email address and a nonempty password to try mock sign-in. Mock authentication uses local demo data.

### Connect the backend API

Clone the [backend repository](https://github.com/KoalDav-Sokleng/Backend-koaldav), set up its PostgreSQL database and server configuration, and run it with Java 21 and the Gradle wrapper (`./gradlew bootRun` or `gradlew.bat bootRun` on Windows). The API runs on port `8081` by default.

Set these values in the frontend’s `.env.local` and restart Vite.

```dotenv
VITE_API_URL=http://localhost:8081/api
VITE_MOCK_AUTH=false
```

The backend uses email verification codes for sign-in. The frontend still needs a code-entry step to complete the live sign-in flow. Use mock mode to explore the current sign-in UI, or use the backend’s [local Swagger UI](http://localhost:8081/swagger-ui.html) to inspect its endpoints.

## Development commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run lint` | Run Oxlint |
| `npm run build` | Build the frontend into `dist/` |
| `npm run preview` | Serve the production build locally |

## Browser preview with Playwright MCP

Register [Playwright MCP](https://github.com/microsoft/playwright-mcp) in Codex and start a new session to load it. Use `npx.cmd` in place of `npx` on Windows if needed.

```bash
codex mcp add playwright -- npx -y @playwright/mcp@latest
```

With Vite running, open `http://localhost:5173/login` through the Playwright MCP browser and capture the rendered page. The README image is stored at [`docs/images/sign-in.png`](docs/images/sign-in.png).
