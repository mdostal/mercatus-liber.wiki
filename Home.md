# Mercatus Liber Wiki

This wiki is for low-friction, frequently-changing content — FAQ, troubleshooting, and a
short decisions log. For durable structured reference (package docs, the integrations
catalog, architecture), see **[the docs site](https://mercatus-liber-docs.vercel.app)**.

## Pages here
- **[FAQ](FAQ)** — common questions, answered honestly against this repo's real current state.
- **[Troubleshooting](Troubleshooting)** — specific, real error signatures and what they mean.
- **[Decisions Log](Decisions-Log)** — an index into the real design-discussion docs behind
  past calls (brand, per-demo backend diversity, etc.), not a duplicate of their content.

## Elsewhere
- **Docs site:** [mercatus-liber-docs.vercel.app](https://mercatus-liber-docs.vercel.app) —
  architecture, subsystem docs, the [integrations catalog](https://mercatus-liber-docs.vercel.app/integrations),
  and the [sample stores page](https://mercatus-liber-docs.vercel.app/sample-stores).
- **Live demos:** each of the three reference demo stores now has its own independently
  deployed, real Vercel project (epic `separate-deployed-sample-stores`, closed out):
  [The Print Shop](https://mercatus-liber-print-shop.vercel.app),
  [Northline Home Tech](https://mercatus-liber-northline.vercel.app), and
  [Broadleaf & Co.](https://mercatus-liber-broadleaf.vercel.app) — each live-verified to serve
  that one store's real content at its own root URL, with Clerk admin sign-in confirmed working
  on every new domain. The original shared deployment's `/demo/<slug>` paths at
  [commerce.mdostal.com](https://commerce.mdostal.com) are additive, not replaced, and still
  work the same as before. Full detail on the [sample stores doc
  page](https://mercatus-liber-docs.vercel.app/sample-stores).
- **Repo:** [github.com/mdostal/mercatus-liber](https://github.com/mdostal/mercatus-liber)
