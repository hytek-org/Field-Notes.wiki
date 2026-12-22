# Internationalization

## Locale routing

The supported locales are configured in `src/config/site.ts` and shared by `src/lib/i18n.ts`. `src/proxy.ts` preserves explicit `/en` and `/hi` prefixes. A request without a supported prefix is redirected using the highest-priority supported language from `Accept-Language`, with English as the default.

The dictionary in `src/lib/i18n.ts` contains the UI strings for both locales. `getLocale()` falls back to the configured default locale for an invalid value.

## English and Hindi article authoring

The current compatible post model is in `src/types/post.ts`. English title, subtitle, excerpt, legacy content blocks, and optional Tiptap document live on the root `BlogPost`. Hindi fields live under optional `post.hi`, with independent title, subtitle, excerpt, content blocks, and optional Tiptap document.

The Studio has separate English and Hindi tabs. Autosave sends the documents separately, and the current JSON repository keeps both documents. This is the shipped format; no data migration to a locale-keyed model has been performed.

`localizePost()` preserves the existing English fallback for an incomplete Hindi record. `hasTranslation()` is stricter for SEO and requires a Hindi title, excerpt, and content. A Hindi article page without those fields is canonicalized to its English URL and marked `noindex`; it is not advertised as a Hindi alternate in article metadata or the sitemap.

## Metadata

Public page metadata uses locale-specific titles and descriptions, absolute canonical URLs, and `en`/`hi` alternate URLs. Translated article routes receive both alternates. For a post without a complete Hindi translation, the Hindi fallback route is noindexed and uses the English canonical URL. Keep this behavior if the content model changes.

## Adding another language

Adding a locale requires more than appending to the locale tuple:

1. Add the locale code and choose a default in `src/config/site.ts`.
2. Add a matching dictionary and ensure `isLocale()` recognizes it.
3. Update `src/proxy.ts` behavior through the shared locale helper and add language-specific document metadata where needed.
4. Decide how article translations are represented and validated.
5. Update the Studio tabs and save/autosave payloads to author independent content for that language.
6. Update metadata and sitemap alternate handling so untranslated content is not indexed as a translation.
7. Add tests for locale negotiation, translation availability, fallback, and SEO routes.

## Future translation shape

A locale-keyed `translations` object can be a useful future database shape, but it is not the current model. If migrating, keep a compatibility reader for existing JSON rows, migrate each `hi` document and field without falling back to English content, and verify all existing articles before removing the old fields.
