# Branding

Publication branding is configured in `src/config/site.ts`.

```ts
export const siteConfig = {
  name: "Field Notes",
  description: "A Bilingual Editorial Starter for Next.js",
  url: process.env.NEXT_PUBLIC_SITE_URL || "http://localhost:3000",
  logo: "/images/logo.png",
  favicon: "/icon.png",
  author: "HYTEK",
  locales: ["en", "hi"] as const,
  defaultLocale: "en" as const,
  social: { github: "", twitter: "" },
};
```

- **Publication name and description:** update `name` and `description`. Navigation, footer, Studio header, page metadata, Open Graph metadata, and generated tag defaults use the configuration.
- **Site URL:** set `NEXT_PUBLIC_SITE_URL` to the public origin, without a route path. It is used to build canonical, Open Graph, robots, and sitemap URLs. The development default is localhost.
- **Logo:** put the image under `public/` and set a root-relative URL, for example `/images/logo.png`.
- **Favicon:** set a root-relative URL. Next.js also sees the file-based `src/app/icon.png` route; keep that file aligned with the configured icon when rebranding.
- **Author:** `siteConfig.author` is used for the footer attribution. Article authors remain stored on each post and are not overwritten by rebranding.
- **Social links:** set `social.github` and `social.twitter` to full URLs. Empty values hide those footer links.
- **Locales:** the shipped dictionaries, routes, and post shape support English and Hindi. Updating this tuple alone does not add a translation; see [internationalization.md](internationalization.md).

Do not put credentials or private tokens in `siteConfig`. Values read by client components are public.
