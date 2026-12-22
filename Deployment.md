# Deployment

## Local setup

Use Node.js 22.6 or newer, install with `npm install`, copy `.env.example` to `.env.local`, then run `npm run dev`. Set `DEMO_EDITOR=true` only in local development to enter the Studio with the demo identity. The public pages do not require it.

## Production environment

Set `NEXT_PUBLIC_SITE_URL` to the production origin. It is public and feeds canonical, Open Graph, robots, and sitemap URLs. Set `REVALIDATE_SECRET` only if an external service needs to call `POST /api/cache-webhook`; generate a private random value and send it as a Bearer token.

Do not configure `DEMO_EDITOR` as production authentication. The session adapter returns no demo user in production even if the variable is set. Connect a real authentication provider and map trusted editor roles in `getCurrentUser()` before allowing Studio access.

## Storage requirements

The JSON adapter reads the bundled `src/data/posts.json` sample content and rejects writes in production. Local filesystem persistence is not durable across serverless instances and must not be used for real editorial content. Configure a persistent database repository before enabling production writes. Configure a media provider separately if editors need uploads.

## Build and start

```bash
npm run lint
npm run typecheck
npm test
npm run build
npm run start
```

The build uses the installed Next.js 16 configuration, including Cache Components. The public sample content is available without production write access. If the deployment platform cannot fetch the Google font assets used by `next/font/google` during build, replace them with checked-in local fonts.

## Vercel

This app uses the Next.js framework and can be imported as a normal Vercel project. Set the site URL environment variable in the project settings. Vercel deployment does not make the JSON file a persistent database, and the default adapter blocks production writes. Before opening the Studio, implement and configure both a persistent repository and production authentication. No one-click deploy template is configured because those integration requirements are project-specific.

## Production security

- Use a trusted auth provider and verify roles on the server.
- Keep provider secrets and `REVALIDATE_SECRET` out of `NEXT_PUBLIC_*` variables.
- Keep all Studio page, Server Action, and Route Handler authorization checks.
- Use a persistent database and apply migrations before enabling editorial writes.
- Configure exact remote image hosts and a real media upload policy.
- Review cache invalidation behavior for your adapter and deployment topology.
- Test English/Hindi canonical and alternate URLs on the deployed host.
- Keep the Studio out of indexing; its layout emits `noindex` metadata and `robots.txt` disallows Studio paths.

See the provider's own current deployment documentation for authentication cookies, callback URLs, database connections, and media access policies.
