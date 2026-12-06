# Chwile — Twoja ramka

A personal photo frame for iPad, in English by default with a Polish language option, with looping full-screen photography, clock, date, event countdowns, and Warsaw weather.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

_Populate as you build — short repo map plus pointers to the source-of-truth file for DB schema, API contracts, theme files, etc._

## Architecture decisions

- The initial product is a private single-device frame, not a shared cloud gallery. Photos remain in browser storage. This avoids making personal photos public without accounts; clearing browser data removes the local library.
- Weather uses Open-Meteo's public forecast service; no provider account is needed.
- Daily motivational quotes rotate through a curated selection verified against BrainyQuote's Motivational category. Author/source metadata is retained in code but not displayed, as requested. This is not a live feed.

## Product

_Describe the high-level user-facing capabilities of this app once they exist._

## User preferences

- Typography should be in Apple's style: native system sans-serif (San Francisco on iPad), including the clock and date, with thicker lettering.
- Display schedule in Warsaw time: dim to minimum at 21:45, black screen with only the time from midnight, resume photos at 90% at 05:45. Include manual display control for viewing photos at night.
- Remove the large calendar and replace it with editable countdown events in settings. The only defaults are two annually recurring events named `KOCHANIENKA'S BIRTHDAY`, on December 9 and December 15.
- Keep countdown much smaller, show only one eligible event at a time, and show it only within 30 days of the event.
- Countdown is text only, without a background, border or card.
- Allow entire-photo or screen-filling display globally, with individual photo/clip overrides and horizontal/vertical focal positioning. Do not crop via slow zoom when showing an entire photo or custom framing.
- Do not display authors or links under quotes.
- Support motion content in loops. Live Photos must be exported using iPad Photos → Save as Video before import; a browser image picker does not reliably provide the original Live Photo motion.
- Once per day at a random time between 01:00 and 04:00, show “CZEMU NIE ŚPISZ KOCHANIEŃKA?” for one minute in large black lettering on white at maximum brightness.
- Show a short English motivational quote from BrainyQuote's Motivational category each day, headed exactly `quote for today`.
- In settings, the night feature is named `surprise` and offers only an on/off switch, without revealing or editing its message text.
- Default the app to English, with an editable Polish language option. Keep the display mode names exactly `auto`, `day time`, `sleep mode`, `clock`.
- Offer settings from the main display, including editable clock/text colors and display appearance.
- Settings interface accents should be royal navy rather than burgundy.
- Preserve full-screen photos, automatic changes, elegant clock and date, Warsaw weather, a minimalist Scandinavian appearance, and adding personal photos from an iPad.

## Gotchas

- Browser brightness is an application-level visual simulation; Safari cannot control the iPad backlight or wake a locked device. Night timing requires an open, active application.
- Manual display overrides expire at the next scheduled display transition. The once-nightly white message takes priority over both scheduled and manual display modes.
- The Chwile icon download is `artifacts/chwile/public/icons/chwile-1024.png`. Browser favicons use 16/32px PNGs and a multi-size ICO; iPad Home Screen icons use opaque 152/167/180px PNGs. Links in `index.html` use Vite's `%BASE_URL%`.
- To add Chwile on iPad, open the app in Safari and choose Share → Add to Home Screen. Existing Home Screen icons may remain cached by iPadOS. Do not delete an installed web app or clear its website data just to refresh an icon: the photo library is stored locally and could be lost.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
