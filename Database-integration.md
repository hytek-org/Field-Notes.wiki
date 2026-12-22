# Database integration

## Repository boundary

The app uses a server-only repository facade at `src/lib/posts-repository.ts`. Its expected contract is `PostsRepository` in `src/lib/posts-repository-contract.ts`:

- `listAllPosts()`
- `findPostById(id)`
- `listPublishedPosts()`
- `findPublishedPost(slug)`
- `findPostBySlug(slug)`
- `createPost(input)`
- `updatePost(id, input)`
- `togglePostStatus(id)`
- `deletePost(id)`
- `autosavePost(id, patch)`

Keep these return types and semantics when replacing storage so pages, Server Actions, Route Handlers, autosave, and conflict behavior stay compatible. The `src/lib/posts.ts` functions add the Next.js cache tags used by the public pages.

## JSON demonstration adapter

`src/lib/posts-json-repository.ts` implements the contract using `src/data/posts.json`. It remains useful for local exploration and sample content. It serializes writes within one Node.js process and writes through a temporary file before rename, but it does not provide cross-process locks, database transactions, or durable persistence. It rejects writes when `NODE_ENV=production`.

On serverless platforms such as Vercel, local files may be read-only, ephemeral, or different between instances. Do not use this adapter for production editorial persistence.

## Add a persistent adapter

Implement `PostsRepository` in a new server-only adapter module. Then change the single `createJsonPostRepository()` selection in `src/lib/posts-repository.ts` to construct your adapter. Keep the existing function exports as the app-facing API.

A persistent adapter should provide:

- Durable storage and transactions for multi-field article updates.
- A unique slug constraint and indexes for status, slug, and publication date.
- Atomic handling of autosave conflicts. Compare the expected `updatedAt` in the database update itself so two concurrent writers cannot both pass an earlier read check.
- JSON/document validation at the repository boundary when data can be edited outside this app.
- Correct cache invalidation after successful writes.

## Optional Supabase example

Supabase is not installed or required. One possible design is a `posts` table with an ID, unique slug, status, updated timestamp, and a `jsonb` column that stores the existing `BlogPost` shape. The adapter can use the Supabase server client to implement `findPublishedPost` with both slug and `status = 'published'` filters, and `createPost`/`updatePost` with database writes. Map database errors to the repository's documented return or error behavior; do not return raw provider objects from the UI.

Example query shape only, assuming a configured server client and an `article` JSON column:

```ts
const { data, error } = await supabase
  .from("posts")
  .select("article")
  .eq("slug", slug)
  .eq("status", "published")
  .maybeSingle();

if (error) throw new Error("Could not read the published article.");
return data?.article ?? null;
```

Validate and map `data.article` to `BlogPost` in a real adapter instead of relying on an unchecked cast.

For autosave, use an update constrained by both `id` and the expected timestamp, then treat zero updated rows as a conflict. This is an example design only; there is no Supabase schema, client, credentials, or adapter in this repository. Follow the current [Supabase server-side Next.js guide](https://supabase.com/docs/guides/auth/server-side/nextjs) when configuring a client.

## Content compatibility

The current post model stores English fields at the root and Hindi fields under `hi`. Do not migrate it to a locale-keyed shape without a data migration and compatibility plan. Existing JSON content should remain readable while a new adapter is introduced.
