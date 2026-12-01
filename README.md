# FreshTrack

FreshTrack tracks product expiry dates and can suggest food ideas in a text chat. Products stay in browser storage on the device where they were entered.
## Uruchomiona aplikacja
https://freshtrack-recipes.okupacja-okupacja.workers.dev/

## Culinary assistant and privacy

The assistant sends up to 40 unused products whose expiry date is today or later (name, quantity and date) and up to 8 recent chat messages to `/api/chat`. Product notes and the complete product list are not sent. The chat is held in memory in the current browser tab and is cleared on reload. The Worker forwards the request to OpenRouter using the `openrouter/free` router; FreshTrack does not make claims about OpenRouter's data retention or use. The assistant does not search the internet.

The chat request is bounded and validated by the Worker. Cloudflare rate limits are 5 requests per client per 15 minutes, 25 per client per rolling 24 hours, and 300 requests globally per rolling 24 hours. A Durable Object with SQLite enforces these limits. For details about storage, data flow, limitations and a conditional future plan, see [the architecture document](docs/architecture.md).

## Run locally

Requires Node.js 20 or newer. Set an OpenRouter API key in the server environment; never put it in frontend code.

```powershell
npm install
$env:AI_API_KEY = "your-openrouter-api-key"
npm start
```

Open `http://127.0.0.1:3000`. If `AI_API_KEY` is not set, the expiry tracker still works but chat requests return a configuration error.

## Publish on Cloudflare

1. Install dependencies with `npm install`.
2. Log in with `npx wrangler login`.
3. Store the API key as a Worker secret with `npm run secret:cloudflare`.
4. Preview with `npm run dev:cloudflare`.
5. Publish with `npm run deploy:cloudflare`.

The existing Durable Object binding enforces rate limits. The Worker serves the static frontend and forwards chat requests to OpenRouter from the server, keeping the key out of the browser.

## Roll back

Changes are kept in a GitHub pull request until merged; close it to discard the proposed source changes. After merging, use GitHub's **Revert** action to restore the previous source version.

To restore the previous live Cloudflare Worker version, open **Workers & Pages → freshtrack-recipes → Deployments**, select the earlier deployment, and choose **Rollback**. This changes the live deployment without deleting the deployment history.

## Checks

Run the built-in tests with `npm test`.
