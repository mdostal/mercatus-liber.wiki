# Decisions Log

A short index into the real design-discussion docs behind past decisions. Each links to the
full reasoning rather than duplicating it — read the linked doc in the repo for the complete
discussion, scope, and risk assessment.

All paths are relative to the repo root, under `.pHive/epics/<epic>/docs/design-discussion.md`.

| Decision | Epic | Doc |
|---|---|---|
| Brand colors, typography, and logo mark selection | `framework-brand-system` | [design-discussion.md](https://github.com/mdostal/mercatus-liber/blob/master/.pHive/epics/framework-brand-system/docs/design-discussion.md) |
| Giving each demo store a genuinely different persistence backend | `per-demo-backend-diversity` | [design-discussion.md](https://github.com/mdostal/mercatus-liber/blob/master/.pHive/epics/per-demo-backend-diversity/docs/design-discussion.md) |
| Accepting free-tier backend downtime + building graceful degradation and a keep-alive job | `free-tier-resilience-and-keepalive` | [design-discussion.md](https://github.com/mdostal/mercatus-liber/blob/master/.pHive/epics/free-tier-resilience-and-keepalive/docs/design-discussion.md) |
| Docs vs. wiki vs. examples: where different kinds of content should live | `docs-wiki-examples-architecture` | [design-discussion.md](https://github.com/mdostal/mercatus-liber/blob/master/.pHive/epics/docs-wiki-examples-architecture/docs/design-discussion.md) |
| Single-tenant mode + separately-deployed sample store URLs | `separate-deployed-sample-stores` | [design-discussion.md](https://github.com/mdostal/mercatus-liber/blob/master/.pHive/epics/separate-deployed-sample-stores/docs/design-discussion.md) |
| Printful-first dropship/merch fulfillment, structured shipping addresses | `dropship-merch-address-wiring` | [design-discussion.md](https://github.com/mdostal/mercatus-liber/blob/master/.pHive/epics/dropship-merch-address-wiring/docs/design-discussion.md) |
| Why Mercatus Liber over existing free/OSS commerce platforms | *(repo root)* | [`shop/.pHive/epics/v1-launch/docs/oss-cart-cba.md`](https://github.com/mdostal/mercatus-liber/blob/master/README.md#why) (cited from the README's "Why" section) |

For the full list of every epic's own design-discussion doc (not just the ones above),
browse `.pHive/epics/*/docs/design-discussion.md` in the repo directly.
