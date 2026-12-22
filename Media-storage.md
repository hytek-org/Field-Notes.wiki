# Media storage

## Current behavior

Cover images are saved as article fields (`coverImage`, alt text, source, width, and height). Tiptap image nodes store an image URL and alt text inside the article document. The starter does not upload, transform, or delete media files.

Use absolute `https://` URLs or same-origin root-relative paths such as `/images/example.jpg`. Editor validation rejects unsafe URL schemes. Add remote image hosts to `images.remotePatterns` in `next.config.ts` when using `next/image`; the current configuration includes the sample Unsplash host.

## Replace the demo URL workflow

Add an authenticated upload endpoint or server action for your chosen storage provider. Validate file type and size, use generated object names rather than user-supplied paths, and return the stored URL to the editor. Keep provider credentials server-only. Decide whether articles need public URLs or signed URLs and ensure published articles can load their images for the expected lifetime.

For a provider with remote hosts, configure Next Image's `remotePatterns` to the exact protocol, hostname, and path needed. Avoid a wildcard that permits arbitrary remote images.

## Supabase Storage example

Supabase is optional and is not configured here. A typical server-side integration would upload a validated `File` to a bucket with a generated path, then save the resulting public URL or a durable object key in the article. If using public URLs, make the bucket's access policy intentional; if using signed URLs, ensure the URL lifetime fits public article rendering and cache behavior.

Example shape only:

```ts
const objectPath = `${articleId}/${crypto.randomUUID()}-${safeFileName}`;
const { data, error } = await supabase.storage
  .from("article-media")
  .upload(objectPath, file, { contentType: file.type, upsert: false });

if (error) throw new Error("Media upload failed.");
// Store data.path or a provider-generated public URL in the post document.
```

This snippet assumes you already created and authorized a Supabase client, bucket, and upload policy. It is not an implemented route. Other compatible services include S3-compatible object storage, Cloudinary, and a custom media API.

Keep alt text editable for cover images and inline images. Do not treat an image URL as proof that an upload succeeded or that the object will remain available.
