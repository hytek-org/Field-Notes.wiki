# Authentication integration

## Current adapter

`getCurrentUser()` in `src/lib/session.ts` is the single identity integration point. It returns `null` by default. The bundled demo adapter returns a fixed editor identity only when `DEMO_EDITOR=true` and `NODE_ENV` is not `production`. It is for local exploration only and has no login, cookie, or session verification flow.

`CurrentUser` currently carries an `id`, `name`, and `role` (`reader` or `editor`). Map trusted provider data to this small type. Never accept a user ID, role, or permission from a form field or client request body.

`requireEditor(lang)` in `src/lib/dal.ts` resolves the user and redirects users without the editor role to the locale homepage. The Studio layout and its data pages call it. Every Studio Server Action checks it again because Server Actions can be called directly. The autosave Route Handler checks the editor role and returns `401` when access is missing. Keep authorization close to every read or mutation if you add new routes.

There is no built-in production sign-in page. Configure a real provider and decide how your application assigns the `editor` role before opening Studio access.

## Provider integration outline

These are integration directions, not installed or working adapters. Follow the provider's current App Router instructions, then replace the body of `getCurrentUser()` with a server-side identity lookup and trusted role mapping.

### Supabase Auth

Use the current Supabase server-side Next.js guide and its cookie-aware server client. Verify the user on the server, map the provider user ID to `CurrentUser.id`, and load editor access from trusted application data or a protected claim. Do not use a service-role client to decide who the current visitor is. Supabase's SSR package and APIs can change, so follow the live guide: [Supabase Auth for Next.js](https://supabase.com/docs/guides/auth/server-side/nextjs).

Example adapter shape only, assuming you already configured a server client and a trusted role lookup:

```ts
const { data: { user }, error } = await supabase.auth.getUser();
if (error || !user) return null;

const isEditor = await hasEditorialRole(user.id);
return {
  id: user.id,
  name: user.user_metadata.full_name ?? user.email ?? "Reader",
  role: isEditor ? "editor" : "reader",
};
```

### Auth.js

Configure Auth.js for this App Router project and use its server-side `auth()` result in `getCurrentUser()`. Map the verified session subject to the app user ID and resolve the editorial role from a trusted database or authorization callback. Check the current version-specific setup at [Auth.js Getting Started](https://authjs.dev/getting-started).

Example adapter shape only, assuming `auth()` and `hasEditorialRole()` are configured by your app:

```ts
const session = await auth();
const id = session?.user?.id;
if (!id) return null;

const isEditor = await hasEditorialRole(id);
return {
  id,
  name: session.user.name ?? "Reader",
  role: isEditor ? "editor" : "reader",
};
```

### Clerk

Use Clerk's Next.js SDK and current `proxy.ts` guidance for session setup. In `getCurrentUser()`, call the server API and map the verified user and role. Keep the existing DAL and Server Action checks even if proxy-level route protection is added; a proxy matcher is not a substitute for resource-level authorization. See [Clerk's Next.js quickstart](https://clerk.com/docs/getting-started/quickstart).

Example adapter shape only, assuming `auth()` and `hasEditorialRole()` are configured by your app:

```ts
const { userId } = await auth();
if (!userId) return null;

const isEditor = await hasEditorialRole(userId);
return {
  id: userId,
  name: "Signed-in user",
  role: isEditor ? "editor" : "reader",
};
```

### Custom provider

Read and verify the provider's server session using its supported cookie or token API. Return `null` for missing or invalid sessions. Map only verified users and explicit roles to `CurrentUser`; use a reader role for signed-in users who should not edit. Keep secrets server-only.

## Production checklist

1. Replace the demo body of `getCurrentUser()` with a provider session lookup.
2. Define how editor roles are granted and revoked.
3. Keep `requireEditor()` on all Studio pages and Server Actions, and keep role checks on Route Handlers.
4. Add sign-in and sign-out flows for your chosen provider.
5. Configure secure production cookies, callback URLs, and trusted origins according to that provider.
6. Leave `DEMO_EDITOR` unset in production. The adapter ignores it there in any case.

Next.js treats Server Actions as public request entry points and recommends authorization checks inside each action. See the installed Next.js [Server Actions guide](https://nextjs.org/docs/app/guides/server-actions) for the framework's current security guidance.
