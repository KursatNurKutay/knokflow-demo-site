# knokflow-demo-site

A static demo site for **Demirkale Çelik Kapı**, a fictional steel-door
manufacturer in Kayseri, Türkiye — built to showcase
[KnokFlow](https://github.com/KursatNurKutay/knokflow) (a product of Koby
Soft) in a realistic manufacturer-website setting.

This is deliberately **not** shaped like the Dentflow/Vetflow demo sites
(fictional clinic storefronts with hours/team/FAQ). KnokFlow's product is
inherently visual — "upload a photo of your door, see it replaced with one
of ours" — so this demo puts that interaction front and center in the
hero, instead of behind a chat bubble. Everything else (product catalog,
certifications, audience segments, export) follows real B2B
manufacturer-site structure, not consumer-clinic structure.

It's also separate from
[knokflow-web-page](https://github.com/KursatNurKutay/knokflow-web-page),
which is KnokFlow's own real marketing site (`knokflow.com`-to-be) — same
split as `dentflow-demo-site` vs. `dentflow-web-page`.

## The visualizer

The hero's door visualizer is **mocked, not real AI** — there's no KnokFlow
backend deployed yet (per `knokflow-work`'s PHASE0 plan, the app is still
mid-transformation from DentFlow's codebase). Clicking a model swatch sets
a `data-model` attribute on the SVG door scene; CSS rules keyed off that
attribute swap the door panel's fill (and, for the paneled-steel model, an
overlay showing raised panel moulding). No image upload, no server call —
plain CSS + ~20 lines of vanilla JS, no library.

The 4 visualizer models match 4 of the 6 product catalog cards exactly, so
the catalog and the visualizer tell the same story.

## Content source

- Company identity ("Demirkale Çelik Kapı", Kayseri HQ) is fictional, but
  grounded in research: Kayseri genuinely produces ~9 of every 10 Turkish
  steel doors; "26+ countries" and the naming pattern (Turkish word + an
  English "-door"-adjacent feel, avoiding collision with the real
  "Kalekilit" brand) are modeled on real companies like ABSDOOR (Kayseri,
  exports to 26 countries).
- Product specs (1.2mm sheet steel, 10mm MDF backing, multi-point locks
  with electronic/fingerprint options, TSE/CE/ISO certification) are
  pulled from real steel-door manufacturer product pages, not invented.
- No local TRNC steel-door manufacturer could be found in research — the
  fictional company is Turkey-based with a TRNC/export desk, matching how
  the real market appears to work (import/distribution, not local
  manufacturing).
- No prices anywhere, and no WhatsApp/Meta links — KnokFlow's own product
  explicitly does not integrate with WhatsApp/Instagram/Facebook, so this
  demo doesn't either.

## What's here

- `index.html` — single-page site: hero + visualizer, how-it-works,
  product catalog, certifications, audience segments (dealers /
  construction companies / exporters), export band, contact.
- `css/styles.css` — independent design system from the other demos (cool
  slate/steel palette, not Dr. Aslan's teal or Happy Claw's green), same
  structural patterns (fixed-color demo banner for dark-mode contrast,
  responsive header/nav).
- `favicon.svg` — simple door-frame icon.

No build tooling, no dependencies, no chat widget embed (none exists to
embed yet).

## Deployment

Not yet deployed.
