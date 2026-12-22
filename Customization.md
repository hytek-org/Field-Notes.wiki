# Customization

Field Notes keeps the current visual treatment in CSS and components. Start with the shared tokens before changing page markup.

## Colors and themes

Edit `src/app/globals.css`:

- `:root` contains light mode values and `.dark` contains the matching dark mode values.
- `--primary` and `--primary-foreground` control the main brand color and its readable foreground.
- `--accent` and `--accent-foreground` control accent states.
- `--secondary` and `--secondary-foreground` control secondary surfaces and actions.
- `--background`, `--card`, and `--popover` control page and surface colors.
- `--foreground`, `--muted-foreground`, and the corresponding `*-foreground` values control text.
- `--border`, `--input`, and `--ring` control outlines, form fields, and keyboard focus.
- `--destructive` controls destructive actions.
- `--radius` is the shared radius. The smaller and larger radius tokens derive from it in `@theme inline`.

Keep contrast in both themes when changing colors. The theme provider follows the system preference by default and stores a manual light or dark choice in local storage. The public navigation and Studio header have theme controls.

## Typography

The locale layout loads Inter, Plus Jakarta Sans, Playfair Display, Geist Mono, and Noto Sans Devanagari. Their CSS variables are `--font-sans`, `--font-display`, `--font-serif`, `--font-geist-mono`, and `--font-devanagari`. `@theme inline` maps the font roles used by Tailwind classes such as `font-display` and `font-serif`.

To replace a font, change its `next/font/google` declaration in `src/app/[lang]/layout.tsx` and keep its `variable` name in sync with the mapping in `globals.css`. The current font choices are not a required dependency contract; use a licensed local font if that better fits your publication.

Font sizes use Tailwind utilities such as `text-xs`, `text-sm`, `text-base`, and `text-4xl`. Find the utility in the component when tuning a specific area. The app uses Tailwind's default type scale, so a global scale change can be made in `@theme` by overriding the corresponding `--text-*` tokens.

## Spacing and layouts

The shared Tailwind spacing base is `--spacing: 0.25rem` in `@theme inline`. Utilities such as `p-4`, `gap-6`, and `mt-8` use that scale. The page width and responsive layout choices are component classes; adjust the relevant page or component when changing editorial measure, grid layout, or breakpoints.

Keep article text measure readable and check the public site and Studio at narrow viewport widths after layout changes.

## Components and interaction

The public shell is in `src/app/[lang]/(site)/layout.tsx`, with `Navbar` and `Footer` in `src/components`. Studio chrome is in `src/app/[lang]/(studio)/layout.tsx` and `src/components/studio-header.tsx`. Reuse the existing semantic tokens and focus styles when editing these components.

The Tiptap editor and preview are in `src/components/editor/` and `src/components/tiptap-preview.tsx`. Keep editor extensions, validation, serialization, and preview support aligned when changing document features.
