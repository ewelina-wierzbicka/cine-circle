# MidnightFrame — Design System & Screen Specs

> **This document is a complete design reference** for implementing the MidnightFrame app UI in a React codebase.

---

## Fidelity

**High-fidelity.** All colors, typography, spacing, border radii, shadows, and interactions are specified precisely. Recreate pixel-accurately.

---

## Design Tokens

### Colors

```ts
// tokens/colors.ts
export const colors = {
  // Page backgrounds — layered dark surfaces
  bg: '#0d0d10', // maps to CSS var --color-dark
  bg2: '#18181f', // maps to CSS var --color-bg2
  bg3: '#21212a', // maps to CSS var --color-bg3

  // Text
  text: '#ece9e3', // maps to CSS var --color-primary
  muted: 'rgba(236,233,227,0.75)', // maps to CSS var --color-secondary

  // Accent — pastel accent
  accent: 'oklch(80% 0.25 285)', // maps to CSS var --color-accent
};
```

> **Token notes:**
>
> - Named CSS variables (`--color-*`) are defined in `src/globals.css` and generate Tailwind utilities directly (e.g. `text-primary`, `bg-accent`).
> - Currently defined CSS variables: `--color-primary`, `--color-secondary`, `--color-dark`, `--color-bg2`, `--color-bg3`, `--color-accent`, and font aliases `--font-sans`, `--font-serif`, `--font-mono`. The typography `@utility` rules live there too — see Typography below.
> - Gradient variable: `--gradient-blue: linear-gradient(160deg, #1A3A5CED 0%, #1a3a5c66 45%, #0d0d10 100%)`. Use via `@utility bg-gradient-blue { background-image: var(--gradient-blue); }` or the Tailwind class `bg-gradient-blue`.
> - Recommended token → CSS var mapping: `text` → `--color-primary`, `muted` → `--color-secondary`, `bg` → `--color-dark`, `bg2` → `--color-bg2`, `bg3` → `--color-bg3`, `accent` → `--color-accent`.
> - Animation utilities `.animate-fade-up` and `.animate-fade-in` are provided in `src/globals.css`.
> - Note: `src/globals.css` sets `body { overflow: hidden }` and `#root { position: fixed; inset: 0 }`.

### Typography

```ts
// Google Fonts:
// "DM Sans" (300/400/500/600 + italic 300/400)
// "DM Serif Display" (regular + italic)
// "DM Mono" (400/500)

export const fonts = {
  sans: "'DM Sans', sans-serif",
  serif: "'DM Serif Display', serif",
  mono: "'DM Mono', monospace",
};
```

#### Body copy line-height

`body` sets `line-height: 1.625`, and `@theme inline` pins `--text-sm--line-height` and `--text-base--line-height` to `1.625`. Both are needed: the `body` rule alone only reaches text with no `text-*` class.

So `text-sm` and `text-base` are 1.625 by default and **`leading-relaxed` is never written**. Sizes above `text-base` keep the Tailwind defaults, so a heading still needs its own `leading-*`.

#### Typography utilities

Four `@utility` rules in `src/globals.css`. Colour and margins always stay at the call site.

```css
@utility label-mono {
  /* eyebrows, field labels, back links, nav, section labels */
  font-family: var(--font-dm-mono);
  font-size: var(--text-sm);
  letter-spacing: 0.18em;
  text-transform: uppercase;
}

@utility ui-mono {
  /* meta rows, chips, counts, inline mono — mixed case reads normally */
  font-family: var(--font-dm-mono);
  font-size: var(--text-sm);
  letter-spacing: 0.05em;
}

@utility title-serif {
  /* the auth and form heading */
  font-family: var(--font-dm-serif-display);
  font-size: var(--text-6xl);
  font-weight: 400;
  letter-spacing: -0.02em;
  --tw-leading: 1.1;
  line-height: 1.1;
}

@utility display-serif {
  /* the page-level title, one step tighter on both axes */
  font-family: var(--font-dm-serif-display);
  font-size: clamp(32px, 5vw, 48px);
  font-weight: 400;
  letter-spacing: -0.03em;
  --tw-leading: 0.95;
  line-height: 0.95;
}
```

> **Pick a serif utility by role, not size.** `title-serif` is the auth and form heading, `display-serif` the page title. Both are size-overridable. A bare `font-serif` is for the rare non-heading glyph, where tracking would throw off centring.
>
> Add `uppercase` beside `ui-mono` for an all-caps chip. Never pair a utility with what it already sets (`font-mono`, `font-serif`, `text-sm`, `uppercase`, `tracking-*`); overrides still win, so `label-mono text-base` is a valid 16px label.
>
> **The serif rules set `--tw-leading` as well as `line-height`** — that is what keeps `title-serif text-4xl` at 1.1. `font-normal` is redundant beside them.
>
> **`font-family` comes from the `next/font` variable, never the `--font-serif` / `--font-mono` theme key.** The key resolves to nothing at `:root`, so the font falls back to DM Sans. Tailwind's own `.font-serif` escapes this only because `@theme inline` substitutes the value at build time.

#### Body copy needs no utility

The four above are the whole set. Everything else is a bare `text-sm` or `text-base`, already correct: 1.625 comes from the `@theme` pins, DM Sans is inherited, and a fifth utility would have to bake `text-secondary` in.

> Never write an arbitrary px font size for body copy; it skips the 1.625 pin. Display type is the exception, on top of a serif utility, for a size on no Tailwind step.

### Border Radius

```ts
export const radius = {
  sm: 6, // reference value; no 6px usage in code
  md: 10, // rounded-[10px] — MyMedia tabs
  lg: 12, // rounded-xl — primary card/input/poster radius (most common)
  xl: 16, // rounded-2xl — large posters, profile/auth cards
  pill: 999, // rounded-full — pills, avatars, genre badges
};
```

### Shadows

```ts
export const shadows = {
  poster: '0 40px 100px rgba(0,0,0,0.8), 0 0 0 1px rgba(255,255,255,0.07)',
};
```

> **Shadow notes:**
>
> - These are reference values, not Tailwind utilities. They are single-use and applied inline where needed.

### Animations

```ts
export const motion = {
  fadeUp: 'opacity 0→1 + translateY 18px→0, 500ms cubic-bezier(.22,.68,0,1.2)',
  fadeIn: 'opacity 0→1, 400ms ease',
  cardHover: 'translateY(-5px), 220ms cubic-bezier(.22,.68,0,1.2)',
};
```

---

## App Icons (PWA)

`public/icons/` holds the PWA icon set: `icon-192.png`, `icon-512.png` and `icon-maskable-512.png`. All three take their geometry from `src/app/favicon.svg`, the MidnightFrame mark, on an opaque `#0d0d10` background. Opacity matters — a transparent PWA icon renders as a black or white blob depending on the launcher.

- The mark is `#b39dff`, the accent token `oklch(80% 0.25 285)` in sRGB, the same purple as the mark in `public/logo.webp`.

- `icon-192.png` and `icon-512.png` are full bleed, same framing as the favicon.
- `icon-maskable-512.png` keeps the mark inside the 80% safe zone, 320px centred on a 512 canvas, because Android crops maskable icons to a circle or squircle.

---

## Shared Components

### Links

One component per repeated link style. Never retype the classes at a call site.

- `Link` (`src/components/Link.tsx`) — inline accent link, `text-accent hover:opacity-80 transition-opacity`. Auth form footers.
- `BackLink` (`src/components/BackLink.tsx`) — the `← LABEL` page back link, `inline-flex items-center gap-2 label-mono text-secondary hover:text-accent transition-colors duration-150 mb-9 self-start`. Renders the arrow itself (`aria-hidden`), so children are the label only. Used by the `navLink` slot in `MediaPage` (BACK TO SEARCH) and `CollectionBackLink` (BACK TO COLLECTION), which is now a thin wrapper that picks the tab href.
- `Logo` (`src/components/Logo.tsx`) — `/logo.webp` 200×50 linking home, `flex items-center gap-2.5`. Props: `className` for positioning, `priority` for the LCP preload. Used by `Header`, `HeaderSkeleton`, `AuthFormLayout` (all `priority`) and `AuthErrorState`.
- `MediaPosterLink` (`src/components/MediaPosterLink.tsx`) — 110×165 poster tile link (`w-27.5 h-41.25 rounded-xl border border-white/[0.07]`), optional genre badge (`ui-mono uppercase`) and truncated title below. Used by the home "Recently Watched" strip and the "More like this" row.

### TopBar (Header)

- Implemented in `src/components/Header.tsx`.
- Relative header bar (`h-14`) with `px-6 md:px-12` padding.
- Logo is `public/logo.webp` at 200×50 via `next/image`, `priority`. There is no text wordmark.
- Nav links use `text-sm font-medium tracking-[0.02em]` and active `bg-white/4 border-secondary/50 text-primary`.
- Right (logged in): avatar button with accessible dropdown, keyboard support and route handlers.
- Right (logged out): accent pill-shaped `Sign in` link to `/login` (`rounded-full bg-accent text-dark px-4 py-1.5 text-sm font-semibold tracking-[0.02em]`), replacing the avatar and dropdown entirely.

### StarRating

- `src/components/StarRating.tsx`.
- Renders 5 stars, supports half-stars via overlay clipping.
- Filled: `text-amber-400`; empty: `text-white/15`.
- Display-only component; used where ratings exist.

### RatingMultiSelect

- `src/components/RatingMultiSelect.tsx`.
- Select-only combobox trigger matching `Select` (`rounded-xl bg-bg2 border border-secondary/25 px-3.5 h-9.5`) with a rotating `ChevronIcon`.
- Ten icon-only rows (stored values 10 down to 1) rendered with `StarRating`; selected row adds `text-primary bg-bg3` plus an accent `CheckCircleIcon`.
- Trigger reads "Any rating", one `StarRating`, or "N ratings"; a "Clear ratings" footer appears once anything is selected.
- Listbox is `aria-multiselectable`, stays open on click, and each row carries an `aria-label` like "3.5 stars".

### MovieCard (MediaCard)

- `src/components/MediaCard.tsx`.
- Card: `rounded-xl`, `border border-white/[0.07]`, `aspect-2/3`.
- Hover lift (`-translate-y-1.25`) and hover border tint to accent.
- Poster image fills card; placeholder gradient when missing.
- Hover overlay (`MediaCardOverlay`) slides up from the bottom and holds `Button` actions. There is no text label in it; the `VIEW →` affordance this line used to describe does not exist in `src/`.
- Title/date use `text-sm`; title `font-medium`.
- Shows `StarRating` when `watchStatus === 'watched'` and `rating` present.

### MediaCardOverlay

- `src/components/MediaCardOverlay.tsx`.
- Positioned overlay that slides up on hover.
- Renders action buttons and prevents pointer event propagation to card link.

### MediaPoster

- `src/components/MediaPoster.tsx`.
- Large poster container used in detail pages.
- Rotated card visual (`-1.5deg`), rounded-2xl, heavy shadow and inset vignette.
- Uses placeholder gradient when no poster path.
- `priority` preloads the poster and drops `loading="lazy"`. `fetchPriority="high"` is a separate prop — pass it only on the single LCP poster of a page (the detail-page poster in `MediaDetailWrapper`).

### MediaInfoHeader & MediaActions

- `src/components/MediaInfoHeader.tsx` renders the whole TMDB block: genre pills, type label, `h1` (`display-serif text-[clamp(42px,5.5vw,72px)]`), director/date/runtime/score meta row, accent divider, overview. `label-mono` and `ui-mono` for labels. It renders in exactly one place, outside every Suspense boundary, and takes only `media`. Neither back link is part of it — both come through the `navLink` slot.
- `src/components/MediaActions.tsx` renders everything below the divider that depends on the signed-in user: the signed-out sign-in prompt, the `to_watch` buttons, the default add buttons, and the `watched` body (rating via `StarRating`, watched date, review) with its UPDATE / DELETE buttons.
- `src/components/MediaActionsSkeleton.tsx` is its Suspense fallback. Two `Skeleton` blocks, no text.

### MediaDetail & MediaDetailWrapper

- `src/components/MediaDetail.tsx` orchestrates detail UI and form vs info slots. Server component, no step logic.
- `MediaDetailWrapper.tsx` provides backdrop radial gradients and two-column layout with `MediaPoster` on the left (hidden on small screens). Step 2 is a CSS state: `DetailStepFlag` streams `<span hidden data-step="two">` into the layout and `group-has-[[data-step=two]]/step:*` variants hide the info column, poster, where-to-watch and recommendations.

### MediaPage

- `src/components/MediaPage.tsx` is an async wrapper used by route handlers.
- Awaits the cached TMDB fetch, then renders `MediaDetail` with the streamed `actions` and `form` subtrees.

### MediaList

- `src/components/MediaList.tsx`.
- Grid list of `MediaCard` components with responsive columns.
- Implements intersection-observer pagination and shows `Loader` while fetching.
- Only the first cards (6) get `priority`. That is one row at `xl` and about the mobile fold. The rest stay lazy.

### MenuOption

- `src/components/MenuOption.tsx`.
- The shared dropdown row: `px-3.5 py-4 text-sm`, `text-secondary hover:text-primary`, `border-b border-secondary/15 last:border-0`. `selected` adds `text-primary bg-bg3`.
- Used by `Select`, `RatingMultiSelect` and the `Header` user menu. Renders an `<li>` and forwards every `li` prop, so the role, ARIA state and keyboard handling stay at the call site. Only the look is shared.

### FieldLabel

- `src/components/FieldLabel.tsx` — the `label-mono text-secondary mb-2` label above a form field. Inline, so an added `mb-*` behaves as it did before. Used by every auth form and the profile account rows.

### Input

- `src/components/Input.tsx`.
- Controlled input with `variant` prop: `search` adds an icon and padding; `rating` shows `/10` suffix.
- Styles: rounded-xl, `h-11.5`, `bg-bg2`, focus border `accent` and `bg3`.
- Forwards ref and renders error text when provided.

### PasswordInput

- `src/components/PasswordInput.tsx` — `Input` with a show/hide toggle. Used by `LoginForm` and `RegisterForm`.
- Toggle is a `w-11 h-11.5` button pinned to the right edge of the field, `EyeIcon` / `EyeOffIcon` in `text-secondary`, `hover:text-primary`.
- Accessible name flips between "Show password" and "Hide password", with `aria-pressed`. Query the field with `getByLabel('Password', { exact: true })` in tests, or the toggle matches too.

### SearchBox

- `src/components/SearchBox.tsx`.
- Uses `Input`, `useGetMedia` and `useGetMediaDetails` hooks.
- Debounced query, filter chips (All/Movies/Series), dropdown with infinite-scroll via IntersectionObserver.
- Dropdown renders `SearchDropdownItem` entries and supports keyboard/blur closing behavior.

### SearchDropdownItem

- `src/components/SearchDropdownItem.tsx`.
- Renders compact row with poster thumbnail, title, director/year, and media_type tag.
- Navigates on mouseDown to avoid losing focus before click.

### Select

- `src/components/Select.tsx`.
- Accessible custom select with keyboard nav (ArrowUp/ArrowDown/Escape/Enter).
- Renders a listbox when open and highlights selected option.

### DatePicker

- `src/components/DatePicker.tsx`.
- Wraps `react-day-picker` and exposes a read-only `Input` that toggles the calendar.
- Click-outside closes the picker and the DayPicker disables future dates.

### UserEntryForm

- `src/components/UserEntryForm.tsx`.
- Form to add or update a user's watched entry (watched_date, rating, review).
- Uses `react-hook-form`, `DatePicker`, `Input`, `Textarea`, and `Button`.
- Calls `addUserMedia` or `updateUserMedia` and invalidates queries on success.

### Textarea

- `src/components/Textarea.tsx`.
- Styled rounded textarea (`h-30`) with focus styles, forwards ref and shows error messages.

### Button

- `src/components/Button.tsx`.
- Variants: `filled` (default) and `outlined`.
- Colors: `accent` (default) and `error`. Only affects the `filled` variant — `error` filled uses `bg-red-800 text-primary hover:bg-red-900`, `accent` filled uses `bg-accent text-dark hover:opacity-[0.82]`. `outlined` is unaffected by `color`.
- Sizes: `medium` (h-12 text-base) and `small` (h-10 text-sm).
- Uses `uppercase tracking-[0.08em] font-semibold` and merges custom classes via `twMerge`.

### Loader

- `src/components/Loader.tsx`.
- Simple spinner using a bordered circle with `animate-spin`.
- Accepts `fullScreen` prop to fill container height.

### ErrorToast

- `src/components/ErrorToast.tsx`.
- Shows a toast.error when mounted via `react-toastify`.

### HeaderSkeleton

- `src/components/HeaderSkeleton.tsx`.
- Static skeleton for the `(app)` layout `Header`, shown while the authed `Header` (which reads cookies/Supabase) streams in under PPR.
- Matches `Header` geometry: `h-14 px-6 md:px-12`, logo + wordmark, two pill-shaped nav placeholders, and `AvatarIcon` on the right.

### RecentWatched

- `src/app/(app)/RecentWatched.tsx` — async Server Component rendering the "Recently Watched" strip on the home page.
- Receives a `Promise<TrendingMovie[]>` (resolved by `getRecentWatched`) and `await`s it; renders `null` when empty.
- Hosts the section header ("RECENTLY WATCHED" + "SEE ALL →") and the horizontal `MediaPoster` scroll. Lifted out of `page.tsx` so the home shell prerenders with the hero and the strip streams in via Suspense.

### HomeAbout

- `src/app/(app)/HomeAbout.tsx` — static about section below the home hero. Two-column editorial block on `lg:` (`grid lg:grid-cols-2 gap-12 lg:gap-16`): left is eyebrow + `h2` + two paragraphs, right is the FAQ accordion. Below it a three-up feature card grid, then a `BackToTopLink`.
- `src/components/BackToTopLink.tsx` — client `button` styled like `Link`, scrolls `main` back to 0 with `behavior: 'smooth'`.
- FAQ copy lives in `src/lib/homeFaq.ts` as `HOME_FAQ`, not in the component. `faqJsonLd()` serialises the same array, so edit the questions and answers there and the accordion and the `FAQPage` structured data stay identical.
- FAQ is native `<details>` / `<summary>`. Each row: hairline `border-t border-secondary/15` on the `details` (`last:border-b`), `01`/`02`/`03` in `ui-mono text-secondary/40` (accent on `group-open`), question as `h3` (`text-base md:text-lg`), and `PlusIcon` that rotates to an × via `group-open:rotate-45`. Marker hidden with `list-none [&::-webkit-details-marker]:hidden`. The "Common questions" `h2` is `sr-only` so the heading outline survives the layout.
- Feature cards: `rounded-2xl border border-white/[0.07] bg-bg2/60 p-6`, icon in a `w-11 h-11 rounded-xl bg-accent/12` tile, index top-right, `label-mono text-accent` title, `text-sm text-secondary` body. Hover lifts the border to `white/[0.14]` and the fill to `bg-bg2`.
- **Signed-out visitors only.** `src/app/(app)/SignedOutAbout.tsx` reads the session and renders it or `null`, inside `<Suspense fallback={null}>` so the home shell still prerenders.

### Skeleton (loading.tsx skeletons)

- `Skeleton.tsx` — reusable pulsing block sized via `className`. Used by `loading.tsx` files and Suspense fallbacks.
- `MediaDetailSkeleton.tsx` — mirrors `MediaDetailWrapper`: radial gradient backdrop, rotated poster placeholder left, info column right (back link, genre pills, title, meta, divider, overview).
- `MediaCardSkeleton.tsx` — `aspect-2/3` poster block + two text lines. Used in search and collection loading grids.
- Route `loading.tsx` files: movie/series → `MediaDetailSkeleton`; collection → header + card grid; search → `h1` bar + SearchBox bar + results grid; profile → heading + profile/account/danger-zone cards.

---

---

## Auth Error Pages

- Routes: `/login/error`, `/register/error`, `/forgot-password/error`, `/reset-password/error` — auth failure pages within the `(auth)` route group.
- Rendered via `AuthErrorState` (`src/components/AuthErrorState.tsx`) — shared client component; accepts `error`, `reset`, `eyebrow`, `title`, and `ctaLabel` props.
- Layout: full-screen `fixed inset-0`, centered content column `max-w-[380px] text-center`, `animate-fade-up`.
- Background: `bg-dark` + 48px grid overlay + bottom-center radial glow in error-red.
- Icon: `LockXIcon`, `text-error`. Body copy: "Something on our end failed. Try again, or continue as a guest."
- CTA calls `reset()`; secondary "Continue as guest" link goes to `/`.

---

## Login/Register

- Implemented by `src/app/(auth)/AuthFormLayout.tsx` with `LoginForm` and `RegisterForm` as children.
- Layout: fixed two-column auth shell (`fixed inset-0 flex`). Left column contains the form; right column (desktop) shows a 3×2 grid of `MediaPoster` tiles fetched from `getTrendingMovies()`.

Left column (Form)

- Form container centered with `max-w-90` (approx 360px) and `animate-fade-up`.
- Ambient radial glows: a blue glow at the top (`-top-30`, `oklch(0.50_0.1_250/0.1)`) and a accent glow at the bottom (`-bottom-30`, `oklch(0.60_0.1_165/0.1)`), both `w-160 h-160` centered, over a 48px grid overlay at 40% opacity.
- Heading and subtext come from `(auth)/AuthFormHeading.tsx`: `mb-10` block, `title-serif mb-3` `h1` with an accent-emphasized word (`<em class="text-accent">`), `text-base text-secondary` subtitle. Its `compact` variant is `mb-8` / `title-serif text-4xl mb-2` / `text-sm text-secondary`, and `icon` adds the `w-10 h-10 rounded-xl bg-accent/10 border border-accent/20` chip above the title. Every auth screen uses it; never retype the heading block.
- Labels: `FieldLabel`.
- Inputs: use `Input` component — `rounded-xl`, `h-11.5`, `bg-bg2`, `border-secondary/25`, focus shows `border-accent` and `bg-bg3`.
- Password fields use `PasswordInput` — same `Input` styling plus an eye toggle on the right.
- Buttons: use `Button` component (color `accent`, medium size → `h-12 text-base`). Disabled/pending states handled.
- Above the form: `(auth)/GoogleSignInButton.tsx` — outlined full-width `Button`, `GoogleIcon` (18px, brand colours) left of "CONTINUE WITH GOOGLE", `gap-3`.
- Below it: `(auth)/AuthDivider.tsx` — `border-t border-secondary/25` rules either side of a mono "or", `my-6`.
- Footer link toggles between Login and Register using `text-accent` links.
- The closing line is `(auth)/AuthFormFooter.tsx` — `mt-6 text-center text-sm text-secondary`.

Right column (Visuals)

- Rendered only on `lg` and up (`hidden lg:block`).
- 3×2 grid of `MediaPoster` components; each tile fills its cell.
- Two overlay gradients: a right-to-left dark fade and a top/bottom vignette applied via absolute layers.
- Top-left logo is positioned absolutely: `/logo.webp` through `next/image` with `priority`. There is no text wordmark beside it.

TMDB attribution

- `AuthFormLayout` ends the left column with an uncarded `TmdbAttribution` (`max-w-90`, centred, `pb-6`) under the form. Every auth screen shows it, no nav links or copyright.

---

## Forgot Password / Reset Password

Both reuse `(auth)/AuthFormLayout.tsx` — same fixed two-column shell (form left, `MediaPoster` grid right on `lg+`), top-left logo, shared overlay gradients.

- `/forgot-password` (`ForgotPasswordForm.tsx`) — single email field; on success flips to a "Check your _inbox_" confirmation state, a `compact` `AuthFormHeading` with the `EnvelopeIcon` chip over `InboxNotice`. In `AUTH_ROUTES`.
- `/reset-password` (`ResetPasswordForm.tsx`) — two password fields; reached via `reset-callback`. On success signs out and redirects to `/login`. Not in `AUTH_ROUTES`.
- Both: `AuthFormHeading` title and subtext, `FieldLabel` field labels, `Button` accent medium CTA, "Back to Sign in" footer link.
- `(auth)/InboxNotice.tsx` is the "we emailed you" body: lead paragraph (`text-sm text-secondary`) plus a `mt-1 p-3.5 rounded-xl bg-bg2 border border-white/[0.07]` card headed "Didn't receive it?". Shared with `/confirm-email`; the lead line is the only thing that differs.

---

## Registration Confirmed

- Implemented by `src/app/(auth)/registration-confirmed/page.tsx` — server component, no data fetching. Reached via `api/auth/confirm-callback` after Supabase's confirmation link verifies the email; the callback creates no session, so the visitor is not authenticated. Auth route in `AUTH_ROUTES`; not in `OPEN_ROUTES_EXACT` — logged-in users are redirected to `/`.
- Reuses `(auth)/AuthFormLayout.tsx` — same fixed two-column shell (form left, `MediaPoster` grid right on `lg+`), top-left logo, shared overlay gradients, `animate-fade-up` entry.
- Mirrors `/confirm-email`: a `compact` `AuthFormHeading` whose `icon` is `CheckCircleIcon` (`src/icons/CheckCircle.tsx`) in `text-accent`.
- Heading: two-line with accent `<em>` — "You are / _all set_". Subtitle: "Your email is confirmed. Sign in to start building your collection." (visitor is logged out).
- CTA: `SignInButton` (`SignInButton.tsx`, client) — medium filled accent `Button` ("SIGN IN") navigating to `/login` via `router.push`. Page stays a Server Component.

---

## Search / Home

- Implemented in `src/app/(app)/page.tsx`.

Layout & Ambient

- Two stacked blocks inside a `relative` page container: a first-screen wrapper (`min-h-[calc(100dvh-4rem)] flex flex-col`, the viewport minus the `h-16` header) holding the hero and the Recently Watched strip, then `SignedOutAbout` flowing beneath it. Signed-in users get only the first-screen wrapper. The page scrolls inside `main` (`flex-1 overflow-y-auto`).
- Signed-out visitors collapse that full-height wrapper to `min-h-0`, so the hero sits at the top and the About section starts above the fold instead of hiding behind a blind scroll. Driven by `group-has-data-home-about` on the page container, keyed off the `data-home-about` wrapper `SignedOutAbout` renders, so it stays pure CSS and the shell still prerenders.
- Three absolute radial blobs implemented as blurred rounded divs live in the `(app)` layout.
- Blobs mimic movie color accents and a accent blob in the lower-left; implemented via inline `bg-[radial-gradient(...)]` utility classes.

Hero

- Heading is the page `h1` ("Track the movies you watch") using `display-serif text-[46px] xl:text-[52px] text-center` with accent emphasis via `<em class="text-accent">`. It renders for everyone, signed in or out, and is the only `h1` on `/`; for signed-out visitors `HomeAbout` below supplies the `h2` and `h3` levels.
- Subtext: `text-secondary text-md` and centered.
- Animations: `animate-fade-up` and `animate-fade-in` with small delays applied to hero and subtext.

Search

- Central SearchBox (`src/components/SearchBox.tsx`) placed in a `max-w-160` wrapper.
- SearchBox internals: `Input` with transparent background in the centered layout, container toggles focus state to `bg-bg2` and `border-accent` plus focus shadow `shadow-[0_0_0_3px_oklch(82%_0.10_165/0.12)]`.
- Filter chips are buttons with `ui-mono`; active chip uses `bg-accent text-dark font-medium`.
- SearchBox provides `hintTitles` from `getTrendingMovies()` and renders an animated dropdown with infinite-scroll via IntersectionObserver.

Recently Watched

- Streams in via Suspense under PPR. `page.tsx` awaits `getTrendingMovies()` (cached `use cache`) to build the hero `hintTitles`, then hands `getRecentWatched()` (Supabase, per-user) as a promise to `RecentWatched`.
- `RecentWatched` (`src/app/(app)/RecentWatched.tsx`) is an async Server Component wrapped in `<Suspense fallback={null}>`; it `await`s the promise and renders nothing when empty.
- `HomeHero` reads the same promise with `use(promise)` inside a `Suspense` to toggle the `hasRecentMedia` flag for the dropdown-shift behavior.
- Each poster link: `shrink-0 rounded-[10px] overflow-hidden border border-white/[0.07] w-27.5 h-41.25` (sized for 110×165px posters).
- Section header: left label `label-mono text-secondary` and right-side `SEE ALL →` link `ui-mono text-accent`.

- Label "RECENTLY WATCHED" DM Mono 14px secondary + "SEE ALL →" accent
- Horizontal scroll of `110×165px` MediaPoster cards, `border-radius: 10px`, `gap: 12px`

About section

- `HomeAbout` (`src/app/(app)/HomeAbout.tsx`) sits below the first screen and defines the product for search engines and first-time visitors. It carries the product definition and the FAQ accordion side by side, then the three feature cards.

Search results page (`/search`)

- Implemented in `src/app/(app)/search/page.tsx`. Column is `flex-1 flex flex-col justify-center items-center py-8 px-6 md:px-12`.
- Page `h1`: "Search _movies and series_" in `display-serif text-[clamp(28px,4vw,36px)] text-center mb-4 sm:mb-8`, accent emphasis via `<em class="text-accent">`. Server-rendered above the SearchBox.
- Copy stays the same with or without a query. The query itself is already shown by the results heading below.
- SearchBox sits under it in `mb-8 w-full max-w-160`.
- Results heading (`SearchResults` → `MediaList heading`) is an eyebrow `p` ("SEARCH RESULTS", `label-mono text-accent`) over a `title-serif text-[clamp(24px,3.5vw,38px)] leading-none` `p` holding the quoted query and the type label.
- `search/loading.tsx` mirrors the order: an `h-10 w-72` heading skeleton, then the SearchBox bar, then the results grid.

---

## Collection

- Implemented under `src/app/(app)/collection/` via `Page` (server component) and `MyMedia` (client component).

Layout & Header

- Header area: eyebrow `label-mono text-accent` and heading `display-serif`.
- Tabs: `MyMedia` maps its `TABS` array to two Links, `rounded-[10px] px-4.5 py-1.75`, active uses `bg-accent text-dark` and `aria-current="page"`.
- Filter: `Input` with `variant="search"` placed in top-right controls; `Select` (MEDIA_TYPE_OPTIONS) for media type filtering; `RatingMultiSelect` on the Watched tab only, since `to_watch` entries carry no rating.
- Search filter is debounced via `useSearch` hook.

List & Cards

- `UserMediaList` (client) fetches paginated data via `useUserMedia` and renders `MediaList`.
- `MediaList` uses a responsive CSS grid: `grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 xl:grid-cols-6 gap-5`.
- Cards are `MediaCard` components with `rounded-xl`, `border border-white/[0.07]`, `aspect-2/3`.
- Empty state shows a centered `label-mono text-secondary` message (`MediaList`, `emptyMessage` prop).
- Pagination uses IntersectionObserver to fetch next pages and shows `Loader` while loading.

Notes

- Title and counts are derived server-side; the right-side count label is omitted in favor of a prominent heading.

---

## Movie Detail

- Implemented via `src/app/(movie|series)/[slug]/page.tsx` → `MediaPage` → `MediaDetail`.

Overall structure

- `MediaPage` is an async route loader using the PPR pattern. It `await`s the cached TMDB fetch (`getMovieDetails`/`getSeriesDetails`, both `use cache` + `cacheLife('days')` + `cacheTag`) directly, so the static shell prerenders with TMDB data.
- **The TMDB block renders once.** `MediaPage` passes `baseMedia` straight to `MediaDetail`, which renders `MediaInfoHeader` outside every boundary. Only the user-dependent parts stream: `MediaPage` hands `MediaDetail` three server-rendered `<Suspense>` subtrees as the `navLink`, `actions` and `form` props. `actions` and `form` call `getEnrichedMedia` (cookies + Supabase) inside; `navLink` is the auth-gated `CollectionBackLink`.
- The `actions` fallback is `MediaActionsSkeleton` — two `Skeleton` blocks (`h-12 w-full sm:w-44 rounded-xl` and `h-12 w-full sm:w-36 rounded-xl`), `aria-busy="true" aria-live="polite"`, and no text. The `form` fallback is `UserEntryFormSkeleton`. A fallback that repeated the TMDB copy used to ship the `h1` and overview twice in the SSR HTML.
- **Step 2 is a CSS state, not a branch.** `infoSlot` always renders; `DetailStepFlag` (client, its own `<Suspense fallback={null}>` inside `MediaDetailWrapper`) emits `<span hidden data-step="two">` when the URL carries `?step=2`, and `group-has-[[data-step=two]]/step:*` variants do the swap. That keeps `MediaInfoHeader` in the prerendered shell while the step still flips instantly on `goToForm`. `MediaEntryForm` returns `null` off the same hook unless `step === 2`, so `UserEntryForm` and `DatePicker` stay out of every step-1 visitor's bundle and the draft resets on each entry. The info column therefore mounts once per page load and its `animate-fade-up` does not replay on a step switch; the form's does. `MediaActions` and `MediaEntryForm` detect saved state by checking `watchStatus` in the media object.
- `MediaDetailWrapper` provides the backdrop layers and two-column layout. The left poster column contains `MediaPoster`; it is `h-[50vh]` on small screens, `md:w-1/2` above that, and hidden on step 2 (form) below `md`. From `md` up it is a 2x2 grid: poster and info share row 1, so the poster centers against the info column down to the actions. The `whereToWatchSlot` sits in row 2 under the info column, step 1 only, and never pulls the poster down.
- **The page scrolls in `main`, never inside the detail layout.** The wrapper carries `shrink-0` alongside its `overflow-hidden`: `overflow-hidden` zeroes the element's automatic minimum size, so as a flex child of the `(app)` layout's `main` it would otherwise shrink to the viewport and silently clip everything past the fold. That was the mobile "cannot scroll" bug — `main` reported 907px of scroll while the wrapper held 1326px of content, so the overview, actions and "More like this" were unreachable. The info column must stay free of `overflow-y-auto` for the same reason: a nested scroll area there swallows the gesture on touch. `MediaDetailSkeleton` mirrors both rules so the streamed skeleton and the real tree measure the same.
- The cinematic backdrop (blue radial + dark linear overlay) is `fixed inset-0` so it covers the full viewport — header and `main` share the same gradient, no visible seam between them. The backdrop's `bg-dark` base layer makes it fully opaque, hiding the `(app)` layout's ambient blobs on movie/series pages so the header (transparent) and `main` (MediaDetailWrapper `bg-dark`) render identically. `MediaDetailSkeleton` mirrors this so the streamed skeleton matches.

Poster & Visuals

- `MediaPoster` is a rotated card (`-1.5deg`), `rounded-2xl`, heavy drop shadow and inset vignette. Uses placeholder gradient when no poster.
- Backdrop gradients and vignette overlays are implemented in `MediaDetailWrapper` via absolute `bg-[radial-gradient(...)]` and `bg-[linear-gradient(...)]` utilities.

Info & Form

- Info view (`MediaInfoHeader` + `MediaActions`) shows:
  - Back link (`label-mono`). Both variants stream through the one `navLink` slot inside `<Suspense fallback={null}>`, which reads `searchParams` there instead of above the boundary: `← BACK TO SEARCH` on `?from=search`, otherwise `← BACK TO COLLECTION` (`CollectionBackLink`) for signed-in users only, gated by a bare `supabase.auth.getUser()` check — never `getEnrichedMedia`, which would cost a user-media query for a boolean.
  - Genre pills (when available): flex-wrap row of `ui-mono uppercase px-2.5 py-1 rounded-full border border-secondary/25 text-accent` spans. Placed above the type label.
  - Eyebrow (type) using `label-mono text-secondary`.
  - Title: `display-serif text-[clamp(42px,5.5vw,72px)]`.
  - Meta row: director label and date both `ui-mono`. Optional blocks join the same row, separated by `w-0.75 h-0.75 rounded-full bg-secondary` dots: runtime (`Clock` icon + `2h 28m` for movies, `avg 56m / episode` for series), season and episode counts (series only, `5 seasons` and `62 episodes`, pluralised) and TMDB score (`text-amber-400` value, muted vote count in parentheses, `text-primary` `avg on TMDB` attribution).
  - Accent divider `w-12 h-px bg-accent opacity-60`.
  - Overview text (when available): `text-sm text-primary mb-8`, placed below the accent divider and above the action buttons (or above the rating section for watched media). It is the last thing `MediaInfoHeader` renders; everything after it streams in.
  - Action buttons: `Button` (accent filled or outlined). Add/remove flows call `addUserMedia` / `deleteUserMedia` and invalidate queries via react-query.

- Where to watch (`WhereToWatch`, streamed below `actions` in the `whereToWatch` slot): `label-mono` heading with region code, then Stream / Rent / Buy / Free with ads / Free rows of `w-10 h-10 rounded-lg` provider logos, and a `text-sm text-secondary` JustWatch credit. Every viewer gets each logo as its own link (`p-1` hit area): the exact title page where Wikidata has a provider id, otherwise that provider's search for the title, falling back to TMDB for unmapped providers. Tiers of one brand (Netflix and Netflix with Ads) show one logo; hidden when the region has no providers. With no resolvable region, `WatchRegionUnknown` renders the bare `label-mono` heading plus one `text-sm text-secondary` line saying the region could not be established, and no credit. Fallback is the text-free `WhereToWatchSkeleton`.

- Watched view (the `watched` branch of `MediaActions`) shows rating (uses `StarRating`), formatted watched date, and review text. Includes an Update button that switches to the form.

- Form view (`UserEntryForm`) uses `react-hook-form` and includes:
  - DatePicker (`DatePicker`) for `watched_date` (disables future dates).
  - Rating input (`Input` variant `rating`) validated 0–10.
  - Review textarea (`Textarea`) with maxLength 1000.
  - Submit calls `addUserMedia` (create) or `updateUserMedia` (update) and invalidates user media queries. On success it navigates or toggles back to info.

Recommendations ("More Like This")

- Rendered in `MediaDetailWrapper` below the two-column layout, only on step 1 and when `recommendations` array is non-empty.
- Section label: `label-mono text-secondary`.
- Horizontal scroll row (`flex gap-3 overflow-x-auto pb-1`) matching the home page "Recently Watched" pattern.
- Each card: `w-27.5 h-41.25 rounded-xl overflow-hidden border border-white/[0.07]` with `MediaPoster` inside.
- Genre badge overlay: `ui-mono uppercase` in a `bg-dark/70 text-accent` pill at bottom-left of the card.
- Title below card: `text-sm text-secondary truncate`, transitions to `text-primary` on hover.
- Cards link to `/movie/{id}-{slug}` or `/series/{id}-{slug}`.
- Padding: `px-6 md:px-12 pb-8`.

Interactions & Accessibility

- `MediaCard` and detail actions use Links/Buttons with clear focus and hover states.
- Keyboard and mouse interactions are handled in dropdowns and selects (accessible listbox behavior in `Select`).

---

## Profile

- Implemented via `src/app/(app)/profile/page.tsx` (server) → `ProfileContent.tsx` (client).
- Route: `/profile` (private, auth required).

Layout

- Centered single column `min-w-full sm:min-w-150 px-6 py-10 md:py-16`, vertically centered via `my-auto flex flex-col`.
- Entry animation: `animate-fade-up`.
- Heading: `title-serif text-4xl md:text-5xl` with accent emphasis (`<em class="text-accent">`): "Your _Profile_".

Profile Card

- `bg-bg2 border border-secondary/25 rounded-2xl p-6`, horizontal flex with `gap-6`.
- Avatar: `w-22 h-22 rounded-full border-2 border-accent` with overflow hidden. Shows uploaded image or serif initials fallback (`font-serif text-3xl`).
- Edit avatar button: absolute-positioned circle (`w-7 h-7 rounded-full bg-bg2 border border-secondary/50`) with `PencilIcon` (`src/icons/Pencil.tsx`) in `text-accent`. Triggers hidden file input.
- Avatar upload: client-side validation (JPEG/PNG/WebP/GIF, max 1 MB), uploads to Supabase `avatar` bucket at `{user_id}/avatar.{ext}`, calls `updateAvatarPath` service.
- Display name: `label-mono text-secondary` label. Name shown as `text-2xl font-semibold` with the same `PencilIcon`.
- Inline edit mode: `Input` component with Save (`ui-mono uppercase text-accent`) and Cancel buttons. Enter saves, Escape cancels. Max 50 characters.

Account Card

- `bg-bg2 border border-white/[0.07] rounded-2xl p-6`.
- Section header: `label-mono text-base text-secondary`.
- Collapsible rows are `profile/SettingsRow.tsx`: a full-width button holding a `label-mono` label plus an optional `summary` node, and a `ChevronIcon` that rotates on open/close (`rotate-90` / `-rotate-90`). `tone="error"` tints label and chevron red. The button carries `aria-expanded` and `aria-controls`. Used by the email, password and delete rows.

- **Email row**: shows current email, expands to `Input` for new email + `Button` "Update email". Calls `updateEmail` service.
- **Password row**: shows `••••••••` when collapsed. Expands to three inputs (current, new, confirm) + `Button` "Update password". Calls `updatePassword` service. Omitted when `hasPassword` is false (Google-only account); the email row then drops its bottom rule.

Danger Zone Card

- `bg-bg2 border border-red-400/20 rounded-2xl p-6`.
- Header: `label-mono text-base text-error`.
- Collapsible delete section with confirmation: user must type "DELETE" in input.
- Delete button: `bg-red-800 hover:bg-red-900 text-primary`. Calls `deleteAccount` service.

Sign Out

- Centered `Button` with `variant="outlined"` and `px-16`. Calls `logout` service.

Services

- `services/getProfile.ts` — fetches user profile (server-side).
- `services/updateProfile.ts` — `updateDisplayName` and `updateAvatarPath` functions.
- `services/account.ts` — `updateEmail`, `updatePassword`, `deleteAccount` functions.
- `services/auth.ts` — `logout` function (shared with other pages).

---

## About, Terms and Privacy

Static content pages, open routes (no auth required). All three render through one shared shell.

### StaticContentPage

- `src/components/StaticContentPage.tsx` — server component, props `title`, `subtitle`, `sections`. Each page supplies only its metadata and its `StaticSection[]` copy.
- Layout: `min-h-full px-6 md:px-12 py-12`, `max-w-2xl mx-auto`.
- Title (`h1`): `title-serif text-3xl sm:text-4xl text-primary`.
- Subtitle label: `label-mono text-secondary`.
- Section headings (`h2`): `label-mono text-accent`.
- Body text: `text-base text-secondary`. Sections stack with `space-y-8`.

### About (`/about`)

- Sections: What MidnightFrame Is, Who Runs It, What It Is Not, Where the Data Comes From, Contact.
- Indexable, unlike the noindex app routes. Listed in `sitemap.ts` with `STATIC_PAGE_LAST_MODIFIED`.

### Terms (`/terms`)

- Sections: Acceptance, Use of Service, User-Generated Content, Account Termination, Disclaimer, Changes.

### Privacy (`/privacy`)

- Sections: Who We Are, What We Collect, How We Use It, Storage, Analytics and Error Reporting, Data Retention, Your Rights, Contact.

---

## Footer

`src/components/Footer.tsx` — presentational, no data fetching. One optional prop, `attributionOnly`.

**Where it renders.** Every `(app)` route, for every viewer, signed in or out, exactly once. `RouteFooter` (client, renders only `<Footer />`) picks the slot from the pathname. On `INFINITE_SCROLL_ROUTES` (`lib/infiniteScrollRoutes.ts`: `/search`, `/collection`) it is a `shrink-0` sibling after `main`, pinned outside the scroller, never sticky over cards. Every other route renders it as the last child of `main` with `mt-auto`: short pages put it at the viewport bottom, long pages scroll to it. Page roots that fill `main` use `grow`, not `min-h-full`. TMDB attribution must show wherever TMDB data appears.

**Scroll container.** `main` in `(app)/layout.tsx` scrolls, not the viewport. An `IntersectionObserver` inside it must set `root: element.closest('main')`.

**Viewport height.** The `(app)` shell is sized `h-dvh`, never `h-screen`: `100vh` on mobile measures the viewport as if the browser toolbars were retracted, so the bottom ~90px of the shell sat below the fold, and `body { overflow: hidden }` left no way to scroll to it. Do not reintroduce `vh` units in the app shell. Home fills `main` with `grow` and flex, not a viewport calc.

**Variants.** `RouteFooter` passes `attributionOnly` from the same `pinned` flag, so the set of routes is one list. Pinned (`/search`, `/collection`): `<footer>` plus `TmdbAttribution`, left-aligned, no nav, no copyright. Legal links are not reachable from those pages. In-flow (everywhere else): the full footer below.

**Layout (in-flow):** `relative z-10 mt-auto shrink-0 border-t border-white/[0.07] px-4 py-3 md:px-12`. Stacked and centred below `lg`, one row at `lg+` (`justify-between`): nav and copyright left, TMDB credit right.

**Nav links:** About, Privacy Policy, Terms & Conditions (NextLink), Contact (mailto: `nfo@midnightframe.app`). `ui-mono uppercase text-secondary hover:text-accent`. Below `sm` the labels shorten to About, Privacy, Terms; the rest stays as `sr-only` so the accessible name is unchanged.

**Copyright:** `© 2026 MidnightFrame`, `ui-mono uppercase text-secondary`, hidden below `lg`, so small screens carry only nav and the TMDB credit.

**TMDB credit:** `TmdbAttribution` (`src/components/TmdbAttribution.tsx`), shared with the auth screens, `max-w-xl`, no card. The whole anchor rests at `opacity-80` and goes to `opacity-100` on hover, the only hover effect. Resting contrast is about 6.2:1 on `bg-dark`, above AA. Logo `60×8`, `mt-2`. The auth screens get the same dimming.

## Social Share Image (Open Graph)

`src/app/opengraph-image.png` — one static card for the whole site. It is what Slack, iMessage, WhatsApp, X, Facebook and LinkedIn render for any shared MidnightFrame URL except movie and series pages, which use the TMDB poster instead.

---

## Installed App (PWA chrome)

`src/app/manifest.ts` — the site is installable. There is no service worker, so nothing works offline.

- **Chrome.** `display: 'standalone'`, so the installed app has no browser address bar. `orientation: 'portrait'`.
- **Splash and title bar.** `background_color` and `theme_color` are both `#0d0d10`, the `bg` token, so the launch splash and the OS title bar match the page background with no light flash. The root layout's `viewport` export sets the same value as `themeColor` plus `colorScheme: 'dark'`, which also tints mobile browser chrome on the normal site. Both read `THEME_COLOR` from `lib/seo.ts`.
- **iOS.** `metadata.appleWebApp` in the root layout sets `statusBarStyle: 'black-translucent'`, so the dark page bleeds under the status bar. iOS ignores the manifest `display` field, so this block is what makes standalone launch work there.
- **Launcher icon.** The manifest points at the three files described under [App Icons (PWA)](#app-icons-pwa): the 192 and 512 at `purpose: 'any'`, the maskable 512 at `purpose: 'maskable'`.
- **Launch target.** `start_url` is `/`, the home page. A signed-out install opens on real content, not the login screen.

---

## Error & Not-Found Pages

- `(app)/error.tsx` and `(app)/not-found.tsx` render inside the (app) layout (Header visible). Root `src/app/not-found.tsx` is full-screen with its own bg and ambient gradients.
- The 404 content column lives once, in `components/NotFoundState.tsx` (client, owns the `useRouter` push). Both `not-found.tsx` files are thin server wrappers supplying only their own `<main>`. `ErrorState.tsx` plays the same role for the error pages.
- No card/panel. Centered content column with soft radial glow: accent for 404, red for error.
- 56px icon above eyebrow: `ClapperboardIcon` (accent) for 404, `AlertCircleIcon` (red) for error.
- Eyebrow: mono small uppercase. Title: serif display with one italicized accent word.
- Actions use pill-shaped buttons — 404: single "Back to home" link; Error: "Try again" (`reset()`) + "Go home".
