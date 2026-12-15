# iPad Ajanda — Apple Pencil Planner

Handwrite on reusable planner pages in iPad Safari, keep notebooks on the device without an account, and optionally sync them to another device.

## What it does

- **Write and edit:** Draw with pressure-sensitive ink, erase part of a stroke, or use the lasso to move and scale selected strokes. A Pencil-only mode keeps finger gestures available for pan and zoom.
- **Organize and personalize:** Group notebooks in folders, add section tabs, and combine calendar layouts or blank templates with typed notes, stickers and photos.
- **Navigate and export:** Drag to turn a page, browse spreads or a page grid, export a page as PNG, or use the browser's print-to-PDF workflow for a notebook.

## Architecture

```mermaid
flowchart LR
    A["Apple Pencil and Pointer Events"] --> B["Editor: Canvas 2D ink engine"]
    B --> C["Strokes, items and page state"]
    C --> D["IndexedDB: local persistence"]
    D <-->|"Optional sync"| E["Merge by ID and content clock"]
    E <-->|"Conditional writes and Realtime updates"| F["Supabase: per-user state with RLS"]
```

The [editor](components/editor/Editor.tsx) captures ink, and the [Canvas renderer](lib/render.ts) draws templates and page content. Pages retain editable strokes and items rather than being stored as flattened images. During sync, [`pageSync.ts`](lib/pageSync.ts) uses per-stroke and per-item clocks plus deletion markers: two devices can add different strokes to the same page, while an erased stroke stays erased. The [store](lib/store.tsx) checks the remote row's `updated_at` before updating it and keeps snapshots for recovery.

**Stack:** Next.js App Router, React, TypeScript, Tailwind CSS, Canvas 2D, IndexedDB, Supabase (Auth, Postgres and Realtime) and Node's built-in test runner.

## Run locally

Use Node.js 22.18+ on the 22.x line and npm. The test runner imports TypeScript files directly.

```bash
npm ci
npm run dev
```

Open `http://localhost:3000`. No account or environment file is required for local editing. For an iPad walkthrough, use an address reachable from the iPad, open it in Safari, and optionally select **Share → Add to Home Screen**.

**Optional cloud sync:** Apply [`supabase/schema.sql`](supabase/schema.sql) to an isolated Supabase project and enable the email auth method you plan to use. If you use email confirmation or magic links, add the exact app URL (scheme, host and port) to the allowed redirect URLs in Supabase, including the LAN address you open on the iPad. Supabase's default mailer only delivers to project-team addresses; use such an address or configure custom SMTP. Copy [`.env.example`](.env.example) to `.env.local` and set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` (the public anon key, never the service-role key). Restart the dev server and sign in from the app's cloud dialog.

## Verification

`npm test`: **5 passing tests**, verified locally. Three check page-curl rendering geometry; two check page merges, including concurrent drawings and preserving deletions. These tests do not exercise physical Apple Pencil input or live Realtime sync.

```bash
npm test
npm run lint
npm run typecheck
npm run build
```

## Project status

This portfolio copy is designed for iPad Safari. Notebooks persist locally in IndexedDB, but there is no service worker to guarantee an offline reload.

## Built with AI coding tools — my role

Built with AI coding tools (Claude Code and Codex); they wrote most of the code. I set the product direction, designed the page-turning and image-insert workflows, tested the original app on a real iPad, reported bugs and checked the fixes.

## License

[MIT](LICENSE). The bundled Poppins and Lora fonts have separate [Poppins](public/fonts/poppins-OFL.txt) and [Lora](public/fonts/lora-OFL.txt) SIL Open Font licenses.
