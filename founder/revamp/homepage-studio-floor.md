# Rapid Studio homepage: "The Studio Floor" (concept + copy)

Built from `homepage-brief.md` and offer v3. Items in **[brackets]** are facts only you can supply. Never fill them with guesses or demo numbers on the live site.

---

# PART 1: THE EXPERIENCE

## The idea in one line
The homepage is a dark, living studio. Fragments of a store drift in space and are assembled, in real time, by two cursors: **[Designer]**, the human, and **Rapid Process**, the system. The visitor watches a pit crew build a store, then sees the safety systems that protect theirs.

## Structure: one canvas, ten scenes
- **One fixed Three.js canvas** sits behind the page. **All text stays as real HTML** on top of it, for SEO, accessibility and fast first paint.
- Scrolling moves a **camera along a path** through ten "stations" (scenes). Each copy section is pinned while its scene plays.
- The text reads fine even if the 3D never loads.

| # | Scene | What happens in 3D | Copy section |
|---|---|---|---|
| 1 | **Assembly** | ~300 floating fragments (product cards, swatches, type specimens, buttons) drift in deep navy space, then snap together into a finished store homepage as the headline lands. The mouse pushes fragments away slightly (magnetic field), and they re-form. | Hero |
| 2 | **Settle** | The homepage drifts back and dims. A thin glass band slides in with proof points. | Proof strip |
| 3 | **The old way** | The store breaks apart slowly; fragments sag, grey out and drift away, next to an animated calendar stretching across months. | Problem |
| 4 | **Two cursors** | On a glass canvas, the **Rapid Process** cursor (fast, monospace label) lays out 10 layout variants in under a second. The **[Designer]** cursor (slower, handwritten-style label) picks one, nudges spacing and swaps a typeface. The other 9 dissolve. | The offer / how we work |
| 5 | **Counter wall** | Large monospace numbers tick up as you scroll, glowing faintly. They funnel down to one. | Process metrics |
| 6 | **Film strip** | The page pins and scrolls **sideways** through 7 cinematic frames (Day 0–7), each with a short loop. | How it works |
| 7 | **Spotlight** | The camera finds a single soft light; the designer's portrait and portfolio tiles float in a slow arc. Hovering a tile tilts it forward. | The designer |
| 8 | **Scan** | A thin light beam sweeps a sample store; diagnosis tags pop out and stick to the side. | Store X-ray |
| 9 | **Safety systems** | Four glass modules power on one by one with a soft glow and a status label. | Guarantees |
| 10 | **Pull-back** | The camera pulls back; the finished store shrinks onto a phone held in a hand, the screen lit. The final CTA appears beside it. | Final CTA |

Pricing, the Founding Client Program, who it's for, and the FAQ sit **after scene 9 on calm glass panels**, with minimal motion so they read easily.

## Look and feel
- **Colour:** deep navy-black background (#070B14 range); soft volumetric light in cool blue; **one warm accent** (amber or signal orange) for CTAs and "Rapid Process" highlights.
- **Type:** a refined serif for headlines (e.g. a high-contrast editorial serif); a technical monospace for labels, counters and the "Rapid Process" cursor; a clean sans for body copy.
- **Materials:** frosted glass panels, thin 1px light edges, subtle grain to avoid flat banding.
- **Motion rules:** slow, confident easing (long ease-out); nothing bounces; everything settles. Scroll controls motion, but there are no scroll traps: every scene can be passed in one flick.
- **Sticky CTA:** after the hero, a small pill "Get my free mock-up" stays in the corner.

## Three.js build notes (for the developer)

**Scene and scroll**
- Three.js (r160+), **GSAP ScrollTrigger** for pinning and timelines, **Lenis** for smooth scrolling (disabled when the user has turned off animation).
- Camera moves along a `CatmullRomCurve3`; scroll progress maps to a point on the curve. Each scene is a GSAP timeline keyed to that progress.
- Render only while the canvas is visible (IntersectionObserver) and pause when the tab is hidden.

**The fragments (scene 1, reused in 2 and 3)**
- One `InstancedMesh` of textured planes; all fragment images in **one texture atlas** (KTX2/Basis compressed, under ~1.5 MB).
- Each instance stores a "scattered" and an "assembled" position. A single shader uniform `uAssemble` (0→1) blends between them, so the GPU does the morph without per-frame JavaScript work.
- **Magnetic cursor:** cast the pointer onto a plane and pass its position as a uniform; the vertex shader pushes nearby instances outward with falloff, and they spring back.
- **Volumetric light:** fake it with a few additive gradient planes and light fog. Use bloom post-processing **on desktop high-tier GPUs only**.

**Two cursors (scene 4)**
- Build as an **HTML/SVG overlay** on a glass plane rather than 3D geometry: crisper text, cheaper to render, easy to localise. The 10 layout thumbnails are DOM cards animated by GSAP.

**Film strip (scene 6)**
- GSAP horizontal pin. Each frame is an HTML `<video>` (muted, inline, looping, ~3–5 s, under ~400 KB, AV1/H.264 fallback) with a poster image. Load videos lazily as they come near the viewport.

**Phone pull-back (scene 10)**
- A low-poly phone-in-hand GLB (Draco-compressed, under ~300 KB). The screen material uses a texture of the finished store. Light it with a baked environment map (no real-time shadows).

**Performance budgets (non-negotiable: we sell speed)**
- The headline and CTA are HTML and **paint before any 3D loads**. Start the canvas after first paint (`requestIdleCallback`).
- Targets: LCP under 2.5 s on mobile, CLS under 0.1, 60 fps desktop and 30+ fps on mid-range phones. Three.js tree-shaken; total JS for the 3D under ~250 KB gzipped.
- Aim for a strong mobile PageSpeed score. If you hit it, it becomes a proof point: "This site scores [X] on mobile PageSpeed." Only publish it if it's true.

## Mobile version (designed, not just shrunk)

| Scene | Desktop | Mobile |
|---|---|---|
| Device tiers | Full effects | Detect GPU tier (e.g. `detect-gpu`). **Low tier:** a pre-rendered video of the hero assembly, no WebGL. **Mid/high tier:** ~80 fragments instead of ~300, no post-processing, pixel ratio capped at 1.5. |
| 1 Assembly | Mouse magnetism | Gentle **device-tilt parallax** (gyroscope; on iOS only after the visitor taps "Enable motion"), otherwise a slow automatic drift. A tap ripples the fragments. |
| 4 Two cursors | Plays on scroll | A **self-playing 6-second loop** in a portrait card, with a replay button. |
| 5 Counter wall | Large wall | A stacked column, numbers tick once in view. |
| 6 Film strip | Horizontal scroll pin | **Native horizontal swipe** with snap points and a "Day 3 of 7" progress bar. No scroll-jacking. |
| 7 Spotlight | Floating arc | A vertical card stack; tap a card to open the live store. |
| 9 Safety systems | Modules power on in sequence | 2×2 grid; each powers on as it enters the viewport. |
| 10 Pull-back | Real-time 3D | A short pre-rendered video or WebP sequence. |

- **Thumb-zone CTA:** a sticky bottom bar on mobile: "Get my free mock-up →".
- Headlines scale with `clamp()`; body text at least 16 px; tap targets at least 44 px.

## Accessibility and fallbacks
- When the visitor's system asks for less motion, swap to a **static, beautifully composed hero image** and simple fades, with all content intact.
- All meaning is carried by HTML text; the canvas is `aria-hidden`. Keyboard users can tab through every CTA. Contrast meets WCAG AA on the glass panels.
- If WebGL fails, fall back to the hero video, then to the static image.

## Honesty rules for the visuals
- Before/after stores and the "assembled" homepage must be **real client work (with permission) or clearly labelled samples**.
- **Counter wall numbers must be real process metrics** from your own system. Leave the section out until you have them.
- The designer's cursor carries a **real name**.

---

# PART 2: THE COPY

### Navigation
**Rapid Studio** · How it works · The designer · Guarantees · Pricing · FAQ · **[Get my free mock-up]**

---

### Scene 1: Hero (Assembly)

**Eyebrow (monospace):** RAPID STUDIO · SHOPIFY STORE REDESIGN

# Senior design. Built in 7 days.

Rapid Studio rebuilds your Shopify store in a week, at a fixed price, with your sales and SEO protected.

**[Get my free homepage mock-up]**  ·  How it works ↓

*See your new homepage before you pay anything.*

---

### Scene 2: Proof strip (Settle)

*Only show what's true. Pick from:*
- Led by **[Designer name]**, senior Shopify designer, **[X] years, [Y] stores designed**
- From the team behind **[N] equity crowdfunding campaigns** *(if true)*
- **[Logos of stores the designer has worked on, with permission]**

---

### Scene 3: The problem (The old way)

## You've outgrown your store.

Your brand has moved on. Your products have got better. Your store hasn't kept up.

But a redesign usually means months of back-and-forth, a quote that keeps growing, and a nervous launch week hoping nothing breaks.

**There's a faster way to get it right.**

---

### Scene 4: Two cursors (the offer)

## Speed of a system. Taste of a senior designer.

*Labels on the cursors:* `RAPID PROCESS` · `[DESIGNER NAME]`

Our proprietary AI-powered process does in hours what usually takes weeks: auditing your store, exploring layouts, testing every device and link.

That leaves **[Designer]** to spend the week on what matters: the design decisions that make your store feel like your brand.

- **7 days** from approval to launch
- **One senior designer** on every page
- **$3,000 fixed**: the price you see is the price you pay
- **Your products, apps, reviews and SEO**, all kept exactly as they are

---

### Scene 5: Counter wall *(publish only with real metrics)*

`LAYOUTS EXPLORED` **[real number]**
`CHECKS RUN` **[real number]**
`DEVICES TESTED` **[real number]**
`DIRECTIONS SHOWN TO YOU` **1**

**We do the exploring. You get the one that's right.**

---

### Scene 6: Film strip (how it works)

## Seven days. Under two hours of your time.

**Day 0 · The preview**
We design your new homepage, free. You see it before you decide anything.

**Day 1 · Store X-ray**
We analyse your store, your reviews and the best stores in your category to find what's holding sales back.

**Day 2 · Your direction**
You approve one clear design direction. No endless rounds.

**Days 3–5 · The build**
[Designer] art-directs every page while our process builds, writes and tests at speed. Watch it come together on a live link.

**Day 6 · Polish**
Final details, checked on every device.

**Day 7 · Launch**
Your new store goes live on a duplicate theme, with one-click rollback if you ever need it.

*Book now, launch when it suits you, including after your busy season.*

---

### Scene 7: The designer (Spotlight)

## Meet the person behind your store.

**[Designer name]**, senior Shopify designer
[2–3 line bio: experience, the kinds of brands they've designed for, what they care about.]

*[Portfolio: 6–10 live stores, each visibly different.]*

Every Rapid Studio store is designed by a person, not a template.

**[Book a 20-minute call with [Designer first name]]**

---

### Scene 8: Store X-ray (Scan)

*Diagnosis tags on the sample store (labelled "Sample"):* `Hero image: slow to load` · `Add-to-cart below the fold` · `Reviews hidden on mobile`

## See what's holding your sales back.

Every free mock-up comes with a Store X-ray: a clear look at your speed, mobile layout, product pages and trust signals, and what we'd change first.

It's yours to keep, whether you work with us or not.

**[Get my free mock-up + X-ray]**

---

### Scene 9: Guarantees (Safety systems)

## Your store is protected at every step.

`● ON-TIME LOCK`
**Live in 7 days, or [$500] off.**
Seven business days from your design approval.

`● PAY-ON-SIGN-OFF`
**Pay 75% only after launch.**
25% when you approve the direction. The rest once your store is live and you're happy.

`● CONVERSION FLOOR`
**Conversion protected for 60 days.**
If your conversion rate dips below where it was, we fix it free or roll you back.

`● SEO SHIELD`
**Rankings protected for 90 days.**
Every URL and redirect kept. If organic traffic drops more than [15]%, we fix it free or roll you back.

*[Full guarantee terms →]*

---

### Pricing (glass panel)

## One price. Everything included.

**$3,000 fixed** · Founding client price *(standard price [$4,500])*

- Homepage, collection pages, product page, cart and mobile
- Store X-ray report
- Safe-Switch launch on a duplicate theme, with one-click rollback
- Before-and-after speed report
- 30 days of fixes after launch
- A short video showing how to edit your new store

*Not included: custom app development. Optional add-ons: product copy and imagery, extra page templates.*

**[Get my free homepage mock-up]**

---

### Founding Client Program

## Founding clients: [5] places.

We're opening Rapid Studio to a small group of founding clients at our founding price.
In return, we ask for permission to share your before-and-after results, and one short reference call with a future client.

**[n] of [5] places left · Founding price held until [date]**

---

### Results *(add only when real)*

## Real stores. Real numbers.

*[2–3 case studies: before/after screenshots · conversion rate before → after · mobile speed · days to launch · short owner quote, all with permission.]*

---

### Who it's for

## Built for brands that are already selling.

**Rapid Studio is for you if:**
- You run an established Shopify store with steady sales
- Your products have outgrown your storefront
- You want it done right, fast, and without risking what already works

**It's not for you if:**
- You're launching a brand-new store
- You need custom app development
- You're looking for a quick theme install

---

### FAQ

**How can it really take 7 days?**
Our proprietary process handles the slow parts (auditing, layout exploration, testing and checks) in hours, not weeks. That gives [Designer] the full week for design. We also keep decisions simple: one direction approval and one final review.

**Is this a template?**
No. Every store is designed by [Designer] around your brand, products and customers. Our process speeds up the work. It doesn't replace the designer.

**Will I lose my SEO or Google rankings?**
We keep every URL and set every redirect, and our SEO Shield covers you for 90 days. If organic traffic drops more than [15]%, we fix it free or roll you back.

**Will my apps and reviews still work?**
Yes. We build on a duplicate of your theme and test your apps before anything goes live. Your products, reviews and data stay exactly where they are.

**What do I need to do?**
About two hours, in total: a 20-minute kickoff, one design approval and one final review. We pull everything else from your live store.

**What if I don't like the design?**
You see a free homepage mock-up first, and you approve the direction before the build starts. You pay the remaining 75% only after launch and your sign-off.

**What happens after launch?**
30 days of fixes and small tweaks, a video showing how to edit your store, and a before-and-after report.

**Can we launch after our busy season?**
Yes. Book now to secure the founding price, and choose a launch date that suits you.

**What's not included?**
Custom app development. Product copy, new imagery and extra templates are available as add-ons.

**Who is behind Rapid Studio?**
[A short line about you, the team and your track record.]

---

### Scene 10: Final CTA (Pull-back)

## See your new store before you decide.

We'll design your new homepage for free and send it to you, with your Store X-ray.

**[Get my free homepage mock-up]**

*Founding price for the first [5] stores.*

**Mock-up form (keep it short):** Store URL · Your name · Email · *(optional)* When would you like to launch?
**Button:** Send me my mock-up
**After submitting:** "Thanks. [Designer] will send your mock-up within [X] business days."

---

### Footer
**Rapid Studio** · RapidStudio.AI
How it works · Guarantees · Pricing · FAQ · Contact · Guarantee terms · Privacy · Terms
© 2027 Rapid Studio

---

### SEO
- **Page title:** Rapid Studio | Shopify Store Redesign in 7 Days, Fixed Price
- **Meta description:** Get a senior-designed Shopify store live in 7 days for a fixed price, with your sales and SEO protected. See your free homepage mock-up first.
- **H1:** Senior design. Built in 7 days.

## Before going live
- [ ] Designer name, photo, bio and portfolio (with permission)
- [ ] Real numbers for the proof strip and counter wall, or remove those sections
- [ ] Guarantee amounts and thresholds confirmed as affordable (`/founder-cfo`), plus full terms written
- [ ] Standard price confirmed as one you'll really charge
- [ ] Founding places, deadline and mock-up delivery time
- [ ] Sample stores used in the 3D scenes labelled "Sample" until real client work is available
