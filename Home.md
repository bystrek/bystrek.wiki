# bystrek devlog

Session-by-session build log for [`bystrek/bystrek`](https://github.com/bystrek/bystrek). Each entry records what was decided, what was built, what broke, and — most importantly — *why*. Not recoverable from `git log`.

Structure per entry: **Date/Goal** → **What we decided** → **What we actually built** → **Problems hit along the way** → **Current state**. Multiple sessions on the same date append a `## Continuation: <topic>` section rather than opening a new day.

Written by the assistant during working sessions.

## Days

- [Day 01 — 2026-08-04](2026-08-04-day-01) — Stand up the infrastructure for a personal AI assistant that can manage calendar and notes, starting with iCloud Calendar.
- [Day 02 — 2026-08-06](2026-08-06-day-02) — Get a real chat UI talking to Claude, replacing the placeholder landing page.
- [Day 03 — 2026-08-07](2026-08-07-day-03) — Notifications: chat on Mac (or anywhere) → push on phone.
- [Day 04 — 2026-08-08](2026-08-08-day-04) — Lock the tech stack (frontend, backend framework, ORM, runtime, auth) and sequence the build order, before writing any code.
- [Day 05 — 2026-08-09](2026-08-09-day-05) — Step back, close day four's loose ends, and decide a testing strategy before starting calendar.
- [Day 06 — 2026-08-10](2026-08-10-day-06) — Something small and visible in the UI — auth-adjacent if it fit naturally.
- [Day 07 — 2026-08-14](2026-08-14-day-07) — A local dev setup script — check prerequisites and run `api`/`ui`/Postgres locally without manual `.env` setup.
- [Day 08 — 2026-08-19](2026-08-19-day-08) — Auth wiring — the thing blocking every domain table after it.
- [Day 09 — 2026-08-20](2026-08-20-day-09) — Work out how chat/LLM interaction with the calendar (and every future domain) actually has to be built — before writing any of it.
- [Day 10 — 2026-08-20](2026-08-20-day-10) — Execute the SvelteKit → Angular migration — full re-port of login, push notify, and household admin.
- [Day 11 — 2026-08-22](2026-08-22-day-11) — Ship the chat page plus a small user profile page.
- [Day 12 — 2026-08-23](2026-08-23-day-12) — Close the `update-user` image size gap, then a roadmap brainstorm for MVP vs. deferred.
- [Day 13 — 2026-08-24](2026-08-24-day-13) — Fix issue #17: calendar event create/update silently shifted by the server-vs-user timezone delta.
- [Day 14 — 2026-09-01](2026-09-01-day-14) — Decide whether to pivot from PWA-only to a Capacitor-wrapped native iOS build via EU sideloading.
- [Day 15 — 2026-09-02](2026-09-02-day-15) — Debug why chat has been getting weekdays and week windows wrong (issue #18); design a self-hosted tool-call logging setup; migrate devlog to this wiki (issue #30); redraw the logo as a chunky block "b" (issue #25); make the chat input transparent to close the post-brutalist UI punch list (issue #23); runtime config + dev proxy so a local UI can run against the deployed API, and trust any localhost origin in CORS (issue #34); move chat scrolling to the content pane with a sticky input bar, and fix bubble markdown styles that emulated encapsulation had silently disabled.
- [Day 16 — 2026-09-03](2026-09-03-day-16) — Migrate every form in `ui` off manual `signal()` fields + `FormsModule`/`ngModel` onto Angular's Signal Forms (issue #41); fix error/loading visibility across every form; build out issue #51 (Pixelarticons icon set, redesigned error banner, Jersey 10 font) and an unplanned rebrand — new lowercase-b logo mark replacing the Mondrian brand assets.
- [Day 17 — 2026-09-04](2026-09-04-day-17) — Build the Agenda view (issue #37) end to end: Claude Design mockup, `GET /calendar/events` endpoints (PR #57, merged), and the day/week/detail UI (PR #58) — plus a real timezone display bug caught against real data.
- [Day 18 — 2026-09-12](2026-09-12-day-18) — Migrate bystrek.dev off the DigitalOcean droplet to the home server: pull-based deploy via webhook behind Cloudflare Tunnel, replacing SSH push. Droplet destroyed.
- [Day 19 — 2026-09-13](2026-09-13-day-19) — Remove model-evaluation tooling from the application stack and archive the Ollama evaluation decisions here.
- [Day 20 — 2026-09-14](2026-09-14-day-20) — Kick off the Compose → k3s/Flux migration: scope a read-only Cloudflare inventory token and write the full GitOps desired state offline (Bundles 1–2).
- [Day 21 — 2026-09-15](2026-09-15-day-21) — Realize the only remote path in runs through the tunnel about to be replaced, and design permanent break-glass recovery access instead of proceeding off-site.
- [Day 22 — 2026-09-16](2026-09-16-day-22) — Build and prove a break-glass SSH hostname as an independent, reboot-safe SSH path before touching the legacy runtime (Bundle 2.5).
- [Day 23 — 2026-09-17](2026-09-17-day-23) — Stand up the empty k3s/Flux platform and restore BookOrbit, Bystrek, AdGuard, and Ollama/Open WebUI onto it (Bundles 3–4).
- [Day 24 — 2026-09-18](2026-09-18-day-24) — Cut production DNS over to k3s, fix a restored-data chat-history 500 and a host DNS outage caused by AdGuard's LAN DNS service, then drop LAN DNS for good.
- [Day 25 — 2026-09-22](2026-09-22-day-25) — Close out Bundle 5 (session ran past midnight): gate deploys on CalVer release tags instead of `main`, validate the cutover, remove the legacy webhook and Compose-era Cloudflare resources.
- [Day 26 — 2026-09-23](2026-09-23-day-26) — Add Jellyfin to the homelab: Tailscale-only remote access (partially reversing its decommission), a DNS-only tailnet hostname, and HTTPS through a separate Traefik entrypoint so video never touches Cloudflare. Later the same day: remove the Compose runtime from the host (Bundle 5), clean up Compose-era docs, share the Radeon 780M between Jellyfin (VAAPI) and Ollama (Vulkan) with a device plugin, move chat to Qwen3-8B, and recover from a ~35-minute API outage caused by a dead GHCR pull token.
- [Day 27 — 2026-10-17](2026-10-17-day-27) — Add separate, encrypted chat conversations and a new-chat/switch control while preserving existing messages.
- [Day 28 — 2026-10-25](2026-10-25-day-28) — Make "ask your calendar" reliable on a small local model: benchmark listed dates against date words across simulated weekdays, switch to date words on qwen2.5:7b (175/175), and keep a credential-free eval in the repo (PR #125).
- [Day 29 — 2026-11-01](2026-11-01-day-29) — Local calendar copy, part 2 (issue #136): a Postgres copy checked against CalDAV before every read, with a resumable background first download and advisory-locked sync, as one PR.
- [Day 31 — 2026-11-11](2026-11-11-day-31) — The diary (issue #160) in seven PRs: Agenda renamed to Timeline, diary schema and API, an LLM draft endpoint with its eval, logged events on the timeline, log mode in the command bar, personal API tokens, and the Apple Health import (PR #178).
- [Day 32 — 2026-11-13](2026-11-13-day-32) — Ekierka spike (issue #180): Zag-based web components used from Angular, built twice. Stencil (segmented control, scoped-slot alert, top-layer combobox) works but only offers value accessors for forms. Lit plus our own Custom Elements Manifest → Angular generator makes each element a native signal-forms control, with native slots and a smaller runtime. Recommendation: Lit.
