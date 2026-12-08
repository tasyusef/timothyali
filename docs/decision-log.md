# Decision Log

Format per entry: number, date, status, the question, options considered, decision, reasoning, consequences.
Status is one of: Proposed, Accepted, Superseded.

---

## 0001 — How decisions get recorded

- **Date:** 2026-09-08
- **Status:** Accepted (Timothy confirmed 2026-09-08: "this is good")

**Question:** Timothy wants every decision in the rebrand recorded well enough to show the process publicly. What format?

**Options considered:**
1. A single running markdown log in the repo (this file).
2. A Notion/Google Doc outside the repo.
3. Git commit messages only.

**Decision:** Option 1. One markdown log in `docs/`, ADR-style (numbered entries with options, decision, reasoning). Plus `open-questions.md` for undecided items and `context.md` for the starting point.

**Reasoning:** Lives next to the work, is versionable, and can be rendered into a public "process" page or post later without reformatting. Commit messages alone lose the options that were rejected, which is the interesting part to show. An external doc drifts from the code.

**Consequences:** Every meaningful choice (positioning, name, platforms, stack, visual direction) gets an entry before work proceeds on it. Claude asks for the "why" when it is not clear rather than inventing one.

---

## 0002 — What the rebrand is for

- **Date:** 2026-09-08
- **Status:** Accepted

**Question:** Freelance clients, full-time role, or audience? These pull in different directions and the site has to lead with one.

**Options considered:**
1. Full-time job hunt first (the current site's framing: "open to full-time roles").
2. Freelance client acquisition first, full-time as a welcome side effect.
3. Audience/creator play.

**Decision:** Option 2. Primary goal is expanding the freelance client base. A full-time role at a tech or crypto company is a secondary outcome the same portfolio should be able to land. Social media is a means, not the goal: Timothy does not want to be an influencer.

**Reasoning (Timothy's words, paraphrased):** The job market is tough and applications are going nowhere. The current part-time contract ($40/hr, monotonous, no product or brand thinking) pays the bills but is stagnation, and he hates stagnation. Something has to change. Showing process publicly makes the work feel legitimate and counters the "he probably AI-generated all of that" reaction.

**Consequences:** Every brand and site decision gets tested against "does this make a client hire me?" first and "does this make a hiring manager call?" second. Social content is process-driven, not personality-driven.

---

## 0003 — Sequence: brand before site

- **Date:** 2026-09-08
- **Status:** Accepted

**Question:** Rebuild the site first and let the brand emerge, or settle the brand first?

**Decision:** Brand first. Positioning and identity system before any site code.

**Reasoning:** Timothy: the current identity is "just my name in whatever font." The site cannot be designed against a brand that does not exist yet. Claude agrees; the previous site's three competing pitches are a symptom of building the site before the positioning.

**Consequences:** Order of work is positioning statement → voice → identity system (mark, type, color) → site → content cadence. No site work until the identity is signed off.

---

## 0004 — Tech stack for the v2 site

- **Date:** 2026-09-08
- **Status:** Accepted

**Question:** Is the rebuild also a stack change?

**Decision:** SvelteKit stays.

**Reasoning:** Timothy's call. The current stack (SvelteKit 2, Svelte 5, Tailwind v4, Vercel, prerendered) works and he knows it. The rebrand is about positioning and identity, not tooling. Changing stacks would spend effort where there is no problem.

**Consequences:** v2 can reuse infrastructure from `../timothyali` (image pipeline, OG generation, SEO component, mdsvex blog). Design tokens and components get rebuilt to the new identity.

---

## 0005 — How crypto/XRPL work is positioned

- **Date:** 2026-09-08
- **Status:** Accepted

**Question:** About half the portfolio is XRPL ecosystem work (xrp.cafe, First Ledger, PARC, Sonde). Lead with it, keep it as one chapter, or downplay it?

**Options considered:**
1. Lead with it: "crypto designer." Strongest numbers, but narrows to a shrinking audience and can scare off non-crypto clients.
2. Downplay it. Reads as shame, and Timothy is not ashamed of it. Also throws away the best proof.
3. Own it as the proof chapter, not the label.

**Decision:** Option 3. Crypto work is presented as evidence: brands that had to earn trust in the most adversarial, scam-saturated market online, and did (32K members, $5M revenue, $1B volume, Ripple credit). It is not the identity.

**Reasoning:** Timothy's stance: crypto is where he learned a lot, there is a lot of grifting, he is not ashamed, and he still believes it is changing money in a way that has not happened in a long time. The reframe keeps that honesty while making the work legible to a med-spa owner or a startup founder. Timothy confirmed the reframe does not feel like spin.

**Consequences:** Case studies stay. Copy frames them around trust and results rather than around the ecosystem. A crypto company hiring manager still sees deep domain experience.

---

## 0006 — Social platforms

- **Date:** 2026-09-08
- **Status:** Accepted

**Question:** Which platforms, in what order?

**Starting point:** X (@twocakes__, ~1–1.5K followers), Instagram (personal use), LinkedIn (small following).

**Options considered:**
1. New Instagram design account plus X plus LinkedIn from day one.
2. X primary, LinkedIn as distribution, Instagram deferred.
3. LinkedIn primary.

**Decision:** Option 2. X is the primary channel for process content. LinkedIn gets the same content reformatted, because that is where freelance leads and hiring managers are. No new Instagram account until X is running consistently.

**Reasoning:** X is the one platform where design, tech, and crypto audiences overlap, and Timothy already has a base there. Starting a second account from zero while learning to post consistently on the first is a bad trade. LinkedIn is the weakest channel and the most commercially useful one, so it cannot be skipped.

**Consequences:** Content is made once for X and adapted for LinkedIn. Instagram is revisited once X has a cadence (see open questions).

---

## 0007 — Target freelance client

- **Date:** 2026-09-08
- **Status:** Accepted (direction); the specific profile is still open (Q7)

**Question:** Who is the freelance client the brand should be built to attract?

**Decision:** Tech companies. Not local service businesses as the primary target.

**Reasoning:** Timothy wants product and brand thinking in the work, which local-business jobs rarely have. Recent clients (FirstStrike, Jade Aesthetics, First Ledger) were all good engagements with real businesses, but every one came through friendship with the owner.

**Consequences:** This is the most important fact in the log so far: the brand has never had to win a stranger. Everything built here is being built for cold audiences for the first time. "Tech" still needs narrowing (stage, size, product type) before the positioning statement is written.

---

## 0008 — Target client, narrowed

- **Date:** 2026-09-08
- **Status:** Accepted

**Question:** "Tech" was too broad (0007). Which tech companies?

**Decision:** Seed-stage startups and crypto protocols, ideally without an existing design team. Same profile for a full-time role.

**Reasoning (Timothy):** The ideal client or employer gives him control to test and iterate until the result is genuinely great. A team with an established design org means slotting into someone else's system, which is the monotony he is trying to leave.

**Claude's read:** This narrowing changes the positioning problem. In the general market, "designer who does brand, product, motion, and front end" is a crowded generalist claim (see context.md). For a seed-stage team with no designer, one person who can own all of it and ship it to production is the entire offer. The generalism becomes the product when the audience is a team that has nobody. The positioning statement should be written for that reader.

**Risk noted:** Seed-stage startups and crypto protocols are the two client types most likely to pay late, pay in tokens, or run out of money. Terms, deposits, and scope need to be part of the brand's operating rules, not an afterthought. Logged so it gets decided later.

**Consequences:** Portfolio and copy are written for founders, not design managers. Case studies emphasize ownership and shipped outcomes over process polish.

---

## 0009 — Name and persona

- **Date:** 2026-09-08
- **Status:** Accepted (Timothy, 2026-09-08). Sub-question resolved: twocakes stays a handle only, no role in the brand.

**Question:** On X he is "tim" at twocakes__. On the site he is "Timothy Ali" in a formal Swiss grid. Which is the brand?

**Timothy's input:** Goes by tim everywhere. Chose timothyali.com because it felt more professional. Resonates more with "tim" than "Timothy Ali". Describes himself as mellow or nonchalant on the outside, extremely passionate about aesthetics and design on the inside.

**Options considered:**
1. Timothy Ali everywhere. Professional, searchable, but it is a name he does not identify with, and the feed would have to be rebranded toward formality.
2. tim everywhere. Honest, matches the voice, but "tim" alone is ungoogleable and cannot be a domain, an SEO entity, or a LinkedIn name.
3. Split by layer: "tim" is the brand voice and display identity; "Timothy Ali" is the legal/searchable entity (domain, SEO schema, LinkedIn, invoices).

**Recommendation:** Option 3. The brand is tim. The domain, page titles, and structured data stay Timothy Ali so a founder who hears about "tim" can still find him. The site should feel like the X feed, not the other way round: lowercase, direct, a person talking.

**Reasoning:** The "professional" instinct behind timothyali.com produced a site that feels like it belongs to someone else. The target reader (0008) is a founder, who hires a person, not a firm. The mellow-outside, obsessive-inside description is the brand's actual tension and should drive the identity: calm surface, relentless craft underneath.

**Open sub-question:** whether "twocakes" gets any role beyond the X handle. Leaning no: it is a handle, not a name, and the GitHub is under a different one (tasyusef).

**Consequences if accepted:** Site copy is rewritten in first person, lowercase where the voice calls for it. Display name on X stays "tim". Bio gets rewritten to the new positioning. The wordmark question (0003 identity work) starts from "tim", not "Timothy Ali".

---

## 0010 — Positioning statement

- **Date:** 2026-09-08
- **Status:** Accepted (direction). Wording is a draft and will be tuned during identity work.

**Question:** The one sentence a seed-stage founder or crypto protocol reads first.

**Options considered (all written in tim's voice, for a founder reader):**
- A. "tim. designer for teams that don't have one yet. brand, product, front end. shipped."
- B. "i design and build the whole thing. brand to product to code, for early teams that need it done, not handed off."
- C. "founding designer for hire. i've cofounded three products. i'll help build yours."

**Claude recommended:** C with A's tail, on the grounds that the cofounder history is the one thing other freelancers cannot claim.

**Decision:** A. Timothy's pick.

**Reasoning (Timothy):** A sounds more like something he would actually say. More concise, his style. C, in Claude's own words, risked reading as a job application; A reads as a statement.

**Consequences:** The offer leads with who it is for (teams without a designer) and what gets delivered (brand, product, front end, shipped). The cofounder proof moves to the second beat: supporting copy, About page, case studies. It is not dropped.

---

## 0011 — Visual direction for the identity and site

- **Date:** 2026-09-08
- **Status:** Accepted (direction). Specific type, color, and 3D choices are separate future entries.

**Question:** What survives from the current Swiss-modernist site, and where does the new identity go?

**Timothy's brief:**
- Keep Swiss influence in the grid. The grid shows professional foundations.
- Stop defaulting to sans-serifs. Be more expressive with type.
- Break the grid and its rules occasionally.
- Use Three.js so the site does not feel entirely flat.
- The feeling: opening the site should feel like stepping away from the rest of the internet.
- Spend real time on the wordmark, the type system, and the color system.
- Wants a full-viewport landing and/or an intro animation.

**Decision:** Direction accepted as stated. The identity is built in this order, per 0003: wordmark ("tim", per 0009) → type system → color system → grid rules and when they break → 3D concept → site.

**Reasoning:** The grid is the credibility layer for founders (structure, restraint). Expressive type and depth are the personality layer (the "obsessive inside" from 0009). Keeping both is the brand tension made visual. The current site has the first layer only, which is why it reads as generic.

**Consequences:** Type exploration starts with the wordmark, since three letters is a gift for a wordmark and the wordmark will set the type direction. References from Timothy are needed before any type is proposed (Q12).

**Point of disagreement, unresolved:** Claude pushes back on a blocking intro animation. See 0012.

---

## 0012 — Intro animation vs. full-viewport landing

- **Date:** 2026-09-08
- **Status:** Accepted (Timothy agreed 2026-09-08)

**Question:** Timothy wants "a cool intro animation for when you open the site" or a full-viewport landing. Are these the same thing?

**Claude's position:** No, and the distinction matters.
- A **gate**: a loader, curtain, or sequence that plays before the visitor can do anything. Recommended against. The target reader (0008) is a founder skimming ten portfolios. Anything that makes them wait costs the visit. It also undercuts the "designer who ships production work" claim: a site that performs is itself the proof.
- An **entrance**: a full-viewport first screen that is interactive immediately, where the 3D and type animate in while the visitor can already scroll or click. Recommended for. This can deliver the "stepping away from the internet" feeling without the cost.

**Recommendation:** Full-viewport landing with an entrance, never a gate. Rules: content is usable within a second on a normal connection, the 3D loads progressively and degrades on mobile and under prefers-reduced-motion, and nothing ever plays twice for a returning visitor.

**Consequences if accepted:** The 3D concept is designed as a living first screen, not a preroll. Performance budget is set before the 3D work starts.

---

## 0013 — 3D concept seed: Do Androids Dream language, Object shape

- **Date:** 2026-09-08
- **Status:** Accepted, with Claude's concern 1 overruled (see 0014) and concern 3 resolved by 0015

**Timothy's reactions to references (docs/references.md):**
- Likes Hubtown: one hero object, mouse reveal.
- Likes Mat Voyce a lot: type that responds to scroll direction and hover.
- Idea: merge the visual style of his 2023 "Do Androids Dream?" title sequence (yellow and black, flat vector silhouettes, a single chromatic-aberration effect, heavy condensed grotesk, Saul Bass reference) with Three.js and use it to tell his design story on the site.
- Likes Aristide Benoist: the simplicity, and how smooth the movement is.
- Wants the brand nailed before any of this is built.

**Read on the three likes together:** Hubtown (one object), Mat Voyce (type that moves), Aristide (simple, smooth). All three are restrained sites with one idea each. None of them is loud. That is worth holding against the yellow/black instinct below.

**What this implies:** 3D shape is Object with a narrative reveal (Q15), not World. Flat-shaded, unlit materials in Three.js would reproduce the DAD look faithfully and cheaply, and would look like nothing else in the 3D-portfolio genre, which is almost all glossy, lit, gradient work.

**Claude's concerns, to be resolved before this is accepted:**
1. **Palette vs. persona.** 0009 describes the brand as calm on the surface, obsessive underneath. Yellow and black is the loudest two-color combination there is (hazard tape, Wu-Tang, Kill Bill). It is not a calm surface. The DAD *principles* (a two-color world, silhouette, one effect only, restraint) are very tim. The DAD *palette* may be the film's, not his.
2. **One project becoming the whole brand.** If the personal identity is built from a single 2023 piece, the brand reads as "the guy who did the yellow thing." Take the language, not the artifact.
3. **Story vs. gate.** "Tell my design story" as a scroll narrative is a step toward the World shape and toward the gate that 0012 ruled out. It can be done as an entrance (Hubtown-style reveal that unfolds as you move) but the scope has to be watched.

**Recommendation:** Accept the DAD *language* as the seed for the 3D concept and the identity: flat silhouette, two-color discipline, a single signature effect, heavy graphic type. Leave the specific palette open until the color system entry. Shape is Object with reveal.

**Consequences if accepted:** Wordmark and type exploration start from the condensed-grotesk-plus-restraint end of the spectrum rather than from the serif pairings in references.md section B. Mat Voyce's scroll-direction type behavior becomes the reference for how the wordmark and headings move.

---

## 0014 — Palette: yellow and black

- **Date:** 2026-09-08
- **Status:** Accepted. Exact yellow to be tuned in the color-system entry.

**Question:** Is the Do Androids Dream palette the brand, or only its language?

**Claude's position:** Language yes, palette open. Argued that yellow/black is the loudest two-color pairing available and does not match the "calm surface" half of 0009, and that building the identity from one 2023 piece risks the brand becoming that piece.

**Decision (Timothy, overruling):** Yellow and black is the brand. "I like the yellow and black. I think it fits me well. Same with the visual style of the piece." Yellow is primary; the exact hue is still to be adjusted.

**Reasoning (Timothy, when asked):** He disagrees with the premise that yellow/black is loud. Color, type, and movement are the three channels he wants to express himself through; the Swiss influence stays constant in the layout. The site has to be unique, not another flat website. Claude's dissent stands as logged; the decision is his.

**Consequences:** The site is light, not dark. Dark-mode-primary from the old site does not survive. The color system's job is now to find the yellow that reads as tim rather than as hazard tape, and to define how much of any screen is yellow versus black versus white (if white exists at all). The "calm surface" of 0009 has to come from layout, spacing, and motion rather than from color.

---

## 0015 — 3D shape: flat shapes moving through 3D space

- **Date:** 2026-09-08
- **Status:** Accepted

**Question:** World, Object, or Material (Q15)?

**Decision (Timothy):** The same 2D vector shapes and visuals as the DAD video, moving through 3D space with parallax.

**Claude's read:** This is a multiplane camera: flat layers at different depths, a camera that moves. Cheaper than any lit 3D scene, faithful to the source language, and rare in the 3D-portfolio genre. It resolves 0013 concern 3 because parallax is inherently an entrance, not a gate: the scene exists on load and responds to input, nothing has to play first.

**Consequences:** Three.js work is orthographic or near-orthographic, unlit materials, layered planes, camera and parallax driven by scroll and pointer. The chromatic-aberration effect from DAD is the one post-process. Performance budget stays as in 0012.

---

## 0016 — Wordmark approach

- **Date:** 2026-09-08
- **Status:** Accepted

**Decision (Timothy):** A chosen typeface, set with care. Not custom-drawn letterforms.

**Reasoning:** Timothy's call ("probably a chosen typeface"). Claude agrees: three letters set in the right face at the right weight, with the tracking and the yellow field doing the work, is enough. Custom drawing is scope that does not move a founder.

**Consequences:** Type exploration is a typeface search, starting from the heavy condensed grotesk direction of the DAD title. Case (tim vs TIM) and licensing budget are open (Q20, Q21).

---

## 0017 — Sites tim does not want to be compared to

- **Date:** 2026-09-08
- **Status:** Accepted

**Decision (Timothy):** Not Bruno Simon, not Samsy. "Not a big fan of those."

**Consequences:** No drivable worlds, no first-person exploration, no cyberpunk. Confirms 0015's flat-layer direction.

---

## 0018 — Wordmark: "Timothy Ali" in a modern blackletter, on the Swiss grid

- **Date:** 2026-09-08
- **Status:** Accepted (Timothy, 2026-09-08). Layering confirmed: wordmark Timothy Ali, voice tim. Streetwear reading acknowledged and accepted ("I don't mind it"); rationing still applies as the design rule.

**Timothy's direction:** Go back to "Timothy Ali" for the wordmark. Display type is a modern blackletter, set inside the Swiss grid, going directly against the Swiss/Bauhaus line of thought.

**Why this is strong:** Swiss modernism was, historically, the rejection of blackletter (Tschichold's break with Fraktur is the founding story of the whole style). Putting a blackletter on a Swiss grid is not decoration, it is an argument, and it is the "break the rules occasionally" from 0011 made structural. Combined with the flat yellow/black parallax world (0014, 0015) it is a combination Claude has not seen on a designer portfolio.

**Reconciliation with 0009 (tim vs Timothy Ali):** 0009 does not need to be reversed. It already splits the brand into layers: tim is the voice and display identity; Timothy Ali is the entity. A wordmark is an entity mark. So: **the wordmark reads "Timothy Ali", the copy still talks like tim.** What changes is only that the wordmark, not just the domain, carries the full name. The reason is typographic and honest: blackletter needs length and ascenders to sing, and "tim" gives it three letters and nothing to do.

**Claude's concerns:**
1. **Genre drift.** Blackletter plus yellow/black currently reads as streetwear, hip-hop, or metal merch before it reads as product design. That is the same neighborhood as Wu-Tang. A founder should see a designer, not a clothing label. Mitigation: the blackletter is rationed (wordmark, a few display moments), the grotesk does all the working type, and the Swiss layout is visibly disciplined. Timothy should decide with this reading in mind rather than discover it later.
2. **"Modern blackletter" is itself a trend** (2020s streetwear and music revival). The uniqueness comes from the grid and the flat 3D, not from the blackletter alone.
3. **Legibility.** Blackletter is display-only. Headings that carry information stay in the grotesk unless the chosen face is simplified enough to read at a glance.

**Consequences if accepted:** The wordmark type search (0016) moves from condensed grotesk to modern blackletter. Case question (Q20) is answered by the name: mixed case "Timothy Ali". The type system becomes three voices: blackletter display, Swiss grotesk for everything that has to be read, mono for data (the one thing worth keeping from the old system). DAD's condensed grotesk becomes a candidate for the working sans, not the wordmark (Q22 still open).

---

## 0019 — Wordmark shortlist from sheet 01

- **Date:** 2026-09-08
- **Status:** Proposed (shortlist, not a pick)

**Sheet:** `docs/explorations/wordmark-sheet-01.html`, nine Google-hosted blackletters.

**Timothy's shortlist:** 05 UnifrakturCook and 08 Jacquard 24.

**Not chosen:** 01 Grenze Gotisch and 02 Texturina (Claude's leans), 03 Germania One, 04 UnifrakturMaguntia, 06 Pirata One, 07 New Rocker, 09 Almendra Display.

**Claude's read of the pair:** Both are the heaviest, bluntest faces on the sheet. Timothy is choosing mass and graphic flatness over calligraphic refinement, which is consistent with the DAD language (flat silhouette, no gradients) and with the "not another flat website" goal being about depth and conviction, not delicacy. Claude's leans were the "designer, not band" faces; Timothy is not optimizing for that, which is coherent with 0018 (streetwear reading accepted).

**Two things to resolve before either becomes the wordmark:**
1. **Pixel vs vector.** Jacquard 24 is a pixel face. The 3D world (0015) is DAD vector. A pixel wordmark over a vector world is two rendering languages on one screen. It could be the tension that makes the site unique, or it could read as two brands. The PARC pixel lineage (PARC Pixel typeface, Rowboat Racer) makes the pixel choice feel earned rather than borrowed, which counts in its favor.
2. **Quality at wordmark size.** UnifrakturCook is a free digitization of a 1920s face. Curves and joins need checking at 140px+ before it is trusted as the mark. Amador and Fette Fraktur are the round-two faces in the same territory with professional drawing.

**Reasoning (Timothy):** The other seven are not really blackletter, or did not speak to him. 08 Jacquard 24 speaks to his past pixel-art work (NFT era, PARC) and has a techy feel he enjoys. The pixel-over-vector question is not a concern for him.

**Process note:** Claude's two "things to resolve" above (digitization quality, pixel vs vector) were called misplaced effort by Timothy at this stage. He is right: they are execution checks, not direction questions, and belong at build time. Logged so the record shows the correction.

**Next:** Sheet 02, narrowed to the heavy direction: 05 and 08 at multiple sizes, both over a flat DAD-style backdrop, plus Amador and Fette Fraktur if they can be sourced, plus Jacquard 12 as the finer-grid sibling of 08.

---

## 0020 — Wordmark face: Jacquard 24

- **Date:** 2026-09-08
- **Status:** Accepted

**Decision (Timothy):** Jacquard only. UnifrakturCook dropped. One blackletter, not two.

**Reasoning:** Timothy: "I don't think we use both fonts here." Jacquard speaks to his pixel-art past (NFT era, PARC) and has a techy feel he enjoys (0019). One face is simpler and more his than a pairing.

**Consequences:** Wordmark and blackletter display moments are both Jacquard 24, with Jacquard 12 available for small sizes. The working sans and mono are still open (type-system entry). Sheet 02's role mockups are void, see 0021.

---

## 0021 — The landing page is the DAD world, moved through on scroll

- **Date:** 2026-09-08
- **Status:** Accepted. Revises 0015.

**What happened:** Sheet 02 included two nav-and-headline mockups. Timothy: they are the same as the current site, and that is exactly what he does not want. Claude defaulted to the Swiss template (nav row, headline, index list) instead of designing from the world.

**Timothy's concept, stated plainly:** Take the world from the Do Androids Dream video and apply it to the landing page. As you scroll, you move through a cyberpunk silhouette world made from flat shapes. Three.js is there for a reason: to move through the world.

**Revision to 0015:** 0015 described flat layers with parallax. That stands as the rendering method, but the shape is a **world on rails**: a scroll-driven camera path through layered flat silhouettes. It is not free-roam (Bruno Simon, 0017) and it is not a gate (0012): the world is present on load and the visitor drives it with scroll. The page's structure comes from the journey, not from a grid template with a scene behind it.

**Consequences:**
- The Swiss grid moves off the landing page's spine. It governs the inner pages (work, about, writing) and the typography, not the landing composition. To be confirmed (Q28).
- Next deliverable is a storyboard of the scroll journey, not a layout: what is on screen at each beat, what the camera does, what the copy says. DAD's three acts (flat title field → skyline and credits → perspective breaks, road converges, sunrise) are the obvious spine (Q29).
- Layout mockups of the landing are not made again until the storyboard is agreed.


---

## 0022 — Exact DAD video as environment and scroll-story reference

- **Date:** 2026-09-08
- **Status:** Accepted (explicit user instruction)

**Source:** `/Users/twocakes/Desktop/PROJECTS/timothyali/static/videos/DO_ANDROIDS_DREAM_-_Title_Sequence.mp4`

**Decision (Timothy):** “this video is what i want to serve as reference for the site. for the. environment and for the scroll story”

**Context and reasoning:** This identifies the exact source for the DAD world requested in 0021 and confirms that it guides both the environment and narrative progression. Earlier reasoning remains in 0013–0015 and 0021; no additional motivation is inferred from this message.

**Alternatives:** No new alternatives were discussed in this exchange.

**Consequences:** Use the actual film when developing the storyboard. `docs/dad-video-reference.md` records sampled-frame observations separately from proposed site translations. The film includes an inverted skyline/road composition and a radial architectural composition around a yellow disc and human figure; the previous “road/sunrise” summary is incomplete. Exact scene mapping, copy, and inner-page scope remain unresolved. This decision does not approve a shot-for-shot adaptation or a final storyboard.


---

## 0023 — Landing narrative and separation of Work

- **Date:** 2026-09-08
- **Status:** Accepted (Timothy: “agreed”, in response to the proposed structure and story arc)

**Question:** What story should the animated landing tell, and where should projects and case studies live?

**How we arrived here:** Timothy proposed using the animated landing to introduce himself, with work and case studies on separate pages. Codex recommended connecting that introduction to what he brings to a team, and proposed four narrative beats. Timothy agreed.

**Decision:**
- Main structure: Home / Work / Contact. Work has a dedicated project index and individual case studies. Contact is a destination; its exact implementation is undecided.
- The landing introduces tim, his values, the way he works, and his credibility, ending in invitations to explore Work or make contact.
- Four beats: meet tim → what he cares about → how he works and why to believe him → where to go next.
- Intended emotional progression: curiosity → connection → confidence → a next step.
- Work is accessible immediately through navigation; finishing the scroll story is not required to reach it.
- Brief proof such as product names or links can support the landing story. Detailed project presentations live on Work. Which proof to include is still open.
- A separate About page is optional; the landing already supplies the essential introduction.

**Reasoning presented with the proposal:** The visitor should understand tim's taste, what he can own for a team, and why they should look at his work. Separating detailed case studies gives the introduction a focused narrative while letting someone evaluating the portfolio reach evidence directly. This is the rationale Timothy agreed to; no additional personal motivation is inferred.

**Options considered:** A landing introduction with separate project presentations, plus an optional longer About page. Light proof on the landing was proposed to establish credibility. No other site architectures were evaluated in detail.

**Consequences:** Develop writing and storyboard from this accepted arc. The example copy in the conversation remains draft wording, not final approved text. Exact film-to-story mapping, camera path, selected proof, and inner-page visual treatment remain open. See `docs/landing-story.md`. Q28's page-role question is settled; its inner-page treatment question remains open. Q29 now concerns spatial mapping rather than the narrative's purpose.


---

## 0024 — Landing copy v1 accepted

- **Date:** 2026-09-08
- **Status:** Accepted (Timothy: “yeah this sounds really good tbh”)

**Question:** Does the first full landing-copy draft sound like tim and express the accepted four-beat narrative?

**Decision:** Use the main narrative and the two action labels in `docs/landing-copy-v1.md` as the accepted landing copy. Preserve its first-person, lowercase voice. The optional founder credit remains an optional supporting element; its inclusion and presentation are still open.

**Reasoning and provenance:** Timothy responded positively when asked whether the draft sounded like him or was too composed: “yeah this sounds really good tbh”. This establishes approval of the copy and voice. He did not provide a more detailed rationale; the editorial reasoning in the copy document remains Codex's explanation, not an attributed user motive.

**Options considered:** The earlier illustrative wording in the narrative proposal and this first complete draft. Draft 01 replaces the abstract “details you feel before you notice” line with “i get pretty invested in the things i make” and explicitly includes motion in his range. No second full draft was requested.

**Consequences:** Use the accepted text when developing the spatial storyboard. Line breaks and distribution across scenes can be explored without silently rewriting the wording. The storyboard, camera movement, and optional founder credit are not settled by this copy approval.


---

## 0025 — Scroll storyboard 01

- **Date:** 2026-09-08
- **Status:** Proposed — revision requested; see 0026 and storyboard 02

**Question:** How should the accepted landing copy move through the supplied DAD world?

**Proposal:** Six connected shots across four narrative beats: arrival → skyline → inside the city → road beneath the inverted skyline → radial opening → expanded clearing with invitation. Camera approaches the same architecture, passes between its layers, follows the road, and tilts upward before settling at the destination. Read `docs/storyboards/storyboard-01.md` and its companion image.

**Reasoning (Codex):** Moving from a distant view to a position inside the city gives the environment a meaningful spatial progression. Splitting the values and experience beats gives each passage reading room. The film's road composition accommodates the longest passage. Expanding its radial opening gives the closing invitation a stable destination.

**Choices made for this proposal:** Use architectural occlusion to enter the inverted skyline without a full camera roll; keep narrative text level; end in an open yellow space rather than carrying over the film's blackout; omit the film's figure and the optional company credit from this first illustrated version. These remain reviewable choices, not accepted exclusions.

**Consequences if accepted:** Develop the camera path and a motion study around these shots, preserving copy accepted in 0024. This board does not finalize the working sans, exact yellow, wordmark setting, navigation design, scroll length, or inner-page visuals. The generated image's lettering is a placement guide.


---

## 0026 — Grid, perspective, display weight, and selective blackletter

- **Date:** 2026-09-08
- **Status:** Accepted direction (explicit user feedback); exact revision remains proposed

**Timothy's feedback:** Wants text somewhat tied to a grid, matching the scene's perspective so it feels less flat; wants heavier display type; it need not all be lowercase; wants blackletter selectively, possibly emphasizing particular words. He also questioned whether some passages felt wordy.

**Decision:** Keep deliberate typographic alignment while allowing narrative text to share scene perspective. Pursue heavier display typography, flexible casing, and selective Jacquard blackletter emphasis. The personal voice does not require uniformly lowercase visual presentation. Revise the board and explore tightening the copy.

**Reasoning (Timothy):** The first board felt too flat. He wanted the text's grid, perspective, weight, and blackletter use to contribute to the design. His wordiness concern motivates an edit proposal, not a presumption that every passage must be shortened.

**Revisions to earlier records:** This direction supersedes 0025's proposed screen-level-text rule and relaxes 0024's uniformly lowercase presentation. It does not by itself replace the accepted wording in 0024, select a specific heavy sans, or approve every scene from storyboard 01.

**Response for review:** `docs/storyboards/storyboard-02.md` and image; `docs/landing-copy-v2.md`. Codex proposes local text grids projected with architectural planes, Jacquard emphasis on “invested” and “building”, and shorter middle passages. These specific choices await Timothy's feedback. Previous versions are preserved.


---

## 0027 — Megacity, distinct scenes, and positional continuity

- **Date:** 2026-09-08
- **Status:** Accepted requirements; storyboard 03's specific solutions remain proposed

**Timothy's requests:** Make scenes 2 and 3 more distinct in layout, suggesting two different billboards in a cyberpunk Times Square-style scene. Make 5 and 6 more distinct. The city should be large, futuristic, Blade Runner/cyberpunk, and somewhat dystopian. Also work out the transitions and how the scenes relate positionally.

**Decision:** Revise the environment toward a dense futuristic megacity, differentiate the compositions of the two scene pairs, and plan the camera's route and transitions as part of the storyboard. Preserve the yellow/black world, grid/perspective typography, heavy display direction, and selective Jacquard use.

**Reasoning:** The user identified repeated layouts in 02/03 and 05/06 and requested a stronger city character. The follow-up explicitly requires spatial relationships and transitions. No additional personal motivation is inferred.

**Proposed response:** Storyboard 03 tests a wide gantry billboard over a junction, followed by a portrait sign around the corner in a canyon; an enclosed upward view beneath a megastructure, followed by a rooftop panorama. A plan/elevation diagram connects all six scenes through an approach, descent, street turn, transit ramp, understructure, and exterior rise to the overlook. The suspended megastructure provides the physical interpretation of the source's inverted skyline.

**Alternatives and history:** Storyboard 02's two large face-mounted text treatments and two radial yellow-sky endings remain preserved. Storyboard 03's final rooftop view replaces the circular opening as the proposed destination. User approval of the exact billboard arrangements, ending, camera route, or reduced copy is not inferred.

**Consequences:** Read `docs/storyboards/storyboard-03.md`, `storyboard-03.png`, and `storyboard-route-03.svg` together. Six key views now have explicit relative locations and five proposed transitions. A later motion study should demonstrate continuity with shared geometry. Generated architecture detail and illustrative type are not a final production specification.

---

## 0028 — Build v1 with a simplified editable vector environment

- **Date:** 2026-09-08
- **Status:** Accepted (explicit implementation request)

**Timothy's instruction:** “lets build out this v1” with an environment simplified from the generated boards, closer to the original source's vector illustration style, ideally made from SVGs or another editable vector format.

**Decision:** Begin the working SvelteKit implementation using the latest storyboard and connected route as the starting point. Author the city as editable vector assets. Preserve the futuristic, slightly dystopian scale and the differentiated billboard/ending compositions, while reducing visual detail to deliberate silhouettes and flat shapes.

**Reasoning (Timothy):** Wants the same style and vibe with more of the original video's vector illustration character, and wants to be able to tweak the artwork easily.

**Implementation interpretation (Codex):** Use SVG source silhouettes loaded into unlit Three.js geometry, plus live type on scene-aligned planes. Keep the path, placement, palette, and copy in editable source files. Use the shorter copy shown in the latest storyboard as the working v1 copy, preserving the previous accepted copy for comparison. The build request authorizes a reviewable implementation; it does not make every exact font, path coordinate, or wording irreversible.

**Consequences:** Generated storyboard PNGs are reference only and are not runtime city assets. No photoreal surfaces, dense window grids, or crowds are required. Preserve the original website; v1 lives in timothyali2. Work and Contact remain reachable throughout. A static readable story supports reduced motion and unavailable WebGL. The new font choice used to implement the heavy display direction remains an implementation candidate for review.

---

## 0029 — Blackletter opening headline

- **Date:** 2026-09-08
- **Status:** Accepted (explicit change request)

**Timothy's instruction:** Make “i'm tim” blackletter.

**Decision:** Apply the existing Jacquard 24 face to the entire opening headline, in both the animated scene and the readable fallback.

---

## 0030 — Clearer city silhouettes and stronger travel through the city

- **Date:** 2026-09-08
- **Status:** Accepted revision requirements (explicit user feedback); revised implementation in progress

**Timothy's feedback:** The city feels noisy, with scene 02's overlapping black shapes called out as an example. He wants the journey to feel more like traveling through a city, and wants futuristic skyscraper shapes and diagonals rather than an environment dominated by black rectangles.

**Additional feedback:** “the road also just ends and gets cut off.”

**Follow-up on the angular revision:** “Yeah those new ones go too far. We need somewhere in the middle.”

**Middle-ground direction — subsequently superseded:** Bring the silhouettes back toward the original buildings, using the new futuristic forms more sparingly. A working revision combined mostly straight-sided, stepped buildings and flat crowns with a few restrained chamfers or diagonal accents. Timothy's following image-specific approval supersedes this request.

**Latest approval:** Timothy supplied the two-column `silhouette-revised.png` comparison and said, “Oh actually these are good”. The approved shapes are the right-column structural correction shown in that image: vertical shafts with angular crowns, a broad notched slab, a split spire, the skyline with mostly diagonal crowns, and rectangular hanging buildings with slanted ends. This identifies the version before the middle-ground edit, not the earlier tapered/crystal-like pass or original v1 silhouettes.

**Result:** Restore those exact five approved SVGs from the saved pre-middle-ground snapshot. Preserve the skyline's 3600×300 viewBox and three repeated districts. This approval settles the illustrated silhouette set; city placement, road continuity, and the camera journey still require implementation and review under the original requirements above.

**Further request — mix both sets:** “But I still want some of the originals in there too. I think we can have more variety”. Timothy wants the approved right-column structural correction and some of the original left-column building profiles together. The new shapes remain approved; this supersedes an interpretation that the environment should use the new set exclusively.

**Working implementation response:** Retain the approved new assets, add the three original tower silhouettes and original skyline as separate classic variants, and mix those variants among existing placements. This is an implementation approach to the requested variety, not approval of a particular ratio or placement pattern. Preserve the requirement to reduce visual noise rather than treating variety as a request for greater density.

**Decision:** Revise the city composition and silhouettes to reduce visual noise, strengthen the impression of moving through the city, and give the architecture more distinctive futuristic skyscraper forms and diagonal geometry. Make the road read as continuous through the journey rather than ending in a visible cutoff. Preserve the simplified, editable vector illustration direction established in 0028.

**Reasoning and provenance:** Timothy identified the current city's noise, rectangular appearance, and abruptly ending road, and requested a stronger experience of travel through it. His later image-specific approval and request to mix both sets are recorded above. Exact density, variant ratio, camera route, and final composition remain open to review.

**Consequences:** Review the transitions between the reading stops alongside the stops themselves, especially the approach to and movement through scene 02. Keep the current narrative and typography direction, including 0029's blackletter opening, while revising the environment. Record specific implementation choices as working revisions rather than new accepted brand decisions. Earlier validation describes the previous version; check the revised world after changes stabilize.

---

## 0031 — Lowercase opening headline

- **Date:** 2026-09-08
- **Status:** Accepted (explicit change request)

**Timothy's instruction:** Make “i'm tim” lowercase.

**Decision:** Use “i’m tim.” in both the animated opening and readable fallback, retaining Jacquard 24 blackletter.

---

## 0032 — Restore storyboard 03 compositions, atmospheric depth, and angular roads

- **Date:** 2026-09-08
- **Status:** Accepted correction requirements; the resulting implementation was subsequently rejected visually in 0033 despite passing behavioral checks

**Timothy's feedback:** The current result looks broken, and the distant buildings do not look right. Return to the compositions and haze of storyboard 03. Roads should use straight lines and angles rather than curves. He also suggested yellow sky and ground with black buildings and roads.

**Decision:** Rework the city around storyboard 03's six compositions and visible separation between foreground, intermediate structures, and distant haze. Keep the editable, simplified vector rendering and the requested mix of original and approved newer silhouettes. Replace the visibly curved street with deliberate straight segments and angular junctions while preserving road continuity. The lowercase Jacquard opening and the landing narrative remain unchanged.

**Working visual trial:** Test yellow sky and ground with black buildings and roads. This is a response to Timothy's suggestion for the revision, not final approval of a permanent palette treatment or every resulting composition.

**Implementation interpretation:** Use a distinct destination megastructure as the large anchor in the opening and reconnect it to the later scenes. Recover the wide junction, narrow canyon, straight transit-road perspective beneath an overhang, enclosed upward view, and open rooftop panorama as compositionally distinct views along the same route. The new anchor is additional artwork; it does not replace the approved building-profile mix. Exact asset geometry and placement remain reviewable implementation choices.

**Reasoning and provenance:** Timothy rejected the current appearance and explicitly referred back to the storyboard's compositions, haze, and angular road treatment. The prior 149 passing browser checks establish behavior in that version; they do not constitute visual approval or proof that the storyboard was reproduced.

---

## 0033 — Match the storyboard keyframes through continued visual iteration

- **Date:** 2026-09-08
- **Status:** Accepted correction request; hybrid pass 3 implemented and technically verified; visual review remains open

**Timothy's feedback:** The result still does not match storyboard 03. The shapes feel rough, the monolithic/brutalist architectural mass is missing, the road appears to float on sticks, waterways are missing, and the approach into the canyon does not read. Continue iterating until the actual storyboard perspectives and keyframe compositions are achieved. He suggested using actual 3D geometry alongside SVGs.

**Decision:** Treat the six storyboard keyframes, their perspective, spatial enclosure, and connecting approaches as the visual targets. Revise architectural mass, road support/integration, waterways, and the canyon approach as part of that work. Preserve the simplified graphic identity and the established narrative while continuing implementation and direct visual comparison.

**Working implementation choice:** Use a hybrid scene: actual 3D geometry for major architectural masses and infrastructure, alongside editable SVG silhouettes where they remain useful. This is an implementation response to Timothy's suggestion, not a new brand approval or permission to treat the generated storyboard's surface detail as a final asset specification. Exact geometry and the resulting images remain reviewable.

**Reasoning and provenance:** Timothy explicitly rejected the latest appearance after its technical checks passed. The previous 149 browser checks, navigation checks, and canopy checks remain evidence of prior behavior only. They do not demonstrate that the intended storyboard composition, architectural character, or sense of movement was achieved.

**Consequences:** Compare each rebuilt view directly against its corresponding storyboard panel at a matching aspect ratio, and review the approach/departure between keyframes. Keep the prior versions and their approvals/rejections in the record. Continue the authorized correction; the next review should show concrete revised compositions rather than rely on test counts as evidence of visual completion.


**Working implementation record — hybrid pass 3:** Three successive geometry and camera revisions have replaced the thin major cutouts with solid stepped building masses, deep facade returns, occupied plinths, extruded SVG landmarks, a continuous angular viaduct with broad supports, and two longitudinal canals plus a cross canal. The camera establishes the approach through a sustained canyon before moving beneath the hanging complex, looking upward at an oblique bridge face, and reaching an open rooftop with a receding parapet and water corridor. The junction billboard and frame share a 0.95-radian yaw; the experience bridge/text use 0.5 radians; the rooftop uses −0.4 radians. These are implementation settings, not new accepted design requirements.

**Current review evidence:** The six live built frames were captured at their corresponding storyboard panel aspect ratios and paired directly with those reference crops. Root visual review found the perspective direction materially improved after these passes. Timothy has not yet approved the resulting implementation; matching the actual keyframe perspective and the movement between keyframes remains the governing objective. Hybrid pass 3 passed 149/149 browser checks and 7/7 focused navigation checks before the final bounded ground-contact and portrait-overlook adjustments; sixteen desktop travel captures completed without browser errors. The final changes passed targeted checks at the 320px endpoint (7/7), 390px approach at progress .94 (7/7), and 390px endpoint (7/7), plus a clean code check and production build. Independent geometry audits found no camera intersections, including the final portrait rise, and the road-tail exposure candidates were occluded. The final road-end audit sampled 4,001 positions from progress .89 to 1: visible endpoints remained at depth 1,951 or greater, beyond the fog end at 1,650. Implementation verification is complete for this handoff; Timothy’s visual judgment remains open.

**Working palette update:** Olive ground and brighter canal surfaces now distinguish water from land beneath the yellow sky and ink/olive architecture. This revises the earlier yellow-ground trial to support the requested spatial reading; it is not final brand approval. The source remains editable through TypeScript geometry/camera definitions and retained SVG profiles. The generated storyboard remains a reference, never a runtime background.


**Final bounded corrections:** The lowest solid tower body now meets `GROUND_Y` without changing its top height. The portrait scene 06 camera and invitation rise together by up to 26 units with a smoothstep blend, revealing more city beyond the near deck. These are working framing and geometry corrections; the desktop reference composition remains unchanged. Current source and review images are packaged as a hybrid environment-source extract, with technical verification distinguished from Timothy’s still-open visual review.


---

## 0034 — Refine the structures, replace the inverted scene, and lowercase the tall sign

- **Date:** 2026-09-08
- **Status:** Accepted correction requirements; resulting implementation remains open to visual review

**Timothy’s feedback:** The city visibly ends and needs geometric distant terrain. Rails appear detached; the tall billboard needs blackletter; the upside-down city and road-stretched lettering should be reworked; the bridge surroundings are boxy with stray bars; and the last terrace feels cheap during the approach. Perspective remains essential.

**Clarification:** Timothy confirmed that the intended blackletter billboard is the tall LOOK / MOVE / WORK sign. After seeing uppercase Jacquard, he explicitly requested lowercase. Its three words now read “look.”, “move.”, and “work.”, retaining the uppercase HOW THEY labels and rules.

**Working implementation:** Faceted terrain closes the sides of the city basin; a vertical oblique civic facade replaces the inverted complex and stretched road lettering; two angular abutments carry the inhabited bridge; and a grounded waterfront building carries a deep roof terrace with solid parapets. The camera passes under the bridge before rising. Detached roof antennas now follow actual roof heights. The final headline begins appearing later in the ascent. These are reviewable implementation choices responding to the request, not additional brand approvals.

**Collaboration instruction:** Timothy explicitly said “no orchestration skill.” Delegated work was stopped; subsequent implementation and review were done directly. Preserve this preference for continuation.

**Validation:** The geometry revision passed `pnpm check` (zero errors/warnings), the production build, 125 browser checks covering desktop, 390px/320px and fallback modes, and seven navigation/remount/reverse-scroll checks. Sixteen desktop and sixteen mobile travel positions were captured without browser errors before the final antenna and headline-entry corrections; a targeted desktop .96 capture verified the corrected headline entry. An instrumented browser audit sampled 1,001 actual rendered camera positions per desktop/mobile viewport against candidate solid geometry, using local boxes and ray-intersection parity for extrusions; no camera-center intersections were found. This is a sampled clearance check, not a continuous-volume proof. The final lowercase text edit was confirmed in the live DOM with Jacquard 24. Technical checks support behavior, not visual acceptance.


---

## 0035 — Give the experience bridge context, windows, and blackletter

- **Date:** 2026-09-08
- **Status:** Accepted correction request; implementation remains open to visual review

**Timothy’s feedback:** Scene 05 still feels boring and disconnected from the surrounding city. Its walls read as black rectangles, with no scattered windows or blackletter.

**Working revision:** Correction 0035 refines scene 05 after Timothy said it still lacked context, scattered windows, and blackletter. The bridge now includes windowed side sections and visible angled supports; nearby front and side facades carry irregular clusters of recessed, lit windows. A farther tower adds another depth layer. The camera stops farther back with a wider desktop lens and a lower look target so the turning road and bridge underside are visible. “products.” and “theirs.” now use lowercase Jacquard, with the same narrative and aligned rules. This is an implementation response for review, not visual approval.

**Verification:** Code check and production build passed. Desktop and 390px scene-05 captures passed seven structural checks each, as did the desktop final overlook. The rendered-camera audit sampled 1,001 points at each of desktop and mobile sizes and found no camera-center intersections with candidate solid geometry. The new wider scene-05 lens is local to its reading neighborhood. Earlier 125-check runs belong to 0034; they are not claimed as a new full-suite run for this correction.


---

## 0036 — Connect the bridge cleanly and open the road corridor

- **Date:** 2026-09-08
- **Status:** Accepted correction request; implementation remains reviewable

**Timothy’s feedback:** Refine the bridge’s connection to the buildings, show the city beyond through the underneath opening, and correct the road’s strange ending.

**Implementation:** Correction 0036 refines the bridge-to-tower connections and opens the underpass. The bridge ends sit in recessed collars on short bearing seats; the long hanging braces are removed. Tower bases are set outside the road corridor. The obstructing nearby lot is removed, the setback landmark is relocated, and the terrace is carried by side wings around an open arcade. The road continues straight beneath it before turning farther out in the city. Distant district towers now respect a reserved road corridor, and the narrow landmark previously intersecting the bend is moved aside. The city behind the bridge is visible through the opening. This is a working implementation responding to Timothy’s correction, not visual approval.

**Cause found:** The road mesh already continued, but the next building lot, setback tower, terrace body, and right tower base blocked the view and intersected parts of its width. Checking only camera clearance did not catch the road-width problem. The revised street and architecture now share a clear corridor.

**Verification:** Six approach/lockup/exit/overlook positions were captured at desktop and 390px with no browser errors. The code check and production build passed. An actual rendered-camera check found no camera-center intersections at 1,001 sampled positions per viewport. A separate road-width probe caught a narrow distant landmark on the new bend; it was relocated before the final probe. These geometric samples and visual captures support implementation checks, not a claim of visual acceptance.

**Final checks:** All 3,378 road probes (center and two lane offsets) found no solid intersections after moving the landmark. Seven navigation/remount/reverse-scroll checks passed.


---

## 0037 — Blackletter and scattered windows for the civic lockup

- **Date:** 2026-09-08
- **Status:** Accepted correction request; implementation for review

**Timothy’s request:** Add blackletter and probably scattered windows to scene 04, “From the first idea to something people use.”

**Working implementation:** Scene 04 now emphasizes “people use.” in lowercase Jacquard. Scattered window clusters occupy the civic building above and below the lettering bay and along its side return, with matching windows on the neighboring tower. The windows follow the actual building planes; the central typography area remains clear. This follows Timothy’s explicit request for blackletter and scattered windows in the civic lockup.

**Verification:** Code check and production build passed. Targeted desktop and 390px captures each passed seven structural checks; both images were visually reviewed for typography and window placement.


---

## 0038 — Narrow the road to support the monumental city scale

- **Date:** 2026-09-08
- **Status:** Accepted correction request; scale proportions remain reviewable

**Timothy’s feedback:** Given the intended scale of the city and buildings, the road feels too wide, or the buildings feel too small.

**Working implementation:** Correction 0038 responds to Timothy’s concern that the road is too wide for the intended monumental city scale. The main road is reduced from 42 to 18 world units (about 57% narrower); its depth changes from 8 to 3.5, with finer markings, lower/slimmer barriers, and proportionate piers and footings. The cross viaduct is narrower too. A shared `ROAD_HALF_WIDTH` controls geometry and the distant district’s clearance. One additional camera key follows the narrower bend precisely. The tower and type dimensions remain the same in this scale trial.

**Verification:** Code check and production build passed. All six desktop lockups were captured and reviewed. A road-width audit sampled 3,378 center/lane-offset positions without solid intersections; the rendered-camera audit sampled 1,001 positions per desktop/mobile viewport without camera-center intersections. The road footprint, surface markings, barriers and supports were changed together rather than only reducing the lane paint.

**Mobile travel check:** Sixteen positions across the full 390px journey completed without browser errors. The bridge lockup was visually reviewed at that width; the desktop before/after uses the same camera and tower dimensions.


---

## 0039 — Refine the active city models across the full journey

- **Date:** 2026-09-08
- **Status:** Accepted refinement request; implementation remains open to visual review

**Timothy’s request:** Go through all the models and loop through refinement until the environment feels polished. This continues the scale, structure, windows, blackletter, and perspective corrections. Work is direct, respecting his instruction not to use the orchestration skill.

**Working implementation:** Four extruded district profiles replace the repeated block stacks. Sparse window recesses and lit panes articulate the faces, upper portions, and selected rear/side views. SVG landmark outlines stay intact while gaining bounded façade accents. Canal coping and fine water marks, tapered road piers, billboard frame/base connections, canyon window bays, and terrace arcade/deck/soffit details carry the finish through the environment. Small district and landmark accents are batched by color; the primary structural solids stay individually editable.

**Review loop:** Refinement 0039 completed three visual iterations: a city-wide profile/detail pass, a correction for blank upper and return faces revealed by the overlook, and a terrace-edge/soffit pass after travel review. The final review checked the six reading compositions and the intervening route at desktop and mobile sizes. The narrower angular road and current perspective route are retained. This records implementation work and observed issues, not a claim that Timothy has approved the result.

**Verification:** Code checking finished with zero errors or warnings, and the production build passed (with the existing chunk-size advisory). During this pass, 125 browser checks passed across desktop, 390px, 320px, reduced-motion and unavailable-JS/WebGL modes. After the final terrace detail adjustment, all six desktop lockups and sixteen travel positions per desktop/mobile viewport were recaptured without browser errors; seven navigation/remount/reverse-scroll checks passed. The final geometry audit sampled 1,001 camera positions per desktop/mobile viewport without camera-center intersections. A road-width audit sampled 3,378 center/lane-offset positions without solid intersections. These are sampled implementation checks, not continuous-volume proofs or visual acceptance. Decorative instanced windows are excluded from the structural-solid audit.


---

## 0040 — Make the bridge-to-overlook transition continuous

- **Date:** 2026-09-08
- **Status:** Accepted correction request; revised motion for review

**Timothy’s feedback:** The movement path between the second-to-last lockup and the final lockup feels awkward.

**Cause found:** Straight position segments changed direction sharply at the turn and at the start of the rise. Intermediate look targets pitched the camera up toward the terrace edge, while lens and portrait-height adjustments followed separate schedules.

**Working revision:** Correction 0040 revises the bridge-to-overlook movement after Timothy described its path as awkward. From scene 05, the camera follows a continuous, distance-sampled crane path through the opening and forward over the terrace. It stays farther from the right tower and arrives 56 units deeper into the city. The viewing direction levels gradually toward the skyline, and the desktop lens and portrait lift follow the same travel phase. The invitation moves by the same depth offset to retain its reading scale; final links and the completion label appear at progress .97. This is an implementation response for review, not Timothy’s visual approval.

**Review loop:** The first continuous-path revision still passed too near the right tower in the portrait capture. The second pass moved the clearance points left into the opening and extended the approach over the terrace, replacing the near-stationary rise with forward travel. Geometry and the road centerline were not changed.

**Verification:** The code check passed with zero errors/warnings; the production build passed with the existing chunk-size advisory. Eleven transition positions were captured and reviewed at desktop and 390px without browser errors. All six desktop lockups were recaptured. Seven navigation/remount/reverse-scroll checks and seven targeted 320px endpoint checks passed. The camera audit evaluated 1,001 positions at desktop and mobile sizes against structural solids with no camera-center intersections. During this audit, GPU/CSS draw submission is suppressed while the actual camera-update function runs; this avoids queuing thousands of unnecessary frames. This is a sampled clearance check, not a continuous-volume guarantee. The earlier 125-check suite belongs to 0039 and was not rerun for this route correction.


---

## 0041 — Finish the opening foreground and clear the navigation

- **Date:** 2026-09-08
- **Status:** Accepted correction request; implementation for review

**Timothy’s feedback:** The bottom half of the first lockup looks grey, empty, and unfinished. The introduction sits too close to “Timothy Ali” in the fixed navigation.

**Working implementation:** Correction 0041 refines the opening foreground and separates the introduction from the fixed wordmark. A low angular quay hall and a basin connected to the eastern canal give the lower view waterfront structure; the cross viaduct reaches the far quay. Ground and water shift toward warmer yellows. The large ground surface is subdivided so it no longer visually covers nearby water. The opening type is modestly smaller and its initial world-space position adapts to the viewport, leaving a clear navigation gap and preventing left-edge clipping on taller desktop windows. It stays anchored in the city during scroll. This implements Timothy’s requested correction; it is not visual approval.

**Review findings:** Moving the text alone revealed an existing left-edge clipping issue at taller desktop aspect ratios. Its opening placement now adapts to screen size. The initial basin still looked like ground; a ray/pixel comparison showed that the ground was visually covering the nearer water. Replacing the huge ground surface with a subdivided plane corrected the observed rendering problem. No depth-test bypass is used.

**Verification:** Code checking passed with zero errors/warnings and the production build passed with the existing chunk-size advisory. The opening text fits at 1600×900, 1440×1000, 1280×720, 1024×768, 768×1024, and 390×844; measured text bounds leave at least 28px below the wordmark. All six desktop lockups were recaptured and reviewed, including the effect of the shared ground/water colors. Seven navigation/remount/reverse-scroll checks passed, and the camera audit sampled 1,001 positions per desktop/mobile viewport without camera-center intersections. Earlier targeted arrival captures passed seven structural checks each at desktop and mobile. The ground/water correction was additionally checked using a ray hit and the corresponding rendered pixel before and after subdivision. These checks do not imply Timothy’s visual acceptance.


---

## 0042 — A type-focused reduced-motion edition

- **Date:** 2026-09-08
- **Status:** Requested refinement, implemented for visual review

**Latest direction:** Timothy requested a reduced-motion refinement, considered matching the animated views, then authorized the more composed still version. After reviewing the illustrated version, he said it looked weird and asked for this version to be more type-focused. That latest instruction governs the implementation.

**Working revision:** The reduced-motion/no-JavaScript edition now has six typographic chapters: a large lowercase introduction, an oversized “invested,” three ruled look/move/work lines, an offset idea-to-use statement, staggered founder/team statements, and a large final invitation. Jacquard carries lowercase emphasis; Anton carries supporting display copy. Yellow and black sections alternate. Large city illustrations are removed from the active implementation.

**Behavior:** Reduced mode imports no Three.js and has no animated camera. The narrative remains readable without JavaScript. Chapter navigation works in both modes. Switching modes and automatic OS preference changes preserve the current chapter; stored explicit choices take precedence. The motion button has an action label rather than a contradictory pressed state.

**Scope:** src/routes/+page.svelte contains the implementation. The animated geometry and route are unchanged. Earlier illustration and screenshot studies remain in the import workspace only. The Tyrell pyramid is still staged separately and has not been applied.

**Verification:** Svelte check passed with zero errors/warnings and the production build passed with the existing chunk-size advisory. Twelve behavioral checks cover reduced preference, no Three.js import, chapter navigation, mode changes, persisted preference, live OS changes, keyboard Work navigation, Contact navigation, and no-JavaScript content/text fit at 320px, 390px, and 800px. Six chapters were captured at 1600px, 390px, and 320px, with no browser errors or page-width overflow. These checks support implementation; Timothy has not visually approved the result.


---

## 0043 — Save the city version before alternate-version work

- **Date:** 2026-09-08
- **Status:** Requested and completed

Timothy asked to save the entire website, including Three.js, in a folder before building an alternate version. An independent 135 MB snapshot was created at `/Users/twocakes/Desktop/PROJECTS/timothyali2-city-v1-2026-09-08`. It includes source through 0042, static assets, docs, lockfile, installed dependencies, production build, and separate staged pyramid/reduced-motion review artifacts. No dependencies symlink outside the snapshot. Fifty-eight source files were hash-verified against the working folder. The saved copy passed Svelte checking with zero errors/warnings and a production build.

The existing `timothyali2` folder remains the working copy; the alternate design direction has not yet been specified. Preserve the saved city folder.


---

## 0044 — Replace the city with a programmatic, typographic direction

- **Date:** 2026-09-08
- **Status:** Direction explicitly requested; first implementation awaiting visual review

**Timothy’s direction:** Keep the color, pixel blackletter, name, tone, and identity. Everything else can go. The alternate should feel programmatic, pixelated, and use kinetic type; no 3D shapes. He wants a shared pixel grid, Swiss influence, and potentially pixel/ASCII art with a terminal, retro-futurist, somewhat dystopian/cyberpunk atmosphere conveyed by type and layout.

**Preserved:** The yellow/black palette, Timothy Ali wordmark, lowercase Jacquard emphasis, established positioning, first-person voice, factual project content and existing case-study destinations.

**Implementation choices, not separately approved decisions:** An 8px spacing basis and modular SVG mark, system monospaced supporting type, numbered navigation/index rows, hard rules, restrained ASCII iteration diagram, and finite stepped type reveals. Home, Work and Contact now share the visual system. Main project rows link to the corresponding anchor on Work. Three.js, its type package and the old active city sources/assets have been removed from the working copy; the independent city snapshot remains intact.

**Copy still open to review:** Supporting labels such as “Human input required,” “No half measures,” “Every detail counts,” and “A little human. A little machine.” were introduced as design proposals. They are not quotes from Timothy or independently approved voice decisions.

**Limits:** The layout uses an 8px spacing basis; responsive font sizes and glyph outlines do not literally lock every rendered pixel onto one screen-resolution grid. The pixel mark uses 8-unit SVG cells.

**Evidence:** See `docs/iteration-log.md`, with screenshots and source archives in `docs/iterations/pixel-v2/`. This entry records the requested direction, not visual acceptance of a finished site.

---

## 0045 — Keep a record of decisions and iterations

- **Date:** 2026-09-08
- **Status:** Explicitly requested

Timothy asked to document the decisions “like we were before,” and then explicitly added the iterations. Continue the numbered decision history and add an iteration log with the trigger, visible changes, review findings, validation and saved artifacts for each meaningful version. Preserve superseded approaches. Attribute the reasons Timothy actually gives; label assistant choices and do not manufacture approval.

---

## 0046 — Rebuild the alternate on one measured pixel grid

- **Date:** 2026-09-08
- **Status:** Direction reaffirmed by Timothy; type system and textures are implementation proposals awaiting his review

**Timothy’s direction:** Restated 0044 in full: keep the colour, the pixel blackletter, the name and the tone; everything else goes. Programmatic, pixelated, kinetic type, no 3D, ideally everything on the same pixel grid, Swiss influence, ASCII art, terminal, retro-futurist, programmatically generated textures, dystopian/cyberpunk conveyed through type and layout, potentially everything in a pixel font.

**Assistant assessment of PX-02:** It did not meet the brief. Supporting type was a system monospace (not pixel), there was no shared grid, one small ASCII box, no generated textures and the “kinetic” type was a single wipe. Saying so is the reason PX-03 is a rebuild rather than a refinement.

**Options considered for “everything in a pixel font”:**
1. Rosetta variable pixel monos (Workbench, Sixtyfour) for terminal text — rejected: measured outlines and renders show rounded dot-matrix / scanline pixels, so they never sit on the same hard grid as Jacquard.
2. VT323 — rejected: curved outlines, not a bitmap.
3. Jersey 10 — rejected: 18.667 cells/em, so no integer pixel size exists.
4. **Chosen:** Jacquard 24 (43 cells/em) for emphasis, Jersey 25 (41) and Jersey 15 (27) from the same family for display and body, Silkscreen (8) for labels, Press Start 2P (8) for the few monospace needs. All free, all on Google Fonts / fontsource, all square-pixel bitmap designs with integer cells per em.

**Grid rule adopted (proposal):** font-size = cells-per-em × cell size; spacing in 8px units; canvas textures in 8px or 16px cells with 2px pixels. Verified by a screenshot audit: 0% anti-aliased pixels across ten text regions. A Grid toggle in the footer overlays the 8px/64px grid so the system can be shown, not described.

**Textures and motion (proposal):** Bayer ordered dither, bitmap ASCII fields and two-colour dithered photographs, all seeded and deterministic; type that types, scrambles and steps by whole cells; all motion discrete, all of it off under reduced-motion or by the footer toggle, and every page fully readable without JavaScript.

**Removed:** the PX-01/02 SVG pixel mark and the “Human input required” label (assistant inventions, not identity). Preserved: palette, wordmark, Jacquard emphasis words, version-02 copy, project facts and external case-study links, the Motion toggle.

**Open for Timothy:** approve or swap the four supporting faces; keep or cut the carried-over supporting labels and the new terminal chrome strings (see Q31); decide whether the dithered Work photographs are a feature or a loss of information.

**Evidence:** `docs/iteration-log.md` entry PX-03 and `docs/iterations/pixel-v2/03-one-grid/`. This entry records the reaffirmed direction and the implementation proposal; it is not visual acceptance.

---

## 0047 — Accept the pixel-grid direction; go yellow on black, drop the rules, quiet the landing

- **Date:** 2026-09-08
- **Status:** Direction confirmed by Timothy; layout corrections requested and implemented for review (PX-04)

**Timothy’s feedback on PX-03:** “i like the direction. much better than what we had before.” That confirms the PX-03 system proposed in 0046: bitmap faces sized to one measured pixel grid, seeded canvas textures, stepped kinetic type, terminal chrome. It is now the working direction, not a proposal.

**Corrections he asked for, in his words and order:**
1. The landing layout needs work; drop the Swiss hairlines and embrace something more modern.
2. Swap to yellow on black.
3. Selected works become cards.
4. The hero band and the personal-commitment band use the programmatic texture as their background.
5. The hero is only “i’m tim” animating in on top of the texture; landing felt too busy immediately.
6. Mid-build: “these are hard to see and also pointless. ditch these eyebrows” — the numbered section labels (01 / Personal commitment, etc.) are removed everywhere.

**Implementation (assistant choices within that direction):**
- Base is black with yellow type site-wide. All 2px rules, bordered panels and ruled rows are gone. Separation comes from spacing (96–160px between bands), filled yellow blocks and texture.
- Primary actions are solid yellow blocks with black type; the active nav item is the same block.
- Secondary text (readout, footer, card labels) sits at 55% opacity. This introduces a dimmed yellow as a third tone; it is the one concession to hierarchy without rules.
- Cards: a two-colour pixel “surface” (a 4px conic checker of 16% yellow) with the dithered image, a small label, the title and an arrow. Hover coarsens the surface to 8px and steps the arrow. Used on the home index and on the Work page.
- Hero: full-viewport band, a new `sky` dither field dense at the top-right and empty at the bottom-left, and nothing on it but the typed name and a small “Scroll”. The statement, body copy and button move to their own band below.
- Personal-commitment band: the ASCII noise field is the full-bleed background behind “I get / invested. / in what I make.”; the diagram and copy follow on plain black.
- Ticker removed (busyness). Section eyebrows removed. Grid and Motion toggles retained.

**Still open:** the carried-over supporting copy strings (Q31, now only the footer line, “Think / make / repeat” was removed with the ticker), whether the dimmed-yellow secondary tone stays, and whether Work keeps two cards per row or goes to one wide card each.

**Evidence:** `docs/iteration-log.md` entry PX-04 and `docs/iterations/pixel-v2/04-yellow-on-black/`. Layout is implemented for Timothy’s visual review; the direction itself is confirmed.

---

## 0048 — Texture on every band, type knocked out of it, hero kept as it was

- **Date:** 2026-09-08
- **Status:** Direction from Timothy, implemented for review (PX-05)

**Timothy’s feedback during PX-04 review, in order:**
1. The diagram/copy and look-move-work area “feels disconnected”.
2. The invitation/footer band gets “the same treatment as the hero and get invested bands. texture background”.
3. “make sure everything is still staying aligned to the unified pixel grid.”
4. “i also still want to refine the look move work band … and all the others as well. we need to keep the text readable on top of the textures.”
5. “the way the hero was before was perfect. revert just the hero.”

**Implementation:**
- The diagram, the founder copy and the three words are one band on a bands-dither background: “How they” as a lead, look./move./work. stacked, diagram and copy alongside. The three separate texture strips and the row labels are gone.
- The invitation is a full-bleed rain dither with the heading and the yellow CTA on it; the footer follows directly.
- Readability: textures now take an `avoid` selector and knock themselves out around the text they sit behind. The knockout measures each text line box (via a Range), not the block, and fades over a few cells through the same Bayer threshold, so the edge is dithered rather than masked. Applied to the invested, look-move-work, invitation and contact bands. The hero deliberately has no knockout: it is back to the PX-04 version Timothy called perfect.
- Grid: an audit script checks that every font size is on the cell table, every text box has an integer origin, and every canvas starts on a multiple of its cell relative to the page. Fixes it drove: texture and image canvases snap their origin to the page grid and re-snap on any document reflow; card images get an integer height instead of a fractional 16:9 box and use an explicit 2px cell; the hero height rounds down to 8px; body line-height moves from 36 to 32; header items sit on 8px offsets. Result at 1440 and 390 on all three routes: 0 misaligned canvases, 0 fractional text boxes, 0% anti-aliased pixels on solid type.

**Still open:** density of each band’s texture is a taste call (currently sky 0.8, ASCII 0.5, bands 0.45, rain 0.55, contact fall 0.55); the Q31 items.

**Evidence:** `docs/iteration-log.md` entry PX-05 and `docs/iterations/pixel-v2/05-texture-bands/` including `grid-audit.txt`.

---

## 0049 — Black and white with a theme toggle; yellow becomes the accent; photographs in colour

- **Date:** 2026-09-08
- **Status:** Timothy’s direction; implemented for review (PX-06). Supersedes the yellow/black base from 0013/0015/0018 and 0047.

**Timothy’s reasoning:** “Starting to think the yellow is a bad idea. I think we switch to black and white. With a toggle for theme. And then we can add color as an accent sparingly. This also makes it easier to make the images full color without it looking weird.”

**Assistant’s view, stated before building:** yellow/black was the one thing on this site nobody else has, and black-and-white pixel brutalism is a crowded room. The image argument is real, though, and the identity survives if yellow is the accent rather than the ground. Built on that basis.

**Implementation:**
- Two themes on CSS tokens: dark (near-black `#11110e` ground, off-white `#f4f4f0` type) is the default; light inverts them. A Theme toggle sits in the footer beside Motion and Grid, persists per browser, and an inline script applies the stored choice before first paint. The OS colour-scheme preference is deliberately not consulted: dark is the site’s default, the toggle is the user’s override.
- Yellow is used in exactly three places: the two block cursors, the active navigation item, and primary actions (the buttons and the full-width “Get in touch” bar). Nothing else is coloured.
- Photographs are full colour, resampled to one colour per 2px grid cell so they sit on the same pixel grid as the type. On desktop this reads as a normal image; the two-colour dither is gone.
- Textures, card surfaces and the grid overlay all derive from the current foreground token, so both themes render from one stylesheet.

**Open:** whether the accent belongs on the CTAs or only on the cursors and nav (Timothy said “sparingly”; three uses is the assistant’s reading). Whether dark or light should be the default. Q31 items.

**Evidence:** `docs/iteration-log.md` entry PX-06 and `docs/iterations/pixel-v2/06-black-white/` (dark and light captures, grid audit, source).


---

## 0050 — Copy: “How it looks. moves. works.”

- **Date:** 2026-09-09
- **Status:** Timothy’s wording; applied

Timothy set the copy for the third band: “HOW IT / looks. / moves. / works.” This replaces the version-02 passage “How they look. How they move. How they work.” (landing-copy-v2.md, passage 3) and the PX-04 lead “How they”. The subject is now the product being made rather than the things; the three Jacquard words keep the trailing full stops. `docs/landing-copy-v2.md` passage 3 is superseded by this entry.

---

## 0051 — Accept all six recommendations of the independent home-page critique

- **Date:** 2026-09-09
- **Status:** Accepted by Timothy (“lets do all 6 recommendations”); implemented as PX-07 on 2026-09-09 (see the iteration log), awaiting his visual review

Timothy commissioned a fresh-context review of the home page arc (`docs/reviews/2026-09-09-home-arc-critique.md`) and accepted its six recommendations in full:

1. Fold the “I get invested.” band into the looks/moves/works band as one beat: “I get / invested. / in how it / looks. moves. works.” One texture, one composition.
2. Give the home card grid a heading, “Selected work”, matching the Work page.
3. Move “I’ve cofounded products. Helped teams ship theirs.” up into the statement band’s right column, replacing “From the first idea to something people use.” Drop the ASCII IDEA/ITERATE/SHIP diagram.
4. Put a small label under each of the three words mapping them to the disciplines: looks → Brand, moves → Motion, works → Product / front end.
5. Make the hero “Scroll” hint visible (full opacity or a yellow cursor). The reviewer’s optional idea of typing the statement into the hero was not adopted; the quiet hero stands (0047).
6. Card labels at full opacity, not 55%.

Consequences: the version-02 passage “From the first idea to something people use” leaves the home page (it remains in the copy doc as superseded); the diagram from PX-03 is retired; the invested/looks overlap and fades from 2026-09-09 become moot because the two bands merge.

## 0052 — Cut “I get invested.”; the middle band is “How it / looks. moves. works.” in a row, with no texture

- **Date:** 2026-09-09
- **Status:** Accepted by Timothy (“i think 4 is my favorite. and im thinking maybe we ditch the texture. its really distracting”)

**Context.** After PX-07 merged the two middle bands per 0051, Timothy reviewed it: “the get invested and looks moves works sections still need work. its really tall. and the layout still feels like we stuck two sections together on top of each other.” The band was 1,218px tall at 1440 and held two “small lead → giant blackletter” pairs at two scales (258 and 172) in one left column, which is two headlines in a list. Four options were mocked on the live page with the real texture and type (`docs/iterations/pixel-v2/07-arc/mocks/`), with references from Studio Freight, Phantom Studios, Vucko, Koto and Büro.

**Options.**
1. Triad row: “I GET invested.” on one line, “IN HOW IT”, then the three words across in three columns with labels (696px). The assistant’s recommendation.
2. Staggered sentence: the whole sentence as one ragged poster composition, words stepping across the width (824px). Most character; “IN HOW IT” floated and the stair sent the eye to the far right.
3. Numbered rows: “I get invested.” lead, then three rows of label / word / one-line copy (919px). Clear, but a list, and it brought body copy back into the band.
4. Cut “I get invested.”: “HOW IT” lead and the three words across in a row with labels (422px).

**Choice.** Option 4, and the band loses its ASCII texture entirely.

**Reasoning (Timothy’s).** Option 4 was his favourite. The texture was “really distracting” behind the type.

**Consequences.** The line “I get invested.” leaves the site; the copy doc keeps it as superseded. The home page now alternates textured and plain: hero (texture) → statement → how it → selected work → invitation (texture). The `bands` field mode in `Ascii.svelte` is unused. The page is 3,670px tall at 1440, down from 4,466px. The three columns are sized with `round(down, …, 8px)` so their origins stay on the pixel grid. Supersedes the “merge the two bands” part of 0051 item 1; items 2–6 stand.

## 0053 — Statement and “how it” become one sentence: the annotated paragraph

- **Date:** 2026-09-09
- **Status:** Accepted by Timothy as a starting point (“p is a good starting point”)

**Context.** After 0052 Timothy diagnosed the remaining problem: “theres too many story beats happening on the screen at once. either designer for teams and how it looks need to be there own full viewport sections or they need to be combined into a cohesive layout that doesnt look like two things stacked ontop of each other.” A first pair of mocks (one beat per viewport; one combined composition) was rejected as “the same thing just resized”. A second round mocked four different structures on the live page (`docs/iterations/pixel-v2/07-arc/mocks/beats2-sheet-*.png`).

**Options.**
- P, annotated paragraph: one running sentence, “Designer for teams that don’t have one yet. I care how it looks. moves. works.”, the blackletter words inline as emphasis, the discipline labels hanging off each word, proof and CTA closing the block.
- S, split panels: thesis left at 123px, the three words right-aligned on the right, read across.
- T, inverted tiles: thesis over three paper tiles, each with a number, a word and a line of copy.
- K, ticker strip: thesis over a full-bleed strip of the words stepping one cell at a time.

**Choice.** P.

**Reasoning.** Timothy’s: it is a good starting point. The assistant’s recommendation was P because it is the only option in which the two beats stop being two objects and become one sentence. T was argued against for reading as a features row and stacking three tiles above four work cards; K for reintroducing the movement Timothy had just called distracting.

**Consequences.** The statement band and the “how it” band are gone; one `.who` section holds the sentence, the labels, the proof and the CTA. The line “I care how it” is new copy (the “I care about the whole thing” sentiment returns in three words). “Brand. Product. Motion. Front end.” is no longer on the page; the labels under the words carry it. Line breaks are set by hand at desktop (“Designer for teams that don’t / have one yet. I care how it / looks. moves. works.”) and free under 700px. The home page is hero → sentence → selected work → invitation, 3,520px at 1440. Assistant choice pending Timothy’s reaction: the sentence at 82px with the words at 129, not 41/86 (captured for comparison in `mocks/para-small-1440.png`), because the beat is the thesis and should keep headline weight after a 344px hero. Supersedes the middle-band composition of 0052; 0051 items 2, 5 and 6 stand, items 3 and 4 are absorbed into the paragraph.


## 0054 — Images are not resampled to the pixel grid

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (“we need to make sure that images arent getting made pixelated”); applied

**Context.** Since PX-03 (0046) work photographs were resampled to one sample per 2px cell so they sat on the same grid as the type; PX-06 (0049) kept that in full colour. The PX-08 case studies put dense UI screenshots, brand spreads and photographs through the same treatment, and Timothy reviewed the result.

**Decision.** Images and video render at their own resolution. Only the generated textures (canvas) keep `image-rendering: pixelated`. `PixImage`/`PixVideo` are replaced by `Picture`/`Clip`, plain `<img>`/`<video>` in a figure that still sets an integer height on the 2px grid so the type below stays aligned. Case-study images ship at 1600px with a 2800px `@2x` JPEG in `srcset` where the source allowed (20.8MB extra); covers stay at 1600.

**Reasoning (Timothy’s).** The images were coming out pixelated.

**Consequences.** Supersedes the photograph part of 0046 and 0049; the type, textures and layout stay on the grid. Video now plays natively (paused off screen and under reduced motion) instead of stepping at 12 frames a second on a canvas. The grid audit no longer counts image canvases; the seven routes still pass 0/0.

## 0055 — Pocketwatch leaves the index; Do Androids Dream takes its place

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (“i want to remove pocketwatch from my selected works” … “i want it replaced with another project”); the replacement project is the assistant’s pick, awaiting his confirmation

**Context.** Pocketwatch was project 01 on Home, Work and the case studies. Timothy asked for it to be removed and then replaced with another project, without naming one. The old site holds six more: FirstStrike, Gridform, Gridform Studio, Sonde, Jade Aesthetics, Do Androids Dream, plus the PARC site build.

**Decision.** Pocketwatch is removed from `src/lib/work.ts` and its assets from `static/work/`. Do Androids Dream (the 2023 title sequence, motion and art direction) is added as project 04; PARC, xrp.cafe and First Ledger move up to 01–03. The Pocketwatch content stays in `docs/iterations/pixel-v2/08-work/source.zip` should it return.

**Reasoning.** Timothy’s: remove Pocketwatch, replace it. The assistant chose Do Androids Dream because the remaining three are all brand studies, the Home sentence claims “moves.”, and it is the only motion piece on the old site; it is also yellow and black, which sits naturally in this system. FirstStrike was the runner-up (a full identity, but a fourth brand study).

**Consequences.** Counts in the chrome derive from the data (`01–04`, `End of index / 004`). The order is now the cofounder track record then the motion piece; Timothy may want a different order or a different fourth project, which is a data edit. Q33 (a second tier of projects) stays open.

**Correction (2026-09-10, decision 0080).** The assistant misread “remove pocketwatch from my selected works” as removal from the site. Timothy: “i didnt want it removed, just not in the 4 selected works”. Pocketwatch returns as an index entry with its study; the replacement of the fourth selected slot by Do Androids Dream stands. The claim above that the content survived in the PX-08 archive was also wrong — that archive was refreshed after the removal — so the study was re-ported from the old site.


## 0056 — Refine the landing statement and experience copy

- **Date:** 2026-09-09
- **Status:** Explicit wording accepted by Timothy; applied

Timothy selected:

> Designer for teams that don’t have one yet.
> Whatever you’re building, I care how it **looks. moves. works.**
> I’ve built products of my own,
> and helped teams ship theirs.

Replaces the statement transition and cofounder proof wording from 0053. The lowercase blackletter words, discipline annotations, and existing section structure remain. The experience sentence keeps Timothy’s comma and line break. This accepts the wording, not a new layout direction.


## 0057 — Experience copy introduces selected work

- **Date:** 2026-09-09
- **Status:** Accepted by Timothy (“lets do it”); implemented for visual review

Move “I’ve built products of my own, and helped teams ship theirs.” from the statement footer into the work section as its headline. Emphasize “of my own,” and “theirs.” in lowercase Jacquard. “Selected work / 01–04” becomes a small label above it. Remove the preceding “See my work” button and put “All work →” after the cards. Keep the background plain. Timothy described the previous footer row as feeling added on; this ties the experience claim directly to its project evidence. Exact copy from 0056 stays intact.


## 0058 — Inverted statement panel

- **Date:** 2026-09-09
- **Status:** Timothy selected “inverted panel”; implemented

The designer / looks / moves / works section uses the current foreground as its solid background and the page background as its text colour. This automatically inverts in both themes. Selected work remains on the normal page background, creating a clear boundary between positioning and projects. No dither transition or texture is added. This follows Timothy’s concern that the two sections blended together.


## 0059 — Continuous rain behind work and invitation

Timothy requested that the footer’s Matrix rain start at the top of Selected Work and continue behind the project cards into the closing section. Implemented as one shared ASCII fall canvas, preserving its existing cadence and theme colours. Cards have an opaque page-colour base; headings and links retain text knockout for readability. The inverted statement panel remains separate.


## 0060 — Lowercase navigation wordmark

- **Date:** 2026-09-09
- **Status:** Timothy’s explicit request; applied

The shared top-navigation wordmark now reads “timothy ali” in lowercase Jacquard. The professional name, page metadata, and footer spelling are unchanged.


## 0061 — Direction-aware navigation

- **Date:** 2026-09-09
- **Status:** Timothy’s explicit request; implemented

On downward scroll, hide the main navigation row while retaining the status readout at the viewport top. Any upward scroll reveals the full navigation. At the top and after route navigation the full header is visible. The actual header height is measured for mobile layouts; keyboard focus reveals the navigation. The change is instantaneous, with no added motion.


## 0062 — Route path in the persistent status strip

- **Date:** 2026-09-09
- **Status:** Timothy’s explicit request; applied

Replace “Design + build” in the status strip with the existing live terminal path and yellow cursor. Move it out of the upper navigation row so the path remains visible when the navigation collapses. Retain dynamic route names and clipping for long case-study paths.


## 0063 — Accent-yellow discipline labels

- **Date:** 2026-09-09
- **Status:** Timothy’s explicit request; applied

Brand, Motion, and Product / front end beside “looks. moves. works.” use the shared accent-yellow token in both themes.


## 0064 — Remove the Work header eyebrow

- **Date:** 2026-09-09
- **Status:** Timothy’s explicit request; applied

Remove “Selected” above “work.” on the Work page. The project index remains alongside the title.


## 0065 — Work-page accent details and case-study hover

- **Date:** 2026-09-09
- **Status:** Accepted by Timothy; applied

Keep “work.” in the main text colour. Use accent yellow for the header’s project range and the case-study arrows. Timothy additionally requested that “View case study” become a yellow button on hover. The label receives a solid yellow background and dark text/arrow when its project link is hovered or keyboard-focused. Padding is reserved in the resting state to prevent layout shift.


## 0066 — Separate text plates on Work cards

- **Date:** 2026-09-09
- **Status:** Timothy’s explicit direction; applied

Give the small metadata at the top of each Work card its own solid page-colour plate, leave the project title floating on the dither, and give the body copy a separate solid plate. This supersedes the assistant’s proposed single plate for the whole text column. Existing yellow CTA hover remains.


## 0067 — Discipline labels sit on an ink plate

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (assistant review finding, Timothy: “have an opus agent address all 3”); applied

**Context.** 0063 set the three discipline labels beside “looks. moves. works.” to accent yellow, and 0058 made the statement panel an inversion of the page. In the default dark theme the inverted panel is white, so yellow text on it measured 1.32:1 — effectively unreadable. Only the light theme, where the panel is ink, was legible.

**Decision.** Each `.para .note` keeps its yellow text and gains a solid plate in `var(--ink)`, with 8px padding and a 16px gap to the next word (the first pass used 8px 16px and 32px, which pushed “Product / front end” onto its own line at 1440; the tighter spacing restores the one-line row). The tokens are explicit (`--ink` / `--yellow`) rather than theme-relative, so the plate is dark in both themes; in light theme it coincides with the panel and is invisible.

**Reasoning.** Timothy asked for the labels to stay yellow. Yellow on ink is the pairing the site already uses for its action blocks, and it measures 12.96:1. A plate in `var(--paper)` would have inverted with the theme and reproduced the same failure in light. The labels remain inline on the baseline, and the 32px boxes fit inside the 128px (96px on phone) `.words` line-height without moving any text box off an integer pixel.

**Consequences.** The labels now read as small chips on the white panel in dark theme and as plain yellow text on the black panel in light theme. Extends 0063 rather than replacing it; the panel inversion of 0058 is unchanged. This is the first place on the site where a literal `--ink`/`--yellow` pair is used instead of the theme tokens.


## 0068 — Work header stacks below 700px

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (assistant review finding, Timothy: “have an opus agent address all 3”); applied

**Context.** The Work header (0064) puts “work.” beside a right-aligned project index. On a 390px phone the index column was about 100px wide, “Project index” wrapped to two lines and ran into the title; the wrapped span was also the only fractional text box left in the grid audit.

**Decision.** Below 700px the header becomes a column: the title first, then a single index row with “Project index” on the left and the yellow range on the right, set `white-space:nowrap`, with 16px gaps and no extra bottom padding. The desktop layout is unchanged.

**Reasoning.** At phone widths the two-column relationship has no room to work; stacking gives the label its natural width and keeps the range paired with it. The full-width row keeps both items on the 8px unit and removes the wrap, and with it the last fractional text box on the site.

**Consequences.** The Work header is 233px tall at 390 and 190px at 360, one line for the index at both. The grid audit is now 0 fractional text boxes on every route at both widths. Nothing above 700px changed.


## 0069 — Work CTA follows the body plate

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (assistant review finding, Timothy: “have an opus agent address all 3”); applied

**Context.** Each Work row stretches to its cover’s height, and `.row-body .body` carried `margin-bottom:auto`, which pinned “View case study” to the bottom of the text column. Projects with short descriptions (First Ledger, Do Androids Dream) showed a short body plate, about 118px of empty dither, then the CTA.

**Decision.** Remove `margin-bottom:auto`. The CTA now follows the body plate at the same 16px gap as the other items in the column. The row still stretches to the cover’s height, so the empty space moves below the CTA.

**Reasoning.** Timothy read the gap as dead space. Grouping the metadata, title, body and action as one block makes the text column read as a unit and matches the rhythm of the other gaps; trailing space under a left-aligned block is ordinary, a hole inside it is not.

**Consequences.** The measured body-to-CTA gap is 16px on all four rows. The reserved padding and yellow hover fill from 0065 and the separate plates from 0066 are untouched; hovering still fills the label in place with no shift.


## 0070 — Phone header sits on the 8px unit; tabs stay

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (“lets fix the header height then”, choosing the assistant’s leaning on Q35 over a hamburger menu); applied

**Context.** Below 700px the header was `height:auto`: 8px padding, the 43px wordmark, an 8px gap, the 32px nav row and 8px padding — 99px. With the 32px status strip, every page’s content began at 131px, 3px off the 8px unit. Timothy had suggested a hamburger menu; the assistant argued that three destinations do not justify a hidden menu and that the real fault was the height.

**Decision.** The phone header is a fixed 104px grid: a 48px wordmark row (the 43px wordmark aligned to its bottom, so its box starts on an integer pixel), an 8px gap, the 32px nav row, 8px padding above and below. Header plus status strip is 136px. The three full-width tabs remain; no hamburger.

**Reasoning.** Timothy’s: fix the height. The assistant’s: the tabs are one tap and read as terminal chrome; a menu would add a tap to every visit on a three-page site.

**Consequences.** Content on phones starts at 136px on every route. The collapsing nav measures the header, so it hides 104px on downward scroll. Q35 is resolved unless Timothy returns to the hamburger.



## 0071 — The design system is extracted into layers, tokens and components

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (“then do the design system stuff”); the structure, names and the four unifications are the assistant’s proposal awaiting his confirmation

**Context.** Timothy asked for “tokens for color type etc. components we can reuse etc.” (Q34). The read-only survey in `docs/design-system-inventory.md` found one `:root` holding every token, `--u:8px` declared and never referenced, `--header-height` consumed with no declaration, `.xl` written out three times with three different small-screen ladders, six near-identical action blocks, two cursor implementations with two copies of the same `@keyframes`, five formats for the same label/value row, arrows in two faces, and two dead components. He has not answered the survey’s open decisions.

**Decision.** Extract the system from the code as it stands, without redesigning it. Five layers: `src/lib/styles/primitives.css` (raw colour, an `--s1…--s16` spacing scale on the 8px unit, the three grid cells, the five face stacks, `--tick-cursor` and `--nudge`, breakpoints as documentation), `tokens.css` (semantic ground/type/accent, the two card surfaces, the two Grid-overlay line colours, six `--z-*` steps, `--gutter`, `--header-height:64px`, `--texture-fallback-opacity`), then `base.css`, `type.css`, `chrome.css`, `layout.css`, `blocks.css`; `src/app.css` keeps only the cell table and the import list. `src/lib/tokens.ts` mirrors the primitives for JavaScript. Nine components — `Arrow`, `Cursor`, `Plate`, `Cta`, `IndexRow`, `MetaLine`, `PageFoot`, `QuietLink`, `Band` — emit class names defined in `blocks.css` rather than carrying scoped styles. `.xl` becomes one `.display-xl`; `.display-l`, `Dither.svelte` and `Ticker.svelte` are removed. Four visual unifications are accepted as part of the pass: the `.display-xl` ladder settles on Work’s (129 at ≤700, 86 at ≤380), `.page-foot` arrows move to Press Start like every other arrow, Contact’s ≤700 section padding drops 64 → 48 like every other route, and Decode’s cursor becomes the shared `Cursor` component.

**Reasoning.** Timothy’s: he asked for it. The assistant’s: the duplication was already producing bugs of the “same idea, two behaviours” kind, and every one of them is cheaper to fix once a name exists. Keeping the CSS in a global layer and letting components choose class names — rather than moving styles into scoped component `<style>` blocks — keeps the cascade flat and made the whole refactor verifiable pixel-for-pixel, which is the only way to change this much of a hand-tuned grid without losing it. Font sizes stayed literal because they *are* the cell table; a token there would hide the arithmetic that keeps glyph pixels on device pixels.

**Consequences.** The site renders identically except for the four unifications, each measured: Home at 1440 diffs at 0 pixels in dark, light and no-JavaScript; the `.page-foot` arrow costs 2px of page height on five pages (the footer line box goes 16 → 18); the `.display-xl` and Contact-padding changes alter a band’s height at 390, which re-seeds the ASCII `fall` field through that band. Two hover directions survive as two named roles rather than being unified, and `Cursor` carries two sizes, because unifying either would have changed the design rather than the code. `docs/design-system.md` is the reference and lists all thirteen assumptions awaiting Timothy. Q34 stays open until he confirms the names and the four unifications.


## 0072 — The status strip sheds items by priority instead of shrinking

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (“we also need to rethink the status bar under the nav for tablet and mobile” … “lets do your proposed changes”); applied

**Context.** Press Start 2P advances one em per character, so at 16px the five status items (path, Denver, coordinates, clock, SYS.OK) need about 1,040px with gaps and gutters. Every tablet width clipped the clock and SYS.OK off the right edge; the Do Androids Dream path alone is 448px and clipped below about 1,300px; below 700px the strip dropped to 8px type, which is unreadable on the site’s own terms.

**Decision.** The strip never goes below 16px and stays 32px tall and pinned (0061, 0062). It sheds items by priority: at or below 1100 the coordinates go; at or below 900 Denver and SYS.OK go and the path shows only its home and last segment (`~/…/do-androids-dream`); at or below 420 the clock goes and the path stands alone.

**Reasoning.** Timothy’s: rethink it for tablet and mobile. The assistant’s: readable type over complete chrome; each step is what fits at 16px with the gutters, measured. The ellipsis renders on the grid (a 16px advance, checked by the audit).

**Consequences.** Measured on Home and the longest study path at 1440, 1100, 1024, 900, 834, 768, 700, 420, 390, 375 and 320: every visible item sits inside the gutters at every width. The only clipping left is the Do Androids Dream slug at 375 (9px) and 320 (64px), where even the short path is longer than the strip; it clips inside the path box rather than pushing anything. The 700–900 step was widened from the first proposal (Denver alone) to Denver plus SYS.OK, and the clock step moved from 400 to 420, because the measured widths did not fit otherwise. `.hide-m` no longer appears in the strip. Q36 resolved.


## 0073 — The footer becomes a settings list on phones

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (“the footer also needs refinement/rethink on mobile”); the list layout is the assistant’s proposal awaiting his confirmation

**Context.** Below 700px the footer’s three toggles wrapped: Motion and Grid on one line, Theme orphaned below at 390, all three stacked ragged-left at 320. Silkscreen at 16px is about 10.7px per character, so three cells across only fit above about 400px.

**Decision.** At or below 700px the toggles come first as a list: each is a full-width 32px row with the label at the left and its state (`[on]`, `[off]`, `[dark]`) at the right; the copyright/EOF line follows. The button markup now wraps the state in a span for both layouts; desktop renders identically (parity 0 pixels at 1440).

**Reasoning.** Timothy’s: refine it. The assistant’s: a settings list is the honest terminal form for three switches, reads at 320 without wrapping, and lands every row on the 8px unit (footer 184px). Tabs across, like the nav, did not fit the longest label at 320.

**Consequences.** Phone pages grow 24px at the bottom; nothing above the footer moves (parity first-differing row is the footer top on all seven phone captures). Timothy has not yet seen it.


## 0074 — Work rows lose their surface and plates

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (“the plates behind the text feels weird. lets brainstorm a bit” … of four options, “yeah lets go with first”); applied. The two sub-calls (title sizes unchanged; the dither kept only as a hover mat around the cover) are the assistant’s.

**Context.** Since 0066 each Work row was a dithered card with the metadata and body copy on separate paper plates and the title floating. The plates existed because small type is unreadable on the dither; that made three nested surfaces, inverted the hierarchy (the smallest text most protected, the title least) and the plates’ ragged edges read as highlighter marks. On Work the photographs are already the texture.

**Decision.** The row has no surface and no plates: the cover on the left, the type on the page ground on the right, the 64px gap between rows (48 on phones) does the separating. The dither survives only as a hover state, a 16px mat drawn around the cover in the gap by a negative-margin frame, so the image stays exactly the column width at rest and on hover. “View case study” keeps its yellow hover fill (0065) and is pulled 16px left so its text aligns with the column. `Plate.svelte` and its classes are removed; `MetaLine` loses its `plate` prop. Home’s cards (solid paper on the rain) are unchanged.

**Reasoning.** Timothy’s: the plates felt weird; he chose “kill the surface” over a dither mat, a canvas knockout, or one solid panel. The assistant’s: remove the cause rather than dress it; space does the separating, per the system’s own rule; the mat gives the dither a job.

**Consequences.** Work is 56px taller at 1440 (bigger row gaps) and 369px shorter at 390 (no padding or plates). Rows and cards are now different things on purpose: Work is an index, Home is cards. 0066 is superseded; 0065 stands. Q31 (rows vs cards) leans further toward rows.


## 0075 — The design system is accepted; three token decisions applied

- **Date:** 2026-09-09
- **Status:** Accepted by Timothy (“everything sounds good to me”, after the assistant walked him through `docs/design-system.md` and its list of proposals); applied

**Context.** PX-14 extracted the design system as the assistant’s proposal (0071) with thirteen structural calls and three open token questions. The assistant presented the document and voted on each open item.

**Decision.** Everything in 0071 stands as built: the seven-file layer split, the token names (`--s1 … --s16`, `--cell-*`, `--face-*`, `--surface-card*`, `--grid-*`, `--z-*`, `--tick-cursor`, `--nudge`), font sizes staying literal as the cell table, two CTA hover directions as two roles, one `Cursor` with two sizes, `Dither`/`Ticker` deleted, the four rendering unifications. Three further calls, each the assistant’s vote that Timothy accepted:

1. **A light-theme accent for text.** New primitive `--yellow-deep:#6f6200` and semantic token `--accent-text`, yellow on the dark ground and deep yellow on the light one (5.6:1 on `--white`). Used wherever the accent is type: the Work index range, the quiet-CTA arrow, the quiet link hover, the footer toggle state. Fills (`--accent`) stay pure yellow in both themes.
2. **Breakpoints.** 1300 folds into 1100 (the Work row title now steps to 41 at ≤1100; at 1101–1300 it stays 82 and wraps to two or three lines). The phone floor for `.display-xl` moves from 380 to 420, which the status strip already uses, so the set is 420 / 700 / 900 / 1100. The assistant had recommended cutting the floor entirely; measuring showed “building.” is 372px at 129, wider than a 375 phone, and had been clipping since the PX-14 ladder unification. The correction is the assistant’s.
3. **The index counter is read by screen readers on both pages.** `IndexRow` loses `valueHidden`; Home’s `01–04` is no longer `aria-hidden`.

A `/system` specimen page is accepted in principle and deferred until the remaining page work is done (Q37).

**Reasoning.** Timothy’s: it all sounds good. The assistant’s: yellow on white was the one token gap with a visible cost; fewer breakpoints with one shared phone floor; the counter is information.

**Consequences.** Q34 closes. Phone pages are shorter where `.display-xl` is 86 below 420 (Home, Work, Contact at 390). Work in light theme shows the deeper yellow for its range and arrows; dark theme is unchanged. Parity against PX-16: every 1440 dark capture and every study at 0 pixels.


## 0076 — The third discipline label shortens to “Product” on phones

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (“would like for product/frontend to not wrap to another row on mobile. maybe just shorten to ‘product’ instead”); applied

**Decision.** Below 700px the chip beside “works.” reads “Product”; above, “Product / front end” as before. The screen-reader sentence still says “product and front end”. At or below 420 the words drop their 8px trailing margin so “moves.” plus its chip fits the 288px box at 320; the chip’s own padding keeps the gap.

**Consequences.** On phones each word and its chip share a line (measured at 700, 390 and 375). At 320 “works. [Product]” is one pixel over the 288px box and the chip wraps; the assistant left that rather than break the 8px padding unit for a width no current phone uses. Desktop unchanged (parity 0 at 1440).


## 0077 — The Work page carries the whole index in two tiers; every visible project gets a study

- **Date:** 2026-09-09
- **Status:** Timothy’s direction (“i also want to bring in all the other projects. so we need to figure out a good way to display them in teh works page” → after the mock, “studio gridform and gridform studio should be hidden. keep them in code but just not shown. everything else looks good to me” → “all of them should have case studies. whether theyre the 4 at the top or not”); applied in PX-18

**Context.** The old site has six projects beyond the four on the new one, each with a case study and assets. The assistant mocked a two-tier Work page (the selected four as wide rows, then a typographic index of the rest) and asked which four stay selected, whether to port the studies now, and whether index entries want a cover on hover.

**Decision.** Two tiers on Work: PARC, xrp.cafe, First Ledger and Do Androids Dream stay the selected rows; FirstStrike Research, Sonde, PARC Website and Jade Aesthetics follow as index entries 05–08 (number, title, one line, year, scope, no cover). Gridform Studio and Studio Gridform stay in the data with `hidden: true` and appear nowhere. Every visible project, selected or index, has an on-site case study at `/work/<slug>/`, ported from the old site with the PX-08 pipeline; index entries link to theirs. Counts run to 008. Pocketwatch stays out (0055). Home keeps the selected four.

**Reasoning.** Timothy’s, as quoted. The assistant’s: unequal projects want unequal weight; the index reads as the terminal listing the page already names; a hover cover would pull the second tier back toward the first.

**Consequences.** Four new studies and their assets; the study “Next” chain runs through all eight in order. Q33 and Q38 close. The hidden two have no pages; adding them later is a data flag.

**Applied (PX-18, 2026-09-09).** Built as decided, with three assistant calls worth recording. (1) **Jade Aesthetics’ images.** The old study showed no images at all — a `LiveEmbed` iframe of the live site was its only visual, and interactive components are dropped. The fourteen screenshots in `../timothyali/src/lib/images/jade-aesthetics/` were never displayed there; they are used here rather than shipping a text-only study. (2) **`word` values follow the existing pattern**, the full lowercase title: `firststrike research`, `sonde`, `parc website`, `jade aesthetics`. `firststrike research` measures 1120px at 172 in a 1376px box, so no shortening to `firststrike` was needed. (3) **The index tier still has no cover** (as decided), so the four new `cover` fields are data only; the type requires one and they are the natural OG image if that ever lands. One line of old-site copy was reworded: the PARC Website “notch” section ended “The same parts build this page”, true of the old page which was built from the live PARC components, so it now reads “…build every page on the site”. See the PX-18 entry in `docs/iteration-log.md`.


## 0078 — PARC Pixel replaces Jersey 25 and Silkscreen; the typeface gains seven glyphs and a new ampersand

- **Date:** 2026-09-09 / 2026-09-10
- **Status:** Timothy’s direction, applied in PX-19. His words: “can we replace all these all caps section titles and project names etc with parc pixel bold?”; “then whatever this font is [Silkscreen labels] replace with parc pixel medium everywhere” → “regular”; on size, “56”, read as the 55/56 option the assistant offered (Bold is crisp only at 41.25, 55, 82.5 and 110); “add the glyphs to the font”; the ampersand: “basically a backwards 3 with a line through it” → “just use the 3 glyph and flip it. the bold glyph looks broken” → “instead of a vertical stroke, just make it come out the top and bottom. not all the way through” → “scoot it over 1 pixel” → “for regular scoot it left 1. and for bold reduce the height of the stubs” → “good”.

**Context.** The display role (uppercase section titles, project names, the statement) was Jersey 25; the label role (metadata, nav, buttons, CTAs) was Silkscreen. PARC Pixel is Timothy’s own typeface from the PARC brand (`../timothyali/static/parc/`, six cuts, caps only, 58 glyphs). Its Regular draws caps on 5 cells, its Bold on 11, so each weight is crisp at its own sizes, and it is wide: a label line is 30% wider than Silkscreen at matching cap height, and Bold at 55 matches Jersey 82’s width with a quarter less cap height. Seven glyphs the site uses were missing: `[ ] · – — ’ ×`.

**Decision.**
- `--face-display` is PARC Pixel Bold: `.display` 55/56 (41.25/48 ≤700), `.display-s` 41.25/48 (27.5/32 ≤700), Home’s statement 55/64, the Work row title 41.25 ≤1100 and 27.5 ≤420. `--face-label` is PARC Pixel Regular: `.lbl` 12.5/16 everywhere Silkscreen was; the Work index range 25/32 (12.5/16 on phones). The status strip stays Press Start 2P; the blackletter and body faces are unchanged. Jersey 25 and Silkscreen are no longer loaded.
- The site ships its own build of the family (`static/fonts/`, “PARC Pixel Web” / “PARC Pixel Bold Web”, one family name per weight because each sits on its own grid), generated by `tools/fonts/extend-parc-pixel.py` from the untouched originals: the seven glyphs drawn on each weight’s grid (1-cell strokes and 1-cell gap for Regular, 3-cell strokes and 2-cell gap for Bold); the ampersand in all six cuts is the cut’s own 3 mirrored, with a stub one stroke tall out of the top and the bottom on the centre column — Regular on the centre, Bold one cell right with 2-cell stubs, Light one cell right; and the Bold rescaled to an 1100-unit em so its cell is exactly 80 units, because its original 800/11-unit cell rounded every advance and put inline text after bold type on fractional pixels.
- The cell table gains two rows: PARC Pixel 6.25 cells/em (12.5, 18.75, 25, 37.5, 50) and PARC Pixel Bold 13.75 cells/em (27.5, 41.25, 55, 82.5, 110). Fractional font sizes are on the table; the line boxes stay on 16/32/48/56.

**Reasoning.** Timothy’s: his own typeface on his own site. The assistant’s on sizes: 12.5 is the only label size (25 doubles every label’s width); 55 keeps every title its current width. Adding glyphs rather than changing formats was his call.

**Consequences.** Every page changes; no parity claim. The statement’s forced line break after “don’t” is gone (it landed mid-wrap at 55). Index entries stack their number above the title below 700 so “FIRSTSTRIKE” fits. Regular is exact on its grid already; Light and the Mono cuts carry only the new ampersand and are not used on the site. Supersedes the faces in 0046/0049; the cell-table rule stands.


## 0079 — Case-study titles set in PARC Pixel Bold

- **Date:** 2026-09-10
- **Status:** Timothy’s direction (“i think these should be parc pixel bold”, on the blackletter study title); applied

**Decision.** The study `h1` is `.display` (PARC Pixel Bold, uppercase) instead of the lowercase blackletter word: 110/112 at desktop, 82.5/88 ≤1100, 55/56 ≤900, 41.25/48 ≤700. The title may wrap between words; a single word cannot, so the hidden probe now measures the longest word and steps the visible text one cell down the Bold ladder when it would not fit (110 → 82.5 → 55 → 41.25 → 27.5). The step applies to the visible text only; the probe keeps the base size, otherwise it measures itself small and oscillates (found and fixed in the build). The `word` field keeps its lowercase strings; CSS uppercases them.

**Consequences.** Home’s “i’m tim.”, “building.” and Work’s “work.” stay blackletter (not asked). “FIRSTSTRIKE RESEARCH” and “DO ANDROIDS DREAM?” wrap to two lines at 1440; FIRSTSTRIKE and AESTHETICS step down on phones. Title fit verified on all eight studies at six widths; grid audit 0/0.


## 0080 — Pocketwatch returns to the index

- **Date:** 2026-09-10
- **Status:** Timothy’s direction (“wheres pocketwatch?” … “i didnt want it removed, just not in the 4 selected works”); applied

**Context.** 0055 recorded Pocketwatch as removed from the site. That was the assistant’s misreading: the instruction was to take it out of the four selected works. The full-index build (0077) then left it out on the same misreading.

**Decision.** Pocketwatch is index entry 09 with a full case study at `/work/pocketwatch/`, re-ported from the old site (copy, thirteen images at up to 1600px, 3.6MB, no video); the selected four are unchanged. Counts run to 009. Its position at the end of the index is the assistant’s default; moving it is a one-line reorder.

**Consequences.** Nine studies; the Next chain runs 01 → 09 → 01. 0055’s consequences paragraph carries the correction.


## 0081 — Landing selected work and closing footer refinement

- **Date:** 2026-09-10
- **Status:** Assistant proposal implemented under Timothy’s request to review, propose, implement and verify; awaiting visual acceptance.

**Direction.** Preserve the accepted design system, four selected projects and current copy. Review desktop/mobile views and document the iteration.

**Implementation choices.** Keep the two-column card gallery and continuous rain field. Separate cards with 32px column / 48px row gaps, retain dither frames around full-resolution covers, and give captions a solid page-colour background. Align caption titles at the top, with matching hover/focus arrow feedback. Use the existing 27.5px Bold cell size for card titles through 900px and the mobile work introduction, with 40px line-height around its 43px blackletter. Make All work a quiet action occupying the right column; align Get in touch to that column. Let the closing heading sit across the desktop width and wrap naturally when needed. Home’s footer gets grid-aligned controls with accent states, 48px mobile rows and balanced copyright wrapping. Inner-page footers retain their geometry.

**Preserved.** PARC, xrp.cafe, First Ledger, Do Androids Dream, their order, covers and labels; all other copy; tokens, font files, shared type roles, breakpoint set, theme/motion/grid behavior and navigation. No approval of this visual proposal is inferred from implementation authorization. Evidence and limitations are in PX-22.

## 0082 — Favicon and page-specific social images

- **Date:** 2026-09-10
- **Status:** Timothy requested updating the favicon and creating Open Graph images; implemented assistant visual proposal awaiting review.

Timothy put the additional landing typography exploration aside. No proposed word behaviors were implemented.

The favicon uses the actual Jacquard lowercase t in white on ink with a small yellow cursor, supplied as self-contained SVG, 16/32/48 ICO and 180px Apple touch icon. Twelve share images cover Home, Work, Contact and all nine visible studies. Existing typography, colours and covers form the compositions; no changes to page copy or selected projects. Public URL configuration retains `https://www.timothyali.com` from the previous site's `src/lib/site.ts`. Canonical, Open Graph and Twitter card metadata are emitted in prerendered HTML and update on client navigation. These are local assets, not a deployment. See PX-23.

### 0082 correction — uppercase favicon (2026-09-10)

Timothy requested the uppercase T from the same font on a yellow background. Favicon now uses the actual Jacquard uppercase T in ink on yellow, without the cursor. All SVG/ICO/PNG/touch-icon sizes regenerated. Open Graph designs unchanged.

## 0083 — Social previews match the terminal aesthetic

- **Date:** 2026-09-10
- **Status:** Timothy’s direction implemented; revised compositions are assistant proposals awaiting visual review.

Timothy found the first OG set boring compared with the site and requested the terminal aesthetic and larger type. All twelve images now use the site's actual ASCII glyphs as a falling texture, Press Start readouts, and a full-width yellow path/action strip. Home and Contact use 344px Jacquard; study titles use 82.5/88 PARC Pixel across the top instead of the small side label. Existing project imagery stays in colour. The uppercase T favicon, page content and metadata mapping remain unchanged.

## 0084 — Share images are rendered by the site, not drawn to look like it

- **Date:** 2026-09-10
- **Status:** Timothy’s direction (“need to make new opengraphs that actually match the aesthetic and the vibe of the site”); implemented, compositions awaiting his visual review

**Context.** Two passes (0082, 0083) hand-drew the share images in a standalone generator: fonts and colours were the site's, but the chrome, the texture and the layouts were approximations. Timothy rejected both. The site's look is mostly its running parts — the canvas field with its knockout, the cell-snapped type, the numbered nav and readout — and a static imitation of those reads as a knock-off.

**Decision.** The images are screenshots of a dev-only route, `/og/[id]`, built from the real components inside the real layout. Every image is the site's chrome plus one Band: Home is the hero at share size, Work is the page head with the four cards, Contact is its own head, each study is a Work row. The generator only starts a dev server, freezes time and motion, and screenshots. Two small pieces of site code exist to serve this: the layout reads an optional `chromePath` from page data for its path and active nav, and `svelte.config.js` permits `/og/[id]` as the one un-crawled prerenderable route (it declares no entries, so it never ships).

**Consequences.** The images cannot drift from the site: a change to the chrome, the texture, a face or a project flows into them on the next `pnpm social:generate`. The tradeoff is that the images are the site rather than a poster of it — no larger-than-life type beyond what the pages already carry. Regeneration needs Node, Playwright's Chromium and a free port 4174; it is still deterministic and local. Study images shed the coordinates from the strip, as the site does below 1100px, so long slugs fit at 1200.

## 0085 — The rebrand goes live; this folder is the repo

- **Date:** 2026-09-10
- **Status:** Timothy’s direction (“push this to the Timothyali repo and push live? I think we’re good to go”); done

**Context.** `timothyali2` had never been a git repository or deployed. The previous site lived in the sibling `timothyali` checkout of `github.com/tasyusef/timothyali`, whose `master` Vercel deploys to production at `www.timothyali.com`.

**Decision.** This folder became the checkout: `git init`, fetch the remote’s `master`, and commit the rebrand on top of it (`2469f7c`), so the old site stays in history and the sibling folder is untouched (it can be deleted). The site keeps `adapter-static`; `vercel.json` sets `framework: null`, `outputDirectory: build` and `trailingSlash: true` so the deploy matches the canonical `/…/` URLs, and redirects the old URLs: `/about` → `/contact/`, `/blog` → `/`, `/art` → `/work/`, `/work/rowboat-racer` → `/work/parc-site/`, the hidden Gridform pair → `/work/`. Redirects, the trailing-slash rule and the 404 fallback are one explicit `routes` list: Vercel’s file-based `404.html` never triggered on this deployment and the `rewrites` alternative returns a soft 200, so `routes` (filesystem first, then `status: 404` → `dest: /not-found/`). Two Vercel quirks cost three deploys: a file literally named `404.html` is never served by that name, and a `dest` must be a path the filesystem phase resolves (`/not-found/`, not `/not-found.html`). is the way to get a real 404 with the site’s page (0086). `static/robots.txt` allows everything; there is no sitemap yet.

**Consequences.** Every push to `master` is a production deploy. Regenerating the OG set is `pnpm social:generate`, then commit and push. Open: a sitemap, and a 404 page (Vercel’s default serves for unknown paths).

## 0086 — SEO pass: sitemap, structured data, 404, font preloads

- **Date:** 2026-09-10
- **Status:** Timothy’s direction (“make the sitemap and a full seo pass on the site”); implemented and deployed

**Audit.** The shipped HTML already had unique titles (20–38 chars) and descriptions (75–157 chars), one `h1` per page with `h2` sections, alt text on every image, canonical + Open Graph + Twitter tags, `lang`, viewport and theme-color. Missing: a sitemap, structured data, an author tag, a 404 page, and font preloads (five bitmap faces, `font-display: block` on PARC Pixel, so the first paint waited on them).

**Decision.** `src/routes/sitemap.xml/+server.ts` prerenders the twelve public URLs from `socialPages` (no `lastmod`: a build date would be a lie); `robots.txt` points at it. `src/lib/seo.ts` emits one JSON-LD graph per page through `SocialMeta`: Person + WebSite on Home, a BreadcrumbList on every inner page, a CollectionPage on Work, and a CreativeWork per study (cover image, first year, scope, live URL, author → the Person). The Person carries the site’s own positioning, Denver, and the two public profiles the old site listed (LinkedIn, GitHub). `meta name="author"` on every page. A 404 page in the system (`/not-found`, prerendered without a trailing slash to `build/not-found.html`, `noindex`), which the 404 route in `vercel.json` serves for unknown paths. The layout preloads the five faces the chrome and first fold use (68KB together). `pnpm social:verify` now also checks the sitemap, parses every page’s JSON-LD, and expects `404.html`.

**Not done, on purpose.** No `og:type: article` on studies (they are portfolio pages, not articles); no Twitter handle (none given); no analytics.

## 0087 — Launch story, rendered by the site

- **Date:** 2026-09-10
- **Status:** Timothy’s request (“lets make a post for my instagram story”); assistant composition awaiting his eye

**Decision.** Timothy cut the first composition (name, positioning line, four covers) down to three things: “new website.” in the lowercase blackletter at 258 on two lines, the sky field behind it, and the URL as the yellow `timothyali.com ->` block. It is one more id on the dev-only `/og/` route (`/og/story`), 1080×1920 with the layout chrome hidden by the generator; the block steps the label up its own ladder (12.5 → 25, arrow 16 → 24) because a story is seen at about a third of its pixels. Output: `docs/social/story-launch.png`, regenerated by `pnpm social:generate`.

**Refinement (Timothy: “get rid of the boxes blocking out the texture”).** The field’s text knockout drew hard rectangles around the two lines; a softer fade (pad 0, feather 6, now exposed on `Band`) still read as a box. So the story has no knockout at all and does what the hero does: the words sit bottom-left, where the sky field is naturally open, 400px up so they clear Instagram’s reply bar. Then bigger and tighter on his call: 344 (the hero size) on a 272 line, since Jacquard’s lowercase carries no descenders in these words and a 1:1 leading left a hole between the lines.

**Field (Timothy: “lets do bands. but flip it. so the heavier side is on the right”).** Ten field variants were rendered on one sheet (`docs/social/story-variants/`, `tools/social/story-variants.mjs`; `/og/story` takes `mode`, `seed`, `density`, `flip` as query parameters). He chose bands, mirrored. Bands weights its left edge in the field’s own maths, so `Ascii` gained a `flip` prop that evaluates the pattern right-to-left (the pattern is mirrored, the glyphs are not), passed through `Band`. Story defaults are now bands, seed 7, density 0.7 (brought back from 0.9 on his “bring the density back a bit”), flipped.

**Video (Timothy: “I also would like this if it was a video”).** `tools/social/story-video.mjs` renders the same composition with motion on — the bands drifting at the site’s own cadence, the two words decoding the way the site’s headings do — by advancing Playwright’s fake clock 33ms per frame and screenshotting, so every run produces the same 240 frames; `ffmpeg-static` (a project-local dev dependency, its download step allowed in `package.json`) encodes them to H.264 MP4, 1080×1920, 30fps, 8s, about 1MB. Output: `docs/social/story-launch.mp4`.

**Words (Timothy: “lets swap it back to im tim”).** The story now says “i’m tim.” on one line at 344, typed in behind the em cursor exactly as the hero does (`Decode` in `type` mode, 500ms in, 110ms a character). For the video, the cursor’s CSS blink is driven from the same frame clock (`document.getAnimations()` paused and stepped per frame), so it blinks on the beat and every render is identical.

## 0088 — Landscape version of the story for Twitter/X

- **Date:** 2026-09-10
- **Status:** Timothy’s request (“now make a landscape version for twitter”)

**Decision.** One more id on the dev-only `/og/` route, `/og/wide`, 1920×1080: the same Band (bands, seed 7, density 0.7, mirrored), the same “i’m tim.” at 344 typing in behind the em cursor, the same URL block, anchored bottom-left with 160px under it instead of the story’s 400 (a feed image has no UI overlay to clear). Twitter re-encodes anything it is given, so the still is the flat PNG and the video is the same H.264 1080p that Instagram gets. `story-video.mjs` now takes the id as its second argument; `pnpm social:generate` writes both stills. Output: `docs/social/wide-launch.png` and `.mp4`.

**Why not a crop.** The story stacks the name over 1080 wide; cropping the middle of it would put the name at the top of a landscape frame with the field doing nothing underneath. Re-laying out the same roles is one CSS block.

## 0089 — Everything back on the unit

- **Date:** 2026-09-10
- **Status:** Timothy’s request (“make sure everything is still on the same pixel grid”, then “fix whatever they find”)

**Audit.** Three passes: `gridcheck.mjs` on the built site (extended to 1100/700, the 404 page and spacing), the same checks on the fourteen `/og/` compositions, and a static read of everything since 0084. Type was crisp everywhere (0% intermediate pixels on Home at all widths) and every canvas on its cell. What was off: the status strip’s `space-between` put Denver and the clock on thirds of a pixel at 1100 and on ten of the twelve share images; the stacked nav’s `flex:1` thirds did the same at 700; the `em` cursor was `.14em × .4em` (48.16 × 137.6 at 344); and, once block tops were measured against the unit, most of the site below any Jacquard heading, any cover image and Home’s statement paragraph was 1–7px off — 258/258 line boxes, 2px-snapped figure heights, and lines that grew past their line-height where two faces shared a baseline.

**Decision.** The rules are in `docs/design-system.md` under *Staying on the unit*; in short: Jacquard block line boxes round up to the unit (264/176/136/88), a second face on a line never sets the line (`line-height:0` on inline blackletter, `vertical-align:top` on the inline sentence and on `.mono` inside other roles), figures floor to 8 through `src/lib/figure.ts` with multi-image rows sharing one height, one `auto` gap instead of `space-between` in the strip, even-width thirds in the stacked nav, the cursor in cells, the share frame’s content placed from the top and the study row’s centring rounded in JS. Home’s three words are each wrapped with their chip (`.q`, `white-space:nowrap`) because Chrome will otherwise break before an inline-block chip. The study lists’ numerals sit one unit down instead of baseline-aligned (they were on odd pixels). The story name’s line box is 280, not 272, so its em box overhangs by whole cells. Housekeeping from the static read: the `not-found` band snaps like the hero, `Band` forwards `pad`/`feather`/`flip` without duplicating Ascii’s defaults, a dead duplicate rule left the OG page, the story paddings read `calc(50 * var(--u))` / `calc(20 * var(--u))` with their reason.

**What moved visibly.** Blocks below the big Jacquard sizes sit 2–7px lower; Work rows and cards are up to 6px shorter; the status strip’s four items are now two pairs (place with the path, clock with SYS.OK) instead of evenly spread; list numerals 3px higher; inline arrows 4px higher, level with the ones in flex CTAs. Nothing changed size or face.

**Result.** `gridcheck.mjs`: 52 of 52 route × width renders with zero fractional boxes and zero misaligned canvases. `blocks.mjs`: zero off-unit block tops on every route at 1440/1100/1000/700/390. The OG audit: clean on all fourteen, wordmark aside. Share images, story and wide stills and videos regenerated; `pnpm social:verify` passes.

**Not done.** The wordmark’s 43/43 inside the 64px header, and right-aligned blocks at content widths that are not multiples of 8 — both integer, neither on the unit, both accepted (see the doc).

## 0090 — Contact form that emails the studio

- **Date:** 2026-09-10
- **Status:** Timothy’s request (“add a contact form for the contact page. that notifies me in my email” → studio@timothyali.com); Resend key added by him to Vercel

**Decision.** A form in the Contact page’s ink panel — Name, Email, “What you’re building”, a `Send ->` block — and a Vercel Function at `api/contact.js` beside the static build that relays one email through Resend’s HTTP API (no SDK, no new dependency). The page stays prerendered; the form posts with `fetch` and shows `Sent.` / a reason in a `.lbl` chip, and without JavaScript it posts natively and the function redirects back to `/contact/?sent=1` (or `?error=<reason>`), which the component reads. A hidden `company` field is the honeypot: filled in means a bot, answered `ok` and dropped. Limits 120 / 200 / 5,000 characters, an address that parses, `reply_to` set to the sender so replying from studio@ just works. The LinkedIn block becomes a quiet “Or message me on LinkedIn” link under the form.

**Fields on the unit.** Inputs are the body face on a paper ground: 48 tall (8 + 32 + 8), the textarea 144 (four lines), labels `.lbl dim` above, focus ring in the accent with no offset. Submit is the existing `.cta-row` as a real `<button>`.

**Environment.** `RESEND_API_KEY` (required), `CONTACT_TO` (default studio@timothyali.com), `CONTACT_FROM` (default Resend’s `onboarding@resend.dev`, which only delivers to the address the Resend account is registered with; verify `timothyali.com` in Resend and set a sender on it to lift that). `vercel.json`’s trailing-slash redirect now skips `/api/`.

**Not done.** No rate limiting beyond the honeypot and Vercel’s own; no copy-to-sender receipt; no spam scoring. Revisit if the inbox says so.

## 0091 — The field recessed, one accent per mode, shaded by weight

- **Date:** 2026-09-10
- **Status:** Proposed (Timothy’s direction: bring the GRIDFORM Studio treatment over; implemented, awaiting his eye). The site’s `Ascii.svelte` and the app’s are the same component from here and are meant to stay in step.

**Question.** The ASCII fields drew in the page’s foreground colour at full strength, and the hero sky, the rain and the Contact rain all competed with the type sitting on them. GRIDFORM Studio, which took this component from the site on 2026-09-10, changed it in three steps that read better there. Port them, or keep the site’s flat field?

**Options considered.**
1. Keep the flat foreground-colour field and only lower its opacity. Cheapest; still no hierarchy inside the field, and opacity on a canvas dims the pointer heat and click ring with it.
2. Random accent flecks in the field (the app’s first attempt, `f03a639`). Rejected there: noise that means nothing.
3. The app’s three changes, lifted as they are: recess the field with a token, one deliberate accent per mode, and a `shade` prop that colours each ramp step. Chosen.

**Decision.**
- **Recess.** A semantic token `--field-ink: color-mix(in srgb, var(--fg) 40%, var(--paper))` in `tokens.css`; `.band-bg { color: var(--field-ink) }` in `layout.css`. The canvas draws in its host’s colour, so every field now sits well behind the type in both themes, and the CSS checker shown before a canvas has drawn recesses with it.
- **One accent per mode.** `field()` returns `{ v, ch?, hot? }`; hot cells draw from a second sprite set built in `--accent-text`. Fall: the `0` droplet head. Scan: the line itself (`line < 0.5`). Bands: the crest (`b > 0.995`). Noise: `v > 0.9`. Sky: `v > 0.92`. Pointer heat above 0.5 and the click ring also draw in the accent, so touching a field is what lights it.
- **`shade`** on `Ascii` and `Band`. Each ramp step gets its own sprite set: the top step is the accent, and the steps below mix the field colour toward `--paper` from 8% at the heaviest to 100% at the lightest, in oklab. Canvas fills need a resolved colour, so the mix is read back from a probe element’s computed colour. The probe is made on first use: the site prerenders, the app does not, and a module-scope `document.createElement` broke the build on the first attempt.
- **Where it is on.** The hero sky (density 0.9 → 1.3, so it reaches its top steps once shaded), the rain on Home and Contact, the rain on the Work/Contact/study share images, the story and wide share fields (`bands` by default; `shade` is off only when the query asks for `scan`). Scan stays flat because its accent is the line. The 404 page’s `sparse` field is left flat too: it is a few cells at mid weight, and shading would only fade them.

**Consequences.** Pixel parity: 6 of 27 captures differ, all on the three pages with a field (Home, Contact, Home without JavaScript), none change height; the 21 Work and study captures are identical. The twelve share images were regenerated from the site (`pnpm social:generate`, `social:verify` passing) since they render from these bands. No block moved off the unit (`blocks.mjs` 0 everywhere on Contact). The dark hero now has a solid yellow crest in its top right; that is the treatment, and whether it is too much is Timothy’s call.

## 0092 — The contact form in the site’s voice: block caret and validation notes

- **Date:** 2026-09-10
- **Status:** Proposed (Timothy: “i also want to add a custom cursor that fits the website for this contact section”, then, on the browser’s bubble, “these need to be customized as well”); implemented, awaiting his eye

**Question.** The form fields showed the operating system’s thin caret and, on an empty submit, the browser’s grey “Please fill out this field.” bubble. Neither belongs to the system, and neither can be styled.

**Options considered.**
1. `caret-color: var(--accent)` only. The one native caret property; still a 1px line.
2. A custom mouse pointer over the section. Read “cursor” as the mouse. Rejected: his screenshot shows the text caret in the Name field, and a pointer cursor image would be the first non-native pointer on the site.
3. Hide the native caret and draw the site’s cursor block at the insertion point; replace the native bubbles with notes in the label face. Chosen.

**Decision.**
- **Block caret.** `src/lib/caret.ts` is a Svelte action on each field: the native caret is transparent, and a `.cursor` block (8 wide, one line tall, in `--accent`, blinking on `--tick-cursor` while motion is on, still when it is off) sits where the insertion point is. Position comes from a hidden mirror of the field’s text up to the selection end with an inline-block marker one line tall, so it follows wrapping in the textarea and horizontal scroll in an input, and lands on the line box rather than the font’s content box. It shows only while the field has focus; visibility is driven inline, because Svelte prunes a `[hidden]` selector the template never sets and the global `.cursor` display rule would otherwise win.
- **Validation notes.** The form runs with `novalidate`; `required` stays on the fields for what it means. On submit each field is checked, a `.lbl` note chip in the accent appears under the ones that are wrong (“A name, please.” / “An address I can reply to.” / “That address doesn’t parse.” / “A line about what you’re building.”), the first of them takes focus, and the field carries `aria-invalid` and is described by its note. Typing in a field clears its note. Chips are 32 tall (16 label + 8 + 8), so the panel stays on the unit. Without JavaScript the form posts natively and the function’s `?error=invalid` path already answers.

**Consequences.** Contact block tops still 0 off the unit at 1440/1100/700/390. No POST leaves the page while a note is showing. Not done: live validation while typing (it would nag), and the caret in any other field on the site (there are none).

## 0093 — Toolbox as a second landing page

- **Date:** 2026-09-10
- **Status:** Implemented proposal, awaiting Timothy’s visual review.

**Direction.** Timothy asked to clean up the Toolbox page, make it distinct and interesting, and give it the clarity of a second landing page. He found the existing page cluttered and hard to follow, and suggested using components from the app to demonstrate the tools instead of relying on screenshots.

**Implementation choices.** A large blackletter hero on a shaded bands field introduces the product, followed by one four-tool selector and one interactive demonstration at a time. A short inverted workflow band links to CLI/MCP documentation, then an honest release-status section closes the page. Five raster screenshots leave the landing page; detailed tool pages and the catalog remain in place. The new headlines and condensed supporting copy are assistant proposals, not accepted copy decisions.

**Component reuse.** `AppToggle`, `PlateToggle`, and `SwatchDot` are copied from the actual app’s renderer UI. The website composes them into lightweight examples: logo treatments, palette/CSS selection, editable type, and a format/resize preview. It does not import Electron stores or the desktop export engine. Sample artwork is authored SVG/CSS; a visible note explains that exports happen in the app. The app source is untouched.

**Consequences.** The page is substantially shorter and presents one clear task at a time. Four tool detail links, the agents documentation, platform coverage, and the waiting-on-signing status remain available. The accepted site tokens and shared components are unchanged. This is a local refinement, not a release or deployment.

**0093 follow-up — 2026-09-11.** Timothy directed that the example logo read Acme and use pixel art to match the font. Applied to the wordmark, accessible label and output name. The assistant’s stepped A monogram replaces the curved acorn, on the same 3px desktop / 2px phone cell scale as the adjacent Jacquard lettering. Artwork remains a proposal for visual review.

## 0094 — Toolbox landing: polish pass on the four examples

- **Date:** 2026-09-11
- **Status:** Proposed. Assistant's refinement of 0093 on Timothy's “go through and refine these mocks/demos, and do an overall design review”. Committed and pushed in e7eacf6.

**Review verdict.** The 0093 structure holds: hero, one picker, one example, the inverted band, the release note. What was off was inside the example card, not the page. Kept as is: the hero and its route-local 258 ladder, the section head, the picker, the inverted band, the release section, all copy.

**What changed, and why.**

- **The card meets the picker's edge.** The example sat in a dithered wrap with 16px padding, so its right edge stopped 16px short of the picker's fourth button and its bottom row (also dithered) melted into the wrap. The wrap is gone: the card is now bar / plate / controls / dithered output row, flush with the picker, and the note sits under it on the page ground.
- **The lockup is centred.** The mark and word sat left-aligned inside a fixed 400px box centred in the plate, 21px left of centre. The box is now 358 (96 + 24 + the 237 of “acme.” at 129, +1 so the centred box lands on a whole pixel), the two items at its ends; `translateY(-4px)` keeps the block top on the unit inside the 352 plate, as before.
- **The A reads as an A.** The 0093 monogram was an arch with a small window. Redrawn on the same 32-cell grid with legs, a counter and a crossbar; still 3px cells beside Jacquard at 129 (43 cells/em), 2px on phones. Timothy's direction (Acme, pixel art matching the font) is unchanged; the drawing is still the assistant's.
- **The specimen is a specimen.** The alphabet was always Jersey regardless of the face chosen, and only two faces were offered. Now the four faces the site loads (Jacquard 24, Jersey 15, PARC Pixel Bold, Press Start 2P), each with letter / line / alphabet sizes from the cell table (129/86/43, 108/54/27, 110/41.25/27.5, 96/32/16) so every sheet is crisp; the Bold sheet is uppercase because the cut is caps-only (0078). The plate is `min-height` rather than a fixed height so the Jacquard sheet is not clipped. The line field uses the site's block caret (0092).
- **Convert shows a resize.** Half size dropped the poster from 224 to 192, a change nobody would notice. The poster is now authored at 256×320 and 128×160 (192×240 / 96×120 on phones), Jersey at 54 and 27, so both are whole cells and the half really is half. The “Example artwork / 01” tag in the poster and the vague “Resize preview” output label are gone; the output row names the file and its pixel size.
- **Rejected: scaling the poster with `transform` or `zoom`.** One drawing, two sizes, but a 0.5 scale puts the 12.5px label on quarter pixels and any other factor blurs the type. Two authored sizes cost six lines of CSS.
- **One cursor on the page.** The terminal's hand-made 8×24 block is the shared `Cursor` component (it blinks with the motion toggle), stretched to 24 by a route rule. The “Live preview” marker in the card bar is gone: Timothy, on seeing a first pass that made it a second blinking cursor, said too many were blinking at once and to keep only the terminal's and the status strip's. The specimen field's block caret stays; it only shows while the field has focus (0092).
- **Small things.** Swatch label colour by luminance instead of a hard-coded list of dark hexes; “Example / Lockup” names the tool instead of printing its slug; the lockup output row says Mono / Colour and adds “Reversed” on the dark plate; “colours” in the site's spelling; the logo carries `role="img"`.

**Consequences.** `pnpm check` 0/0, build passes, `toolbox-demo.mjs` 48 states pass, no overflow at five widths in both themes. `tools/review/toolbox-grid.mjs` (new) reports 0 block tops off the unit and 0 text boxes on fractional pixels for all four tool states at 1440/1100/900/700/390/320. Page heights: 2560 desktop, 3488 at 390. Not done: aligning the story column to the picker's first column (it is a third; the picker is quarters; “EVERYWHERE.” at 41.25 does not fit a quarter), and the About-tool pages, which were not in the brief.

## 0095 — Toolbox examples are the app's own screens

- **Date:** 2026-09-11
- **Status:** Proposed. Built on Timothy's direction; committed and pushed in e7eacf6. Supersedes the example-card work in 0094 (the page-level findings there stand).

**Direction.** After the 0094 polish Timothy said the mocks still did not look like the app, did not function like it, and did not abstract it in a way that showed what each tool does, so they added no value. He then sketched the answer himself: for Lockup show the file tree and the buttons that choose the output files; for Convert the compression slider and the file-type selectors; "stuff like that". The assistant had reached the same place from the app's source and screenshots: the app is a canvas on a dither mat beside a rail of `LABEL … [ON]` rows and yellow chips, with a path strip and an export action, and everything it does is in-to-settings-to-out. Codex's demos were a bar, a plate and a row of loose controls.

**Choice.** Each example is now a miniature of that tool's real screen, using the app's own blocks (copied into `demo.css`) and, where a number or a text appears, the app's own logic (ported into `plan.ts`):

- **Lockup** is steps 02 and 03 of the wizard. The rail's Web / Print format chips, Color / Black / White treatments and Large / Medium / Small sizes drive a live file count in the readout (37 files with everything on, from the app's export plan for one version without Pantone names), and 03 Review shows the exact folder tree the export would write, expandable, with the colourway swatches on the treatment folders. The package name is editable and renames every file.
- **Palette** has the colour rows (swatch, hex, name, remove, add), the four output toggles, and the files list. Each file previews in the stage: the CSS, SCSS and tokens text is generated by the app's exporters, the swatch sheet is the app's client-deck page drawn in HTML, the ASE shows its swatches and byte size. The artwork is a poster composed from the palette, so editing a hex recolours it.
- **Specimen** offers the app's two templates. Brand sheet: title, sample line, and three roles each with a typeface select over the four site faces and an L / M / S size from that face's cell table. Specimen: one family, its characters and a size ladder.
- **Convert** shows two authored posters in the app's stack rows with the formats chips, the compression slider, the longest-edge chips and the notes. The outputs are real: the browser encodes each poster at the chosen settings (canvas, as the app does for PNG / JPEG / WebP) and the sizes and percentages are measured; TIFF and PDF are computed the way the app's writers lay them out.
- Every screen ends in the app's Destination row and a disabled Export, which is the app's own state before a folder is chosen. The note under the card says exporting happens in the app.

**Rejected.** Screenshots (0093 already retired them: static, and out of date the moment the app changes). Faking Convert's numbers (the app measures; so does the page). A Lockup padding slider: no scale of the pixel lockup other than 1× and 2× is crisp, so the slider would blur the mark. Rail narrower than the app's 376: the settings rows wrap or truncate below it; the rail is the app's width and the stage takes what is left.

**Grid and width rules learned.** The tilde in PARC Pixel Regular has a fractional advance at 12.5px (6.76), so nothing may follow `~/…` on the same line by flow; the readout's count is pushed right with `margin-left:auto` and the path is what shrinks. The ellipsis is 12.5 wide, same rule. A row that wraps its chips grows by 32 + 8, so the wrapped chip gap is 8 and the row top-aligns. Buttons that could shrink in a narrow stage are `flex:none` and their row wraps. The wizard's three steps take their own toolbar row below 1100 and lose their words below 420.

**Also fixed on the way.** The hero "toolbox." at 258px is 822 wide and was clipped by the band between 700 and about 890px; it now steps to 172 below 900 like the site's display ladder.

**Consequences.** `pnpm check` 0/0; build passes; `toolbox-demo.mjs` (rewritten for the new screens) passes 48 tool/theme/width states with keyboard selection, live counts, tree, file previews, template switch and measured sizes; `toolbox-grid.mjs` reports 0 block tops off the unit and 0 text boxes on fractional pixels across 24 states; `toolbox-landing.mjs` no overflow at five widths, both themes. Page height 2608 at 1440, 3968 at 390. The four About-tool pages still carry the app screenshots and were not touched.

**0095 follow-up — 2026-09-11.** Timothy: clean up the mock interfaces, Convert especially, too much explanatory copy. Removed Convert's three notes (the formats line, the compression line, the transparency line) and its dead Add images / Remove all row; the output details on Palette's four toggles (Variables, JSON, Adobe swatches, PDF / PNG); Specimen's PDF / PNG line; and shortened the page note under the card to “Exporting happens in the app.” The settings speak for themselves.

## 0096 — The command line and MCP page, restructured

- **Date:** 2026-09-11
- **Status:** Proposed on Timothy's “layout wise this looks pretty bad”; committed and pushed in e7eacf6.

**What was wrong.** A seven-line 54px lead with nothing beside it, then a body paragraph; sections on a third / two-thirds grid with the heading alone in the third and everything else stacked in one long column on the right; “Three machine modes” running labels, code and prose together in that column; a one-sentence section (“One rule for output”) at the end.

**Choice.** The tool page's shape. The head is a two-column intro: a one-sentence lead and the body on the left, the three binary paths as meta on the right. Every section keeps the third / two-thirds split (the commands need the width) but the third now carries the explanation under its heading, and the two-thirds carries only the material: code, or code and the rules. The three machine modes are three sections, List / Run / Serve, each labelled “Machine mode 0n”. The five rules and the output rule are one two-column definition list under the commands (Arguments, Paths, Lists, Switches, Output, Exit codes). The title steps 82.5 / 55 / 41.25 so “Without the window” holds one line on desktop. Copy is unchanged apart from one added lead-in per section.

**Consequences.** 3432px tall at 1440 (was 3968). No block tops off the unit and no overflow at 1440 / 1100 / 900 / 700 / 390 / 320.

**0096 follow-up — accuracy and completeness, 2026-09-11.** Timothy: make sure it is accurate and shows everything people might need in the right spot. Checked against the app's `docs/AGENTS.md`, `src/main/cli.ts`, `src/main/index.ts`, `src/main/mcp.ts` and `src/shared/toolCatalog.ts`.

- **Wrong, fixed.** The first command read `toolbox # what tools exist`. The parser treats no arguments as a normal launch (it opens the app, as a double-click would); listing is `toolbox list` or `toolbox help`. The app's own AGENTS.md carries the same wrong line; the site follows the code. Timothy may want to fix the app doc.
- **Missing, added.** `toolbox help` and `toolbox describe <tool>`; the from-a-checkout commands (`npm run build`, `npx electron out/main/index.js`); `longestEdge` in the `--run` example, as the app doc has it; a failure result (`ok: false` with `error`, exit 1); that MCP keeps stdout for protocol traffic and logs to stderr; that `.mcp.json` can live in the user config; `--json` as its own convention.
- **The options.** A new section lists every flag each tool takes, with choices, defaults and which one takes bare arguments, exactly as `toolbox <tool> --help` prints them. The params are copied into `src/lib/toolbox.ts` beside the summaries (same rule: the site cannot describe an option the binary does not have) and rendered by `src/lib/components/toolbox/Options.svelte`, flag left, description right. The same list now sits in each tool page's “Without the window” section under its example command, so a person reading about Lockup sees Lockup's flags there.
- **Checked and already right.** Binary paths, the PATH link, the four example commands, the conventions, the exit codes, the result shape, the MCP config.

Grid clean and no overflow on the agents page and the tool pages at 1440 / 1100 / 900 / 700 / 390 / 320. Agents page is 6320px at 1440 with the options in.

## 0097 — Buttons centre their ink

- **Date:** 2026-09-11
- **Status:** Proposed on Timothy's “go through all the buttons and make sure the text inside is actually centred”; committed and pushed in e7eacf6.

**Finding.** A new audit, `tools/review/buttons.mjs`, screenshots every button-like element on every route at 1×, takes the pixels in the text's colour as the ink, and compares the gaps above and below it (and left and right for chips and centred blocks). 172 of 178 buttons were off at 1440, all by the same cause: PARC Pixel Regular at 12.5 sits 1px high in its 16px line (2 above the caps, 4 below) and Press Start's arrow the same (0 and 2), and both leave a 2px trailing bearing. Equal padding therefore puts the text 1px high and 1px left. The Toolbox picker cards, a label over a display line, were 3px high.

**Choice.** Correct it in the padding of every button-like block, one pixel more above than below and two fewer on the right (9/7 for 32px boxes, 17/15 for 48, 25/23 for 64, 27/21 on the picker), so the box heights stay what they were and nothing around a button moves. Blocks that hold a 16px non-text item in the same line (the hero hint's arrow, the swatch dots in the demo's settings rows) get that item nudged 1px back up. The two grid audits now skip a button's descendants, since that text is a pixel down by design.

**Rejected.** Rebuilding PARC Pixel with the glyphs half a cell lower: it would centre every label on the site at once, but it moves every label, not only the ones in buttons, and it cannot fix Press Start, which is Google's. Fixing the status strip and other label rows: not buttons, not asked; the same offset is visible there and can be a later call.

**Consequences.** At 1440, 9 of 178 remain flagged and none is a button off centre: the home footer rows and the Add colour button are audit false positives (a full-width row; a plus sign in a different colour from its label), the rest are descenders and the ampersand. At 700 and 390 the same, plus the wrapped chip rows in the Lockup rail, which top-align by design (0095). The contact form's Send block had its own phone padding and was corrected with the rest. `blocks.mjs` now waits for the fonts before measuring (a cold server had it measuring fallback metrics). Site-wide block audit and the Toolbox grid audit clean; the 48-state Toolbox check passes.

## 0098 — Smooth scrolling, the native kind

- **Date:** 2026-09-11
- **Status:** Proposed on Timothy's “can we add some form of smooth scroll to the site?”; committed ahead of the tactility pass (7fe6a00) so the pass could build on it, and accepted with it on 2026-09-11.

**Options.** (a) Native `scroll-behavior: smooth` on the root, so in-page jumps ease: the Toolbox hero's “Explore the tools”, and any hash link. (b) An inertial scroll library (Lenis and its kind) that takes over the wheel and eases every scroll.

**Choice.** (a), gated by the site's motion toggle: `:root:has(.site.motion){scroll-behavior:smooth}`, so Motion [off] (and the reduced-motion preference it follows by default) means instant jumps. Route changes are excluded: SvelteKit resets the scroll position on navigation, and with the root set to smooth the new page slid up from wherever the old one was scrolled, so the layout switches the root to `auto` in `beforeNavigate` when the pathname changes and clears it a frame after `afterNavigate`. The skip link already scrolls instantly on its own.

**Rejected.** (b): the ease parks the page on fractional scroll positions, which blurs bitmap type mid-motion on exactly the site built to keep every pixel whole; it fights trackpads and screen readers; and it would be the site's first runtime dependency. If Timothy wants the inertial feel anyway, it is a separate decision with those costs named.

**Consequences.** Measured with motion on: the hero jump is at 86px after 80ms and lands on the target at 680; a nav click while scrolled is at 0 within 40ms with the behaviour restored to smooth afterwards; the jump still eases after a navigation. With motion off every position is instant. No layout change.

## 0099 — Press states: the pressed surface is the accent

- **Date:** 2026-09-11
- **Status:** Timothy approved the tactility pass as a list (“what else can we do to really refine the tactility and visual polish of the site?”, nine items); the reading of each item is mine. Accepted by Timothy on 2026-09-11 (“ok commit it all and push”), with the rest of the tactility pass.

**Context.** The site had no `:active` state anywhere. Hover is the foreground colour everywhere (a block lights to `--fg` with `--paper` type), the pointer's arrival was answered, the press was not: between mousedown and the navigation the block sat in its hover colour, which is a browser default, not a choice.

**Options.** (a) Invert to the accent: every block goes `--accent` / `--on-accent` while pressed. (b) Displace one cell down (`--nudge`), the button sinking. (c) Both, by block. (d) A darker hover colour, as most sites do.

**Choice.** (a), one rule in `blocks.css` and its echoes where a route or the Toolbox demo owns the hover: hover lights to the foreground colour, press lights to the accent, whatever the block's rest colour. The primary blocks (`.cta`, `.cta-row`, the active nav item, the chosen chip) rest in the accent already, so their press reads as the same sequence from the visitor's side — white on hover, yellow on press — and the pair is the same on every control. It is a colour, not a move, so it is on with Motion [off] and nothing reflows or lands on a fractional pixel. Text-only links (`.quiet-link`) have no box to fill, so the press draws the block a cell around them with offset shadows (all four sides, or the sides only for the padded variant, which has its rows); cards and Work rows press their mat, the 16px dither going solid yellow. The Toolbox demo's settings rows take the cell at their sides into the rail's padding the same way. `tools/review/tactility.mjs` holds the mouse down on seventeen controls across the routes and reads the ground under it: all seventeen are the accent.

**Rejected.** (b): a whole-cell drop on a 32px button is a quarter of its height, and the hover on `.cta` already displaces a cell sideways; two displacements on one block is a wobble, not a press. (d): the site has three colours and no darker yellow; a fourth colour for a state nobody names is the wrong kind of subtle.

**Consequences.** Every button, link, chip, nav item, footer toggle and demo control now has a press. The demo's rows diverge from GRIDFORM Studio's, which has no press states yet; the app should take the same rule.

## 0100 — Theme flip as a dither wipe

- **Date:** 2026-09-11
- **Status:** Accepted by Timothy on 2026-09-11 (“ok commit it all and push”), with the rest of the tactility pass.

**Context.** The theme toggle was a hard cut: every colour on the page flipped in one frame. The site has a grammar for how things appear — the checker, the cell, the step — and the flip did not use it.

**Options.** (a) The View Transitions API with the browser's cross-fade. (b) The API with the site's own animation: the new page arrives through a stepped dither mask. (c) Fake it with an overlay element and CSS. (d) Leave the cut.

**Choice.** (b). `toggleTheme` runs the flip inside `document.startViewTransition` with `.vt-theme` on `<html>` for its length; `base.css` cancels the browser's fade and blend (`::view-transition-image-pair(root){isolation:auto}`, no `mix-blend-mode`, no animation on the old snapshot) and gives the new snapshot `dither-in`: three whole steps, coarse to fine — one pixel in four at 8px, two in four at 4px, three in four at 2px, then all — with `steps(3)` so exactly those three frames are sampled and nothing eases. One step is `--step` (70ms, the Decode cadence, now in `primitives.css` beside its JavaScript twin), so the wipe is 210ms. The flip itself moves inside the callback, because the canvases redraw on `theme.light` and must read the new `data-theme`. Without the API, or with Motion [off], it is the same hard cut as before. The keyframes are one pair, `dither-in` / `dither-out`, and 0101 and 0104 reuse them: every arrival on the site comes through the same three frames.

**Rejected.** (a): a cross-fade is the one kind of motion the site refuses — a continuous blend that sits every pixel on an in-between colour. (c): an overlay cannot show the new page under a mask without the API's snapshots; it would fade or wipe a flat colour.

**Consequences.** The pass's review script pauses the transition's animations and seeks them to 10, 80 and 150ms; the three frames are the three masks (`tools/review/out/tactility/theme-*.png`). Safari and Chrome have the API; Firefox gets the cut. Pointer events are blocked for the 210ms, as with any view transition.

## 0101 — Images arrive through the dither

- **Date:** 2026-09-11
- **Status:** Accepted by Timothy on 2026-09-11 (“ok commit it all and push”), with the rest of the tactility pass.

**Context.** A lazy image (a Work cover, a study gallery, a Toolbox screenshot) popped in whole when it loaded, on a page where everything else steps.

**Options.** (a) The `dither-in` mask on the image when its load event fires. (b) A blur-up or fade. (c) A low-resolution placeholder. (d) Nothing.

**Choice.** (a). `Picture.svelte` listens for `load` on an image that is not already complete at mount and adds `arrive`; `.motion img.arrive` runs `dither-in` once, 210ms, forwards. An image complete at mount — cached, or decoded before hydration — is simply there, so a return visit or an eager hero never flashes. Convert's thumbnails in the Toolbox demo, which are built on a canvas and inserted when encoded, run the same animation on insertion. Motion [off]: no animation, the image appears as before.

**Rejected.** (b) and (c) for the reason 0100 gives: a blur is every pixel wrong at once. (d): it was the most visible pop left on the site.

**Consequences.** Covers were held back 400ms in the review and their animation caught: 210ms, three frames (`image-*.png`). No layout change: the figure's height is set from its width before the image loads (0089).

## 0102 — The readout acknowledges navigation

- **Date:** 2026-09-11
- **Status:** Accepted by Timothy on 2026-09-11 (“ok commit it all and push”), with the rest of the tactility pass.

**Context.** The status strip's path (`~/tim/work`) is the readout's one line about where you are, and on a route change it swapped in a frame while the page's title decoded beside it.

**Options.** (a) Decode the whole path. (b) Decode only the route part, after a fixed `~/tim/` (or `~/…/` on phones). (c) Type it out with the strip's cursor. (d) Leave it.

**Choice.** (b). The prefix never changes, so decoding it would be noise; the route part is a `Decode` in scramble mode at `STEP_FAST`, so `work/parc` settles in under half a second and the short path's single segment sooner. `Decode` gained the one thing it lacked: a changed `text` decodes again (with motion off, or off screen, it is simply shown). That also covers a study's title when Next goes from one study to the next through the same page component, which kept the old word before.

**Rejected.** (c): typing from empty re-types the prefix every time and hides the path for the length of the typing; the scramble keeps the width and the reader's place.

**Consequences.** The strip stays 32px with the Decode inline (its box is the same Press Start line, 16px, measured). The path scrambles once on first load, as every Decode on the site does when it enters the viewport.

## 0103 — A pixel cursor over the field

- **Date:** 2026-09-11
- **Status:** Accepted by Timothy on 2026-09-11 (“ok commit it all and push”), with the rest of the tactility pass.

**Context.** The ASCII field answers the pointer with heat and a click ring, but the pointer over it was the operating system's arrow.

**Options.** (a) A bitmap crosshair from `cursor:url()` on `.band` only. (b) The same site-wide. (c) The CSS `crosshair` keyword. (d) A JavaScript cursor following the pointer.

**Choice.** (a). `tools/cursor/make.mjs` draws a 16px crosshair on the 2px pixel — seven cells across, open in the centre so the cell under the pointer stays visible — one file per theme in that theme's foreground colour, at 1× and 2× through `image-set()`, hotspot 7 7. It applies to `.band` alone: the fields are the interactive surfaces, and links, buttons and form fields inside a band keep the browser's hand and I-beam through the cascade. Site-wide it would be a novelty cursor over body copy.

**Rejected.** (c): the keyword is a thin anti-aliased hairline in every OS, the one thing the site never draws. (d): a DOM cursor lags the real one by a frame and vanishes under iframes and selects; `cursor:url()` is the browser's own pointer, on time.

**Consequences.** Four PNGs in `static/cursor/` (131–161 bytes each). Firefox and Safari take `image-set()` in `cursor` too; the plain `url()` line is the fallback.

## 0104 — Route change through the field

- **Date:** 2026-09-11
- **Status:** Timothy approved the item with the note that it is a taste call and should stay to one beat. Accepted by Timothy on 2026-09-11 (“ok commit it all and push”), with the rest of the tactility pass.

**Context.** A navigation between pages was a hard swap; 0098 had already made it instant rather than scrolled. Given 0100, the site now has a way for one page to leave and another to arrive.

**Options.** (a) The old page dithers out to the field, the new page dithers in from it, in view transitions on `onNavigate`. (b) The new page dithers in over the old, as the theme does. (c) Nothing.

**Choice.** (a), because it gives the field its beat between pages: the old snapshot runs `dither-out` (three steps), the `::view-transition` ground under it is the texture's own 16px checker in `--field-ink` on `--paper` — the same pattern the fields show before a canvas draws — and the new snapshot runs `dither-in` after it. Steps are `--step-fast` (55ms), six in all, 330ms; two slow ticks of the ambient field. The new snapshot is live, so the new page's Decode runs under its mask and the readout (0102) is already scrambling as it arrives. Hash jumps on the same path are excluded, as is anything with Motion [off] or no API. A first version filled the new snapshot's first step during its delay through `animation-fill-mode:both`, so the new page showed at a quarter while the old was still leaving; it is now masked away as a base style and fills forwards only.

**Rejected.** (b): it makes a route change look like a theme change; the field between is what says a page has been left. Anything longer than the beat: Timothy's condition, and a route change is the most frequent transition on the site.

**Consequences.** The review seeks the transition to 10, 100, 200 and 300ms: old at three quarters, old at a quarter over the checker, new at a quarter over the checker, new at three quarters (`route-*.png`). Pointer and keyboard are held for the 330ms. Hover-preloading (`data-sveltekit-preload-data`) stays, so the data is usually there before the wipe ends and the new page's snapshot is complete.

## 0105 — Scroll in the readout

- **Date:** 2026-09-11
- **Status:** Accepted by Timothy on 2026-09-11 (“ok commit it all and push”), with the rest of the tactility pass.

**Context.** The status strip reports the path, the place, the coordinates, the clock and SYS.OK — everything about the session except where in the page you are.

**Options.** (a) The scroll offset in cells of the unit, four digits, after the path. (b) The current section's id, as a fragment on the path. (c) A percentage. (d) Nothing.

**Choice.** (a): `+0128`, the page offset over 8, floored, zero-padded; five Press Start characters, read on the same passive scroll listener the collapsing header uses and after every navigation. It goes after the path because it is about the document, not the clock. It fits every step of the strip's shedding (0072) and is never shed: at 390 the short path plus the readout ends 118px short of the edge; above 1100, on the two studies with the longest slugs, the path loses up to 48px more to it than it did before, and the path is already the item that clips there.

**Rejected.** (b): the pages have few ids and the sections none, so it would need ids and an intersection observer on every page for a line that changes rarely. (c): a percentage is not in cells and reads as progress, which a portfolio page is not.

**Consequences.** With smooth scrolling on (0098) the number rolls through the jump; with motion off it steps as the page does — it is data, not motion. Capped at 9999 cells (80,000px), which no page approaches.

**Correction, the same night, on the live site.** The estimate above was wrong at exactly 1440: the full strip with the longest slug needed 1,360px before the readout and fits 1,440; the readout's 80px (five characters and a gap) pushed it to 1,472, so `do-androids-dream` and `jade-aesthetics` clipped mid-word on a 1440 screen, which 0072 had ruled out. The clock's new zone prefix (43a7978, another session's commit: the visitor's zone, up to `GMT+9`) adds up to 48px more. Fix: the path ends in the strip's own `…` (`text-overflow: ellipsis` on `.path-text`, with the Decode set inline there, because Chrome clips an inline-block whole rather than ellipsizing into it): `~/TIM/WORK/DO-ANDROID…` at 1440. Between 1100 and about 1300 a long slug with a long zone is down to `~/TIM/…`; that range was already tight before tonight and the four breakpoints (0075) leave no step there. If it matters, the coordinates are the item to shed next — 18 characters of decoration — and that is a separate call.

## 0106 — One focus ring, in the accent, on either ground

- **Date:** 2026-09-11
- **Status:** Accepted by Timothy on 2026-09-11 (“ok commit it all and push”), with the rest of the tactility pass.

**Context.** `base.css` drew the focus ring in `currentColor`, the contact form in `--accent` at offset 0, the Toolbox demo in `--fg` and `currentColor` by control: four rules for one thing. And the accent ring had a contrast problem the type had already solved: yellow on the white ground is 1.3:1, which is why 0075 made `--accent-text` deepen on the light theme — but the contact form's fields sit in the ink panel, which on the dark theme is *white*, so their yellow ring sat on white there too.

**Options.** (a) One rule in `--accent-text`, and a token for the accent as type on the other ground. (b) One rule in `currentColor`. (c) One rule in `--accent` and accept the contrast on the panels. (d) A two-colour ring.

**Choice.** (a). `:focus-visible{outline:2px solid var(--accent-text);outline-offset:2px}` and nothing else. A new semantic token, `--accent-on-fg`, is the accent as type on a `--fg` panel — the other ground, so the other value: `--yellow-deep` on the dark theme (the panel is white), `--yellow` on the light (the panel is ink). The four panels on the foreground colour (`.who`, `.machine`, `.contact-note`, `.code`) set `--accent-text` to it locally, which puts the ring right and fixes two things that were wrong for the same reason: the contact note's LinkedIn link lit yellow on white on hover, and the Toolbox machine panel's link had been given an underline instead of the accent to avoid exactly that. The demo's rings follow the rule.

**Rejected.** (b): the ring should say “the system is listening”, which is the accent's job (cursors, the active item, the action blocks). (c): a failing ring is not a ring. (d): the site draws in one colour at a time.

**Consequences.** Measured through the keyboard in both themes: on the paper the ring is yellow (dark) / deep yellow (light); in the ink panel, on a field and on the quiet link, deep yellow (dark) / yellow (light); 2px, offset 2, on the panel not the field. The demo's `.field:focus` keeps its offset 0 (the field's own baseline is the dither) and only changes colour. GRIDFORM Studio should take `--accent-on-fg` when it takes the rest.

## 0107 — The page scrollbar, in the system

- **Date:** 2026-09-11
- **Status:** Timothy's own addition to the list (“a custom scrollbar”). Accepted by Timothy on 2026-09-11 (“ok commit it all and push”), with the rest of the tactility pass.

**Context.** The one piece of chrome on the page that was still the operating system's.

**Options.** (a) Style the native scrollbar: `::-webkit-scrollbar` pseudo-elements, `scrollbar-color` for Firefox. (b) A JavaScript scrollbar. (c) Hide it. (d) Leave it.

**Choice.** (a). A 16px track on the card dither over the paper; an 8px thumb in `--fg` inset 4px each side — the site's cursor block, tall — that goes to the accent when hovered or pressed (0099); square corners, no buttons. Native behaviour is untouched: wheel, trackpad, keys, drag. Firefox has only `scrollbar-color`, so it gets the thumb in `--fg` on a flat track at the dither's average (14% of `--fg` over `--paper`); `scrollbar-color` is set only where `::-webkit-scrollbar` is unsupported, because Chrome ignores the pseudo-elements once the property is set.

**Rejected.** (b): the one runtime dependency 0098 refused, and it breaks every native scroll behaviour. (c): it hides the page's length.

**Consequences.** The one real cost: any styled scrollbar is a classic scrollbar, so on macOS with overlay bars the page loses 16px of width to it on every platform now (1440 → 1424, still on the unit). The layout is in percentages and units, so nothing else moves; the ASCII fields size to their host. The headless review browsers hide scrollbars, so the audits are unaffected. `.code`'s horizontal bar gets the same treatment at 16px tall.

## 0108 — The field's yellow is the brand yellow in both themes

- **Date:** 2026-09-11
- **Status:** Accepted. Timothy, with the Scroll chip's yellow beside it: “our yellow for the bg textures is different in light or dark mode. make it the same as this even in light mode.” Committed with the tactility pass.

**Context.** Since 0091 each field mode draws one thing in `--accent-text` — the rain's droplet, the scan line, a crest, the densest cells, the pointer's heat — and `--accent-text` deepens to `--yellow-deep` on the light theme (0075), because that token exists for *type* on the white ground, where the brand yellow is 1.3:1. So on the light theme the fields lit olive while every accent block on the page stayed `#f2d600`.

**Options.** (a) The field reads `--accent` instead of `--accent-text` in `Ascii.svelte`. (b) `.band-bg` sets `--accent-text` to `--accent` for its subtree, in the site's CSS. (c) Leave it.

**Choice.** (b): one declaration on `.band-bg` in `layout.css`. `Ascii.svelte` is the same file as GRIDFORM Studio's and stays untouched; the site decides what the token means inside a field, which is what the token layer is for. The field is decoration, not type: its accent is meant to read as a few light points on the ground, and the contrast rule that deepens type does not apply to it.

Seeing it, Timothy asked for “slightly darker”. Five candidates were rendered on the light hero, each a step down in oklch lightness at the brand hue and chroma (`#f2d600 #e5c900 #dbbf00 #d1b500 #c8ac00`); I proposed `#dbbf00`, two steps down, as darker without turning to mustard, which I said `#d1b500` begins to; Timothy chose the bottom one, `#c8ac00`, four steps down — his call, the deeper field is the look he wants on the light ground. It is a primitive, `--yellow-field`, and the semantic token is `--accent-field`: the brand yellow on the dark theme, `--yellow-field` on the light; `.band-bg` points `--accent-text` at it.

**Rejected.** (a): a component change for a site policy, and a divergence from the app. (c): the olive was the one place the brand colour changed with the theme.

**Consequences.** Measured on the built site at 1440, motion off, before the darkening: Home and Toolbox bands drew the identical count of `#f2d600` pixels in both themes (15,716 and 16,248), so the swap was exact; Contact's band 44,540 light against 45,884 dark, the difference being the signal glyph and the label type inside it, which still deepen as type should. After it, the same cells draw `#c8ac00` on the light theme and no `#6f6200` is left in a field. The share-image route renders dark and is unaffected.

## 0109 — The status strip's clock is the visitor's

- **Date:** 2026-09-11 (committed 23:24 as 43a7978 from a parallel session; logged 2026-09-12 on Timothy's “log it as 0109”)
- **Status:** Accepted. Live.

**Context.** The strip's clock was Denver's, formatted in `America/Denver` with a hard-coded `MT` in front of it, alongside `Denver, CO` and the coordinates. Three items said the same place. The change was made in another Claude session in this checkout while the tactility pass was being built, with the reasoning in its commit message: the same rule the Toolbox app's readout already follows.

**Options.** (a) Keep Denver's clock: the strip is the studio's terminal. (b) The visitor's local time, led by their zone's generic short name where English has one (`MT`, `PT`), otherwise the offset (`GMT+9`), re-read on the minute so a zone change mid-visit is caught. (c) The visitor's time with no zone.

**Choice.** (b). `Intl.DateTimeFormat` with no `timeZone` gives the visitor's clock; `zoneName()` asks for `shortGeneric`, then `short`, and takes the first answer of five characters or fewer, so `MT`, `PT`, `CET`, `GMT+9` and `GMT+5:30` — no: that one is eight and is skipped — while long names never widen the strip. Denver stays as the city and the coordinates: the strip now reads as *where I am* and *when it is for you*, which is what a session readout says.

**Rejected.** (a): a clock the visitor cannot use is decoration twice over, and the place is already said twice beside it. (c): a bare time with no zone reads as the site's, which is the ambiguity (b) removes.

**Consequences.** The clock item grows from a fixed eleven characters to as many as fourteen, 48px more; measured on the live site (0105's correction) the strip holds 32px with no overflow in Denver, Tokyo, Kolkata, Berlin and Los Angeles at 1440, 700 and 390, and the path's new ellipsis absorbs the loss on the longest slugs. Before JavaScript runs the clock reads `--:--:--` with no zone. The share images (0084) render the strip at build time in `America/Denver` and are unaffected.

## 0110 — Toolbox share images, rendered by the site

- **Date:** 2026-09-12
- **Status:** Proposed. Generated, verified, uncommitted; awaiting Timothy's eye.

**Context.** Since the Toolbox section landed (8d0cc9f, 0093–0097) its six routes — `/toolbox/`, `/toolbox/agents/` and the four tool pages — shared Home's share image, noted in `social.ts` as a stopgap. A link to a tool page unfurled as *i'm tim.* Timothy: "need to make new OG images for the new routes."

**Options.** (a) One Toolbox image for all six: the hero, reused. (b) Six compositions in `/og/[id]`, the way the studies have one each (0084): the landing's hero for `/toolbox/`, the agents head for `/toolbox/agents/`, a Work row per tool. (c) Hand-drawn posters per tool.

**Choice.** (b). The share route already renders a page's own blocks inside the real chrome, so each composition is its page at 1200×630: the Toolbox hero (bands field, seed 7, flipped, the top row, `toolbox.` at 258, the lead at the phone size 27/32 so the actions fit under it, the Explore button and the platforms); the agents page's label and head over the lead, then the landing's terminal plate reading `toolbox --mcp` with the cursor, inverted onto the field; each tool as the study row — the app's own screen (the page's `shot`) in the framed mat, the `[0n] / blurb` label in the accent, the name at 55 (dropping a cell if a word would not fit, the study rule), the catalog summary, and *About <tool>* as the quiet arrow. Image ids are `toolbox`, `toolbox-agents` and `toolbox-<slug>`, so a tool can never share a file name with a study. `socialPages`, the sitemap and JSON-LD already listed the routes; only the image ids changed. `verify.mjs` now checks all eighteen routes and that no two share an image.

**Rejected.** (a): a tool page's link should show the tool, as a study's shows the study. (c): 0082/0083 were rejected for not being the site; nothing is drawn by hand in the generator any more.

**Consequences.** Regenerating showed the strip's scroll readout (0105) had taken the room the Home path needed: `~/TIM/INDEX` was clipping to `~/TIM/IND…` in the stills, and `~/TIM/TOOLBOX` would too. A share image has no scroll offset, so the generator hides `.st-scroll` the way it freezes the clock; with it gone the four short paths (home, work, contact, toolbox) keep their coordinates and the fourteen long ones shed them, as the live strip does below 1100px. Tool labels wrap on `text-wrap: balance` so a two-line blurb never leaves one word alone. The eighteen stills, the story and the wide frame regenerated; `pnpm build && pnpm social:verify` passes on all eighteen. Evidence: `docs/iterations/pixel-v2/25-social-site/assets.json`.

## 0111 — The Lockup demo's mark is an anvil, aligned by ink

- **Date:** 2026-09-12
- **Status:** Proposed. Timothy's own edit, committed with 0110.

**Context.** The Lockup demo's example logo was an abstract 32-cell A beside "acme." in Jacquard. Acme is the anvil company, and the A read as a placeholder.

**Choice.** A 32×17 anvil drawn on the wordmark's own 2px pixel. The mark and the wordmark align by ink, not by box: "acme." at 86 is all x-height letters, ink rows 35–68 of the 88px line, so the anvil is 17 pixels tall (34px, the x-height), sits on the baseline and meets the x-height at the top. The logo's 238px width and the plate are unchanged.

**Consequences.** `tools/review/toolbox-demo.mjs` should be re-run before this ships with the next accepted pass.


## 0112 — Refine the site copy and document the app’s full headless controls

- **Date:** 2026-09-15
- **Direction:** Timothy asked for a complete copy pass, especially the project case studies and Toolbox docs on this site, to remove awkward and LLM-like writing. After the review identified missing CLI/MCP controls, he directed that both interfaces should accomplish the app’s work headlessly.
- **Implementation:** Rewrote the nine studies around concrete work and decisions; preserved personal details and attributed quotations. Removed unsupported outcome claims. Reworked Toolbox guides and added examples for structured colors, custom type roles, previews, and saved work. Option tables are generated from the app catalog. Small interface and metadata edits follow the same voice.
- **Status:** Assistant wording implemented under Timothy’s editing request. His request to update the release and push the site authorizes publication; it does not imply individual approval of every sentence.

## 0113 — Release Toolbox 1.1.0 for macOS and Linux

- **Date:** 2026-09-15
- **Direction:** Timothy requested updating the release and pushing it to the site, then explicitly discontinued Windows builds because he does not want to pay for signing.
- **Implementation:** Version 1.1.0, signed/notarized macOS and Linux downloads; Windows removed from current site downloads, setup instructions, packaging scripts, and CI. Historical 1.0.0 assets remain a record of that release.
- **Status:** Release and site publication authorized.


## 0114 — First Ledger role wording

- **Date:** 2026-09-16
- **Direction:** Timothy requested removing “Senior” and using “Brand designer” for First Ledger.
- **Implementation:** Both the project scope and case-study role now read “Brand designer”, previously “Senior brand designer”.
- **Status:** Explicit wording supplied by Timothy.

## 0115 — Align professional profiles

- **Date:** 2026-09-16
- **Direction:** Timothy specified FirstStrike as 2025 without duration, unified xrp.cafe to Founding Designer, agreed to “since 2019” for experience, and clarified Jade is ongoing freelance work on individual projects.
- **Implementation:** Updated project role/date/timeline copy and Jade introduction. Retained xrp.cafe cofounder status in its narrative. Corresponding résumé and LinkedIn changes are handled outside this public repository.
- **Status:** Explicit factual and wording corrections from Timothy; surrounding prose is assistant wording.

## 0116 — Private site analytics with email sign-in

- **Date:** 2026-09-17
- **Direction:** Timothy asked for an admin panel only he can access, showing Toolbox downloads by build and visits by page. He chose email sign-in instead of the suggested GitHub sign-in.
- **Implementation proposal:** Auth.js email links through Resend, owner email allowlist, Redis daily traffic aggregates, and GitHub release-file download totals. Public pages stay prerendered; dynamic admin/auth/analytics use Vercel server routes. Download clicks and file requests have separate labels. Daily visitor estimates are not represented as unique people over a longer period.
- **Status:** Implemented, checked and deployed. Timothy supplied three owner addresses and completed the service setup steps. Upstash uses the free plan with auto-upgrade disabled; existing Resend settings are reused. Server access and live counting pass; the real sign-in link successfully verified an approved owner account. Visual approval is not claimed.

## 0117 — Publish Toolbox 1.1.1

- **Date:** 2026-09-19
- **Direction:** Timothy requested building all supported installers and publishing them on the website after the Effect v3 backend migration.
- **Implementation:** Update the current release to 1.1.1 and derive installer filenames from the shared version. macOS and Linux each retain Intel/x64 and ARM64 downloads.
- **Status:** Release and site publication authorized. Verification evidence is recorded in the iteration log.

## 0118 — Facts for the hiring-fit pass

- **Date:** 2026-09-22
- **Direction:** Timothy answered the questions the three reviews of his brief raised (the reviews and his answers are filed privately beside the résumé source; 0115 keeps résumé and LinkedIn matters out of this public repository): the site keeps “Timothy Ali”, his first and middle name, and the fuller name on his other materials is equally accurate; for the PARC rebrand he showed the team the logo and asked them to trust him, and an earlier direction the team did not agree on was set aside; freelance inquiries stay alongside full-time roles.
- **Implementation:** The PARC study's decision paragraph is rewritten from his account; the earlier direction's artwork can join the study when he supplies it. Contact keeps “building.” and adds the full-time line. The private materials follow the same answers.
- **Status:** Facts are Timothy's; the wording is the assistant's.

## 0119 — Jade Aesthetics replaces First Ledger in the selected four

- **Date:** 2026-09-22
- **Direction:** Timothy: “i think jade probably makes more sense and showcases more.” The assistant had proposed the swap so the top four cover both tracks (brand and web) and break the run of three XRP Ledger projects; Astra had suggested moving Do Androids Dream up, the Opus review FirstStrike or Jade.
- **Implementation:** `tier` flags and order in `src/lib/work.ts`: PARC, Jade Aesthetics, xrp.cafe, Do Androids Dream, then First Ledger as index entry 05, FirstStrike 06, Sonde 07, PARC Website 08, Pocketwatch 09. First Ledger keeps its full study. The share images regenerated for the new numbers.
- **Status:** Timothy's pick.

## 0120 — Brand and web, not product

- **Date:** 2026-09-22
- **Direction:** Timothy: “we can pivot to brand and web over product.” The Opus review had found “product” in every label (site descriptions, résumé title, cover letter, LinkedIn headline) against the brief's two tracks.
- **Implementation:** The hero role line (“Brand and web designer. Identities, motion, and websites built in code.”), the third chip “Web” so looks/moves/works maps to brand, motion, web, the page titles and meta descriptions, the JSON-LD job title, the Contact foot note, and the résumé titles “Brand and Web Designer” and “Web and UI Designer”.
- **Status:** Direction Timothy's; the lines are the assistant's drafts awaiting his eye.

## 0121 — PARC reaction quotes trimmed to two

- **Date:** 2026-09-22
- **Direction:** Timothy was ambivalent: the quotes are real community feedback, and he did not think a reviewer wincing matters much, but deferred to the assistant's judgement.
- **Choice:** Keep the block and the two readable quotes (RedHotDankMoist, @BrandoWoodz); drop the two slang ones. The PARC Website study keeps one. Attribution follows a slash, not an em dash.
- **Status:** The assistant's call under Timothy's delegation; reversible in `work.ts`.

## 0122 — The hiring-fit pass

- **Date:** 2026-09-22
- **Context:** Timothy's brief (`~/Downloads/Tim-Resume-and-Portfolio-Handoff.md`): no first-round interviews, materials should let a reviewer establish his role and fit quickly, preserve the personality. Three reviews agreed on the shape of the pass; they are filed privately beside the résumé source.
- **Choices (assistant proposals):** Home hero gains a role line and a status line with the résumé link under the name, and “Scroll” becomes “Selected work”, a link to the cards. The statement “Designer for teams that don't have one yet.” stays, with a companion sentence under it (“Your first designer, or your next one. Since 2019 I've shipped alongside founders, engineers, and artists.”). Each study opens with one lead paragraph, contribution first; PARC's origin story becomes its first block. Reading typography stays inside the pixel system: the lead at 54/72 (27/40 on phones), study paragraphs at 27/40 in a 64ch column, the body role unchanged elsewhere. A Team row in the study head where the data names collaborators. Contact says hiring or project, states the availability, and lists the résumé, the email and LinkedIn. Em dashes leave the copy: page titles use the slash the chrome already uses, quote attributions follow a slash, two Jade headings take a colon. The label “Resume” carries no accents because PARC Pixel has no É. The résumé is built privately outside the repo; only the phone-less copy the site links to, `/resume/Timothy-Ali-Resume.pdf`, is here.
- **Rejected:** A non-pixel reading face (Astra and the brief): it breaks the rule that every face is a bitmap sized to its cell (0046, 0078); leading and measure were tried first. Capping the hero height (Opus): the link matters more than the height. A résumé item in the numbered nav: it is a file, not a route.
- **Status:** Timothy reviewed the build on the preview the same evening and asked for everything to be committed and pushed; live from 2026-09-22. Evidence: `docs/iterations/pixel-v2/43-hiring-fit/`.

## 0123 — The study lead is body size

- **Date:** 2026-09-22
- **Direction:** Reviewing the PX-43 build, Timothy: the case-study top sections' “text is really big for the body copy.”
- **Implementation:** The lead paragraph on every study is 27/40 in a 64ch column at every width, the same as the reading paragraphs below it; PX-43's 54/72 lead is gone. Jersey 15 has no size between two cells (54) and one (27), so body size was the only step down inside the system. The meta column beside it is unchanged.
- **Status:** Timothy's direction; the size is the system's only option.


## 0124 / Apply the copy review across portfolio and application materials

- **Date:** 2026-09-22
- **Direction:** After reviewing the copy findings and shorter cover-letter drafts, Timothy: “go ahead and go with all your suggested edits”.
- **Implementation:** Replace the homepage companion and selected-work wording; repair and shorten Jade; trim the PARC and xrp.cafe endings and Sonde's backend inventory; broaden the contact field and validation note; label Toolbox's installer section Download. Tighten the two résumé summaries and long brand bullets, separate web-track platform context, link project names, and replace both cover letters with the approved drafts. The cover builder accepts an optional employer-fit sentence supplied for an individual application. The public phone-free résumé is rebuilt and synced. Existing confirmed facts and figures remain intact.
- **Layout correction:** Download uses the next whole-cell Jacquard step at the existing 420px breakpoint after the new word overflowed at 320px. Study leads retain Timothy's 27/40 correction (0123).
- **Limits:** No additional xrp.cafe interface scope or Pocketwatch interaction story invented. Those evidence gaps need project detail. Employer-specific interest is not invented in the reusable letters.
- **Status:** Copy edits explicitly authorized and implemented locally. Evidence: `docs/iterations/pixel-v2/44-copy-edit/`; private document baseline and verification remain beside the résumé sources. Pushed with PX-43 the same evening on Timothy's “commit and push it, everything”.

## 0125 — The PARC study shows the direction the team turned down

- **Date:** 2026-09-22
- **Direction:** Timothy supplied the artwork of the earlier rebrand direction (`PARCADE_LOGO.svg` in his PARCADE branding folder: The Nightclub, The Parcade and The Rowboat Club as black pixel wordmarks with one red icon each) and said it is “to be added to the case study”. It is not a live rename; the club site still says PARCade, After Darc and Clubhouse.
- **Implementation:** An “An earlier direction” block after “The world”: one paragraph in his account (around 2024, the branches, the team not agreeing, setting it aside) and the sheet rendered on white at 1600×1000 with a 2× companion, noted “Set aside, around 2024”. The decision paragraph in “Same people, better brand” keeps “This time I showed them the finished logo on its sign and asked them to trust me.” First written as a 2026 first pass; Timothy corrected the date the same evening (“probably from like 2024 ish”), so the copy hedges with “around 2024”.
- **Status:** Timothy's direction and artwork; the paragraph is the assistant's wording of his account. Reviewed on the preview and pushed the same evening.

## 0126 — One PARC study: the brand and the website together

- **Date:** 2026-09-22
- **Direction:** Timothy: “i think we combine the parc website and parc branding into one case study.”
- **Implementation:** The PARC Website study (index entry 08, `/work/parc-site/`) is folded into PARC. The merged study runs from the club's start through the earlier direction, the shipped logo, the system and the typeface, then the website in its own blocks (The website, The notch, Stats first, Gallery & Clubhouse, PARCade, Merch & community, In the wild, How it was built), ending with the reaction and one outcome list. The brand study's own site screenshots, which duplicated the website study's, are dropped with their 2× files; the website study's screenshots are trimmed to about half. Scope reads “Cofounder · brand & website”, the tools list both sides, the timeline notes the site's launch. `/work/parc-site/` and the older `/work/rowboat-racer/` redirect to `/work/parc/` in `vercel.json`. Eight studies remain, the index tier now First Ledger, FirstStrike, Sonde and Pocketwatch; share images regenerated for the new numbers; the review scripts' route lists drop the old slug.
- **Status:** Timothy's direction; the merged structure and the trimming are the assistant's choices. Reviewed on the preview and pushed the same evening.

## 0127 — The hero on a phone

- **Date:** 2026-09-22
- **Direction:** Timothy, from his phone on the live site: “This new hero doesn’t read great on mobile.” His screenshot (a 430px phone) showed the status wrapped to three label lines with a stray slash and an indented résumé link, the “Selected work” chip below the fold, and the strip's path clipped to “~/T…”.
- **Implementation:** On phones the hero is the small viewport less the 136px chrome (`100svh`, 80vh as the fallback), so the name, the role line, the status and the actions end at the fold. The résumé link leaves the status line and joins the “Selected work” chip in one actions row: under the text on phones, bottom right on desktop with the chip outermost. The status keeps two segments; at 480px and below (the one-line form needs about 464px) they stack as two lines and the slash between them is hidden. The strip sheds the clock at 480px instead of 420, so 430px phones keep their path.
- **Status:** Timothy's direction; the composition is the assistant's. Superseded the same evening by 0128, which keeps its hero height, actions row and clock breakpoint; pushed with it.

## 0128 — The hero is the terminal

- **Date:** 2026-09-22
- **Direction:** After the PX-47 rework, Timothy: “its still feels busier than i want it to be. it works on desktop because it doesnt take up a huge percentage of the screen. maybe the hero becomes a looping animation. hi. im tim. then the rest of the copy. then loop? so it feels more integrated instead of tacked on?” and then “basically it all gets integrated into the terminal style hero animation.”
- **Implementation:** With motion on, the name slot types “hi.”, holds, then “i’m tim.”; the line under it types the copy one line at a time behind the accent cell cursor (“Brand and web designer.”, “Identities, motion, and websites built in code.”, “Denver / remote. Open to full-time and freelance.”), holds, then both slots clear and the loop restarts. Only one cursor shows at a time: the name's em cursor until a line is typing, then the line's. The name slot backspaces before it retypes (“hi.” to “i’m tim.”, and the name at the end of the loop), on Timothy's follow-up; the line slot clears at once. The loop pauses while the hero is off screen. The label-face status line is gone on every width; the actions row (the “Selected work” chip and the résumé link) stays. Motion off, no JavaScript and the prerender show “i’m tim.” and the copy as one static paragraph, which is also what assistive technology reads (the animated slots are aria-hidden behind sr-only copies). `Decode` gained a `cursorSize` prop for the cell cursor. The typed line sits in a fixed two-line flex box so the field's knockout stays put as the words change.
- **Status:** Timothy's direction; the sequence, timings and copy lines are the assistant's. Reviewed on the preview, the typing fix verified, and pushed the same evening.

## 0129 — Review answers: the facts in the studies

- **Date:** 2026-09-23
- **Direction:** Timothy asked for a pass over the site, each case study, the résumés and the cover letters: “is there anything i can do to optimize or make the case studies better? content or layout wise.” The review (three read-only Opus reviewers and the assistant; filed privately beside the résumé source, 0115) raised questions only he could answer. His answers: Do Androids Dream? was a class project, and its audio is The Doors' “End of the Night”; of PARC's earlier direction, “we all agreed that it looked good but just didnt fit the vibe of thebrand. too serious/dark. not palyful enough”, and of the glyph counts, “count the glyphs yourself”; the main reason Jade left Framer “was for SEO not aesthetic reasons really”; FirstStrike Research is “just a blog”; Pocketwatch was shut down because “the project was too expensive to keep going”, and “we can keep pocketwatch”; the St. Jude figure is $33K; the FirstStrike business card “was just a mock”.
- **Implementation:**
  - Do Androids Dream?: the lead says it was a class project at RMCAD, a speculative sequence whose credits are for an imagined film adaptation (the credits name Villeneuve, Scott, Ford, Gosling and The Doors, and nothing said so); Role “Designer and animator”, Timeline “Class project at RMCAD, 2023”; the description says speculative; “Motion & pacing” says it was cut to “End of the Night” and plays silent here. The page plays a new file without the audio track and without the five black seconds at the end (`do-androids-dream-title-sequence-silent.mp4`, 41.25 s, cut with an AVFoundation passthrough export, no re-encode); the original is untouched in `static/` until Timothy decides.
  - PARC: the earlier direction gives the team's reason in his words, and the oar is no longer called red. The typeface: 56 glyphs in each weight (counted from the release fonts in his PARC brand folder; lowercase keys type the capitals), 29 glyphs placed by hand across the family and four days from first glyph to family (both from his own typeface notes), with the unreadable 2 as the reason for the pixel editor. The website: the home page opens on the paper card, as on parcxrpl.com and in the screenshot beneath; the inner pages open under the canopy with a hanging sign, as his site notes describe.
  - Jade: the rebuild is “about search, not looks”; the type is named from the live site (Space Grotesk headings, Sora text); the Dream Avenue claim and the “serif” in the hero alt are gone.
  - FirstStrike: a blog, not a company. Pocketwatch: closed, in the past tense, without the Live row (pocketwatch.io answers 404), ending on its launch with Stripe billing and its shutdown in 2026. xrp.cafe: the VeSea event raised $33K for St. Jude. Sonde: past tense throughout. First Ledger: the typeface named from his guidelines (Helvetica Neue Extended); “unhurried” (against the Fast pillar) becomes “dependable”.
  - First Ledger and xrp.cafe each end with one “For scale” sentence carrying the platform figures Timothy confirmed on 2026-09-22 as company scale, never as his outcome (the résumé's framing).
- **Status:** Facts Timothy's; the wording, and putting the platform figures on the site, are the assistant's. Committed on Timothy's word on 2026-09-28 (“commit px-49”). The business card image is unchanged pending his call: its mock back reads “123 456 7890” and a personal email address.

## 0130 — Shorter studies, galleries beside their text

- **Date:** 2026-09-23
- **Direction:** The same request. The review's first content finding: PARC, the study everyone opens, ran 22.6 screens on desktop and 31.7 on a phone with its Outcome 22 screens down; most studies restated their body in a closing list; Jade had a 3,552px run of screenshots.
- **Implementation:**
  - PARC: “The world” folds into “Where it started” and “The notch” into “The website”; “How it was built” goes (it repeated the website paragraph); the two quotes follow the logo reveal they answer; “In the wild” moves ahead of the website, so the identity's applications close the brand half; the seven phone captures become one “On a phone” row of four; after-darc-today, after-darc-reminder, home-crew (repeated inside home-bands) and square-ampersand-sky go; the typeface specimens sit in two rows; the earlier direction's artwork sits in the paragraph column, smaller than the logo that shipped. 22.6 → 17.2 screens on desktop, 31.7 → 22.8 on a phone.
  - Jade: the hero is the open services menu (the card image was the homepage); “What it is” and “Process” fold into the text; about, phone-about, phone-faq and phone-products go; two desktop pairs and one row of four phones. 11.0 → 5.9 screens.
  - xrp.cafe: xls20, xrpl-group (a community photo, none of his design) and booth-setup (the booth unfinished) go; the social gallery splits into Campaigns and Events; the marketplace image's alt says illustration, not UI. Do Androids Dream?: the gallery that repeated the cover goes and the stills sit between the text blocks. FirstStrike: “The commission” and the mission slide go. Sonde: the hero is the account page (the landing screen was near empty); “What it is” and smart-money-detail go; “How it works” folds into “The product”. Pocketwatch: “What it is” goes, the campaign text sits by its gallery, “Launch” folds into the Outcome. First Ledger: the restating Outcome list becomes one paragraph.
  - Labels: “Product” gives way to “UI” in Sonde's and Pocketwatch's scope and role (0120); the Work page's title and structured-data name read “Work”, since it lists all eight.
- **Proposed, not done:** the review's first layout finding, the hero directly under the title with the lead after it (no study showed more than 252px of image on a 1440×900 first screen; it reverses the PX-43 order); small cover thumbnails in the index tier (reverses 0077); FirstStrike in the selected four in place of Do Androids Dream? (reverses 0119's set).
- **Status:** The assistant's proposals under Timothy's request, reversible in `work.ts`. Committed on his word on 2026-09-28. FirstStrike in the selected four is superseded by 0132; the hero order and the index thumbnails stay open.

## 0131 — Posters, phone rows, the nav at tablet widths

- **Date:** 2026-09-23
- **Direction:** The same request; the layout review's findings, each reproduced on the preview first.
- **Implementation:**
  - `Clip` takes a `poster` and preloads nothing until it plays. With motion off, reduced motion, blocked autoplay or no JavaScript the reader sees a chosen frame; before, Do Androids Dream? showed a flat yellow field and xrp.cafe two flat blue blocks, and the xrp.cafe file (8.7 MB) and the After Darc loop were fetched on load. Do Androids Dream? uses its existing still; xrp.cafe's “Create” frame and After Darc's daytime frame are new stills taken from the videos.
  - Rows whose figures are all portrait or square and one shape (`rowTiles`) sit two to a line below 700px instead of one per screen; `figureHeight` sizes a figure from its own width whenever its row is not on one line. A phone capture was 358×768 on a phone; now two sit side by side at 170px.
  - A gallery can be `narrow`: in the paragraph column at desktop widths, full width below 900px.
  - The nav numbers hide at 900px as well as 700: between 702 and 776px the numbered labels overflowed (57px of sideways scroll at 720, 9px at 768).
  - A small study title's text is a block, so its own line height sets its lines (at 390, two-line small titles set 27.5px caps on a 48px pitch).
  - The xrp.cafe cover points at the 1600px logo, not the 8000×4500 copy of the same art.
  - The hosted résumé was rebuilt from the private source: fonts embed as TrueType, the PDF is tagged, its headings extract as words. Its content is recorded privately (0115).
- **Status:** The assistant's fixes, verified (`docs/iterations/pixel-v2/49-review-fixes/`). Two unreferenced originals stay in `static/` for Timothy to keep or delete: the Do Androids Dream? file that carries the Doors track, and `static/work/xrpcafe.png`.

## 0132 — Product designer who ships in code

- **Date:** 2026-09-28
- **Direction:** Timothy's repositioning plan (filed privately, 0115) sets the positioning: “Product designer who ships in code. Product and code first, brand and motion second.” Its settled points: the selected work leads with Sonde and Pocketwatch and ends with PARC; “Timothy Ali” everywhere; Framer leaves every tools and skills list; a closed product states its outcome once, plainly, at the end of its study and not in its lead or description; Sonde is described as open source with the repository linked; Pocketwatch is a team of two, with the partner on the backend and auth; the visual design stays. The assistant's review of the plan raised three questions, and Timothy answered “yes to all three”: Toolbox takes slot 03 (the plan's slot was a client design-system project he cannot show), Framer stays in the Jade study as the reason for the rebuild (0129: search), and the invitation keeps “Tell me what you're building.” Then: “commit px-49 and go.” This reverses 0119 (Jade in the selected four) and 0120 (brand and web, not product).
- **Implementation:** Selected four Sonde, Pocketwatch, Toolbox, PARC; index First Ledger, xrp.cafe, Jade Aesthetics, FirstStrike Research, Do Androids Dream? (the plan's order); nine studies, counts to 009. Hero lines, page titles, descriptions, JSON-LD job title and share text from the plan's copy. Statement “I design the product and build the front end. I care how it looks. moves. works.” Contact: full-time and contract. Sonde: “Product, code & art direction”, description without the closure, lead without it, the Outcome with the reason (infrastructure costs outran subscription revenue) and the MIT release, and a Source row linking `github.com/tasyusef/sonde_os`. Pocketwatch: “Product, brand & front end”, the two-person split in the lead and the Team row, the closure only in its Outcome, in his words from 0129 (“too expensive”). The résumé gains a product track, now the hosted copy (built privately, 0115).
- **Assistant's choices, awaiting his eye:** the chips Interface, Motion, Code (the order kept, since the last word carries the stress); “Products, front ends, and brand systems.” over the cards; the companion paragraph counts three products of his own, since Toolbox joined; the Work description reads “Product, front-end, and brand work” rather than the plan's “design-system”, because no design-system study is on the site; Sonde's and Pocketwatch's cards show the product (the account page, the dashboard's top two rows) instead of a near-empty landing page and a campaign ad.
- **Status:** Positioning, order and facts are Timothy's; the wording beyond his plan is the assistant's. Committed on his word on 2026-09-28 (“commit px-50”); not pushed.

## 0133 — Toolbox as a study

- **Date:** 2026-09-28
- **Direction:** Toolbox in slot 03 (0132).
- **Implementation:** `/work/toolbox/` on the study template, from what is already on record: the app's own README (four tools, projects, fresh export folders, local library), the site's Toolbox copy (App, CLI, MCP; 1.1.1; signed and notarized macOS, Linux AppImage and deb) and 0113 (Windows builds stopped rather than pay for signing). Role “Designer & developer”; tools Electron, Svelte 5, TypeScript, Effect, Claude Code; a Live row to `/toolbox/`. The screens are the Toolbox page's own files; the cover is the Lockup screen cropped to 16:9 at full resolution. The Lockup screen leads the study because the app's home screen shares this site's chrome and read as part of the page. The hidden Gridform Studio entry leaves the data: it was Toolbox under its old name.
- **Not written:** why he built it, what he chose against, what he would change. Those are his to supply, as for Sonde and Pocketwatch in the plan's next phases.
- **Status:** Content assembled by the assistant from recorded facts; awaiting Timothy's review.

## 0134 — Share image names, long row titles, the typed line's box

- **Date:** 2026-09-28
- **Context:** Mechanics the new order needed.
- **Choices:** Study share images are `work-<slug>.png`; the Toolbox study and the Toolbox page would otherwise both be `toolbox.png` (the old eight bare-slug files are removed, and every study image is regenerated for its new number). A Work row title steps down the Bold ladder when its longest word does not fit its column (`fitTitle`, `src/lib/fit.ts`, the study title's rule from 0079): “POCKETWATCH” is 572px at 55 and overflowed its column from 901 to about 1500px. The hero's typed line holds every copy line hidden in the same grid cell, so its box is as tall as the tallest line: “Interfaces, design systems, and the front ends that run them.” takes three lines below about 352px and would have moved the name while it typed; the static paragraph avoids a one-word last line. `tools/social/navigation.mjs` finds the first card from the data and waits for the head to update instead of racing it.
- **Status:** The assistant's implementation choices; verified (`docs/iterations/pixel-v2/50-repositioning/`).

## 0135 — Why Pocketwatch closed

- **Date:** 2026-09-28
- **Direction:** Timothy, asked to choose between his 23 Sep reason and the plan's: “both are true. both too expensive and we didnt really know how to market it.”
- **Implementation:** The Pocketwatch Outcome reads “We shut it down in 2026: it was too expensive to keep running, and we never worked out how to market it.” The résumé bullet says the same in one line. The lesson itself stays his to write (open-questions.md, To supply).
- **Status:** Timothy's facts; the wording is the assistant's.

## 0136 — Studies in layout B, read in a plain face

- **Date:** 2026-09-28
- **Direction:** Timothy found the case studies with large full-bleed images “hard to follow” and asked for layout work over a change of aesthetic; after the PX-51 mocks of Sonde (A: each point stacked with its captioned screens; B: the text held beside the scrolling screens; each in the pixel or a plain reading face) he chose “b and plain”.
- **Implementation:** Every study is a run of points: a text block opens a point and the galleries after it are its screens, each gallery's note the caption under them (derived in `src/routes/work/[slug]/+page.svelte`; no new data shape). On desktop the point's text sits in the left third and stays in view while its screens scroll past, when it fits under the chrome; below 900px the text sits above its screens. Points are numbered; a point without screens is one column at the reading measure. The lead, the meta values, every paragraph and the list items are in `.read`, a system sans at 20/32 (`--face-read`), the one smoothed face; headings, labels, captions, the title and the chrome stay bitmap. Sonde follows the mock: six points, its screens cropped to the app's content column (`static/work/sonde/crop/`), each with a caption. Pocketwatch opens on its dashboard, with each app screen beside the point it illustrates and the launch graphics under Brand identity; Toolbox's four screens are captioned in pairs. `narrow` galleries are retired. The mock route and its script are removed.
- **Reverses:** 0122's rejection of a non-pixel reading face, and the rule that every face is a bitmap (0046, 0078), for reading text only.
- **Assistant's choices, awaiting his eye:** the system stack as the face (a stand-in for a chosen text face, one token to change); the numbering; the Sonde headings and every caption (each describes only what its screens show); the Pocketwatch and Toolbox pairings; the meta values at 20/32 rather than the mock's 16/24 (a 24px line put a link's arrow 4px off the unit).
- **Status:** Layout and face Timothy's; built and verified (`docs/iterations/pixel-v2/52-study-layout/`), committed on his word on 2026-09-28 (“yeah commit but no push yet”). On review he accepted the numbering, the Sonde headings and the captions “for now”, the Pocketwatch pairing (“good”) and the meta values at 20/32 (“thats fine”). The face itself is open: “satoshi or something? or maybe actually a more techy looking font?” (Q42).

## 0137 — The study reading face is IBM Plex Mono

- **Date:** 2026-09-28
- **Direction:** Asked to choose the face 0136 left as a stand-in, Timothy first asked for “satoshi or something? or maybe actually a more techy looking font?”. The assistant rendered one Sonde passage in the system sans, Satoshi, Space Grotesk, IBM Plex Mono and Space Mono and recommended Space Grotesk, noting that a monospace takes about ten lines where the sans takes seven. Timothy: “plex mono i think.”
- **Implementation:** `--face-read` is IBM Plex Mono 400 from `@fontsource/ibm-plex-mono` (latin, 16KB), preloaded by the study page only. `.read` is 18/32: 18px keeps about 41 characters a line in the point's third of the page at 1440, and the 32px line keeps inline arrows on the unit. It is also the mono Sonde itself used for addresses, hashes and amounts.
- **Consequence:** point text runs longer, so fewer points stay held beside their screens on short screens: 30 of 32 at 1440×900, 19 of 32 at 1280×720 (the rest scroll with the page, by design).
- **Status:** Face Timothy's; size and loading the assistant's. Verified: grid 52/52, no overflow at 320–1440, tests, share checks. Committed on his word (“yeah commit but no push yet”); not pushed.

## 0138 — Sonde from its full-size captures, with crops for phones

- **Date:** 2026-09-28
- **Direction:** Shown the difference (the site's Sonde crops upscaled on a retina screen against the same crop cut from his 2560px originals, and a phone's squeezed panel against a phone crop), Timothy: “Yeah do it”, for all three: recut Sonde from the originals, add phone crops, and add three unused screens.
- **Implementation:** Every Sonde screen is cut again from `~/Desktop/sonde-screenshots` (the site's 1600px copies are downscales of the same captures, mean difference under one level) into `static/work/sonde/cut/`, 1.6 times the old crops' resolution, so the 904px screen column is sharp at 2×. Eleven screens have a phone crop, a tighter part of the same screen that `Picture` serves at ≤700px through a `<picture>` source (`Media.phone`), so a phone downloads only its crop and the figure takes that crop's aspect; desktop downloads 12 images, a phone 12, none twice. New screens: a token page (Sologenic) beside “Nothing blanks while it loads”, a ledger's tagged transactions beside the identity paragraph that describes the tags, and the July pricing page under the Outcome, captioned with its date. The old `crop/` folder is removed.
- **Pricing:** the July 2026 pricing page shows the whole explorer free and Pro at $5 a month for Claude-powered questions, while the Outcome said the portfolio and investigation tools were paid. Timothy: “pricing changed after launch.” The Outcome now says so, and the caption calls it the pricing after the change. Why it changed is his to tell (To supply).
- **Unused images:** Timothy: “You can delete any images that aren’t used.” Every file under `static/work/` and `static/toolbox/` was checked against the paths the site builds (the work data with its `@2x`, poster and phone variants, the Toolbox data, and every literal path in `src/` and `tools/`), then each basename searched again: 37 images were unused and are removed with `git rm` (the eight 1600px Sonde copies and the old Sonde cover, what PX-49 trimmed from PARC, the PARC website pages, Jade, xrp.cafe and FirstStrike, and `static/work/xrpcafe.png`, one of PX-49's two originals), with their three stale `@2x` entries. A crawl of all 18 pages at 1440 and 390 loaded 250 images and videos without a failure. The other PX-49 original, the Do Androids Dream? cut with the Doors track, is a video and stays until he says.
- **Status:** Direction Timothy's; the crops, captions and placements the assistant's. Verified (`docs/iterations/pixel-v2/53-sonde-originals/`); committed on his word on 2026-09-28 (“yeah commit but no push yet”); not pushed.

## 0139 — Do Androids Dream? with sound, on YouTube

- **Date:** 2026-09-28
- **Direction:** Asked whether the original cut with The Doors' “End of the Night” could stay on the site with its sound, the assistant advised against hosting the recording on the site (no licence; a takedown would go to the host of the portfolio) and suggested linking a hosted copy instead. Timothy uploaded it and sent the link: https://www.youtube.com/watch?v=0Q-X3-64Tak (“DO ANDROIDS DREAM”, his channel).
- **Implementation:** A `watch` field on a project renders a “With sound” row in the study head; the Do Androids Dream? study links the YouTube video there, and “Motion & pacing” says the version with sound is on YouTube. The site keeps playing the silent cut. The original file with the Doors track, no longer used, is removed from `static/` (it stays in git history).
- **Status:** Link Timothy's; the row and wording the assistant's. Verified at 1440 and 320, grid clean; committed with 0138, not pushed.


## 0140 — Home as stages held on the window

- **Date:** 2026-09-28 to 2026-09-29
- **Direction:** Timothy on Home (Q41): “its just kind of flat and basic. the style is strong and it works. but at the end of the day its just a really long flat page”; keep the CLI/terminal aesthetic but add depth, “as if the page stays static, but the content moves as you scroll”, then “not just the selected works. the whole page.” Three whole-page studies (a tunnel of planes, a deck, a terminal redraw) were rejected: the deck was closer, but “i dont want it to look like planes just animating away. that animation to me feels cheap. i want it to feel like a terminal.” Then: “start from scratch again. each section can have its own thing.” For Selected work: a vertical carousel with the title and blurb on the left and the image changing as you scroll; the cards “arranged kind of like theyre on a barrell”, but not turning (“it should just be scaling and opacity”); “the ios picker is what i mean”; the drum tighter, no card cropped, the copy level with the card; the rain behind kept but “more faded and less distracting”; a lowered frame rate “isnt the effect”; the scanlines in the ground colour “so it appears to fade in and out”, and more pronounced. Then “now the rest of the page”, and for the statement: “let the statement type itself once pinned.” On charmbracelet/harmonica: “can we leverage this at all?” Shown the result on a dev-only mock, he said: “commit it and push it.”
- **Implementation (PX-54):** Home is four stages, each a window-sized sticky frame in a taller section (`src/lib/components/home/`). The hero is the 0128 terminal hero; scrolling sends its lines out through scanlines, redraws the name in the sky's own glyphs, sinks them into the field a cell at a time and fills the window with the panel colour in lines. The statement, once held, types its sentence behind the cursor, scrambles in the three words with their chips and prints the companion a line at a time; it plays once, and leaving finishes it. Selected work is a picker wheel: the cards ride a 40° drum and never turn, scaled by a fixed perspective and faded into the ground by 4px scanlines of the ground colour, all snapped to the 8px unit; the copy is level with a yellow selection frame; the scroll picks the nearest card and a damped spring (ω 11, ζ 0.72, ported from harmonica) carries the drum there, so it lands with one 8px step of give. The invitation brings the rain up, stacks the drops into “building.” in glyphs from the bottom row, and resolves the drawn word over them. Each stage after the hero overlaps the one before by a window and is clear until held, so every handoff meets on the same ground and nothing slides between stages. Motion off, no JavaScript and the prerender show plain sections, the wheel as a list of the four projects.
- **Assistant proposals inside it:** the hero's dissolve and the fill into the panel, the invitation's drops, the statement's order and timing, the overlapping handoffs, the spring's detents and constants, the scanline look over the 1-bit look it was shown against, and the motion-off list. The old Work heading (“Products, front ends, and brand systems. Here’s some of my work.”) left with the old section; the wheel's copy replaces it.
- **Status:** Timothy's direction; shipped on his word on 2026-09-29 after reviewing the mock. He has not commented on the hero, statement and invitation treatments or the spring one by one. Resolves Q41. Evidence in `docs/iterations/pixel-v2/54-home-stages/`.


## 0141 — Repair Home reading, keyboard focus and the static fallback

- **Date:** 2026-09-29
- **Direction:** After a review identified clipped phone introduction text, keyboard focus on masked links, a hidden no-JavaScript introduction and an unclickable no-JavaScript contact link, Timothy: “go ahead and fix all of that.” This also authorizes correcting the experience sentence: freelancing since 2019, work with founders and teams more recently (his earlier clarification).
- **Implementation (PX-55):** The statement's overflow follows scroll progress and reverses when scrolling back; its hold gains room for that overflow. Continuing to scroll completes the typing before moving the text. Static sections are visible and clickable in server-rendered HTML. Keyboard focus moves the hero, work wheel or invitation to a fully visible scroll position; the work wheel snaps to the current card without waiting for its spring. The companion now starts “I’ve been freelancing since 2019. More recently, I’ve worked with founders and engineers on small teams.”
- **Status:** Fixes authorized; scroll timing and focus positioning are implementation choices. Verified locally; Timothy authorized committing and publishing on 2026-09-29 (“commit and push”). Evidence: `docs/iterations/pixel-v2/55-home-accessibility/`; regression runner: `tools/review/px55.mjs`.


## 0142 — Refine the site’s copy

- **Date:** 2026-09-29
- **Direction:** Timothy: “now i want you to go through the copy and amke it soundbetter. its written by claude and soudns kinda weird at times”. This follows his earlier preference for natural, low-key copy and clear case studies and Toolbox guides.
- **Implementation (PX-56):** Edited all nine case studies, their shared Home/Work summaries, Home and Contact text, Toolbox landing and guides, and the CLI/MCP explanations. Replaced vague headings and stock transitions with descriptive language, shortened summaries, removed repetition, and made instructions more direct. Established positioning, project facts, quotes, commands, and technical options stay intact. Updated the affected share images.
- **Status:** Rewrite authorized; the exact wording is the assistant’s edit for Timothy’s review. Verified locally; committed and pushed on his word on 2026-09-29 (“commit and push both”), with 0143. Full before/after evidence: `docs/iterations/pixel-v2/56-copy-refinement/`.

## 0143 — The spring on the hero and the invitation

- **Date:** 2026-09-29
- **Direction:** Timothy: “apply the spring to the hero and invitation too” (after the wheel's detents in 0140).
- **Implementation (PX-57):** the hero's and the invitation's progress follows the scroll on the same harmonica-derived spring (`follower` in `src/lib/components/home/spring.ts`, ω 9), critically damped (ζ 1) rather than the wheel's 0.72, because an overshoot would run a dissolve backwards and bring glyphs back. Off the window each stage jumps to its end, so handoffs stay clean at any scroll speed; keyboard focus (PX-55) jumps the spring too.
- **Status:** Direction Timothy's; the constants and the critical damping the assistant's. Committed and pushed on his word (“commit and push both”) with PX-56.


## 0144 — Product covers: the app on its own dark ground

- **Date:** 2026-09-29
- **Direction:** Timothy asked for better covers, “especially pocketwatch, sonde, and toolbox”. Shown three directions for the three (one UI card on the brand colour; the app large on its own dark ground under its logo; the logo alone), he said: “i like b.” He corrected the Pocketwatch logo: “that version of the pocketwatch logo is supposed to be white on a dark background. theres a reversed version of that logo that is mean to be black on lighter bgs.”
- **Implementation (PX-58):** each cover is the app cropped large by the frame on the product's dark ground with a faint glow of its colour, and its logo large top left: Sonde's portfolio page under its salmon mark and wordmark; Pocketwatch's dashboard under its white lockup for dark grounds; Toolbox's home screen under the yellow Jacquard wordmark. Rendered by `tools/covers/generate.mjs` at 2880×1620; the Work collage and the three study share images regenerated.
- **Assistant proposals inside it:** the screens (Sonde's portfolio page replacing the account page, which showed an account with no transactions; Toolbox's home screen rather than Lockup, whose loaded logo is Pocketwatch's), the layout and glow, and the logo sizes.
- **Status:** Direction Timothy's. Verified; committed and pushed on his word (“commit and push”) on 2026-09-30. Evidence in `docs/iterations/pixel-v2/58-product-covers/`.
- **Extended, 2026-09-30:** on Timothy's “now do the covers for the other projects too”, the other six were made the same way; shown them, he chose: “just use the new one for jade. all the others can keep the old ones.” Jade's cover is its homepage under its white lockup on a dark ground; PARC, First Ledger, xrp.cafe, FirstStrike and Do Androids Dream? keep their covers. Committed and pushed on his word on 2026-10-02.

## 0145 — SEO audit and optimisation pass

- **Date:** 2026-10-02
- **Direction:** Timothy: “i want to set up a thorough SEO audit. get things nice and optimized.”
- **Audit.** Every prerendered page already had a unique title and description, one `h1`, alt text and dimensions on every image, canonical, Open Graph and Twitter tags, JSON-LD, a sitemap and a 404 with `noindex` (0086); Lighthouse SEO scored 100 on every page tested and accessibility 100. What was left was performance and depth: 41MB of PNG/JPEG referenced with no modern format or responsive sizes (the Work page's LCP was 5.4s on mobile, its first cover a 2880px PNG for a 380px slot; Home's main thread was blocked 510ms drawing three textures at once), every static file served with `max-age=0`, no security headers, a 200 at `/index.html`, the Work description at 50 characters and the tool pages' at 60–71, structured data without a page node, and the sitemap carrying no images. Semrush's API had no units left, so the audit is first-hand: a static pass over the build, live header checks, and Lighthouse (`docs/iterations/pixel-v2/59-seo-audit/`).
- **Decision (PX-59).** (1) Responsive WebP: `tools/images/derive.mjs` (sharp) writes `name.<w>.webp` beside every raster under `static/work` and `static/toolbox` at 640/1000/1600/2400 capped at the master's width (a `@2x` is the master where one exists; UI screens at quality 90, photographs at 82), and a manifest `src/lib/images.json`; the derivatives are git-ignored and made by `pnpm build`, the manifest is committed. `Picture` and the Home wheel's card put a `<source type="image/webp" srcset sizes>` in front of the original, which stays the fallback at its own resolution (0054 holds); eager images carry `fetchpriority="high"`; the Work rows and study galleries state their real slot widths. (2) `vercel.json`: a week's `Cache-Control` with a month's stale-while-revalidate on images, video, fonts and icons, a day on the résumé; `nosniff`, `Referrer-Policy`, `X-Frame-Options`, `Permissions-Policy` on every response; `/index.html` → `/`. (3) `Ascii` waits to draw a field that mounts off screen until it comes within 64px (the on-screen check at mount is synchronous, so nothing visible changes). (4) `seo.ts`: every page is a `WebPage` (Work a `CollectionPage`, Contact a `ContactPage`) that is part of the `WebSite`, with its share image and breadcrumb; the Person carries the studio email; each study's `CreativeWork` is the page's main entity with an `ImageObject`, keywords from its tools, and its place in the Work collection; Toolbox's `SoftwareApplication` gains a free offer, download URL, screenshot and help page. (5) The sitemap lists each study's cover and screens and each tool page's screenshot as image entries (121 images). (6) Descriptions: Work names the selected four (156 characters); a tool page adds “Part of Toolbox, Timothy Ali’s free desktop app for macOS and Linux.” Both the page tag and the share tags read one source in `social.ts`. (7) `tools/review/seo.mjs` (`pnpm seo:check`) is the audit as a regression check over the build, and `derive.mjs --check` catches stale derivatives.
- **Assistant proposals inside it:** the two description wordings and the word “free” (the builds are public GitHub releases with no purchase anywhere; also stated as the schema offer), the cache lifetimes, the WebP ladder and qualities, and the texture deferral.
- **Measured (local, same server for both, mobile):** Home 1195KB → 493KB and LCP 5.9s → 4.3s; Work 1146KB → 444KB, LCP 7.6s → 4.0s; PARC 697KB → 506KB; Sonde 513KB → 448KB (its screens were already phone crops). Production numbers come after a deploy.
- **Not done, and outside the repo:** the apex `timothyali.com` → `www` redirect is a 307 from Vercel's domain settings and should be 308 (dashboard, not code); the hosted résumé PDF says “Chromium” as its author (set in the private build); the sitemap has not been resubmitted to Search Console; no `lastmod` (0086 stands).
- **Status:** implemented and verified (`pnpm check` 0/0, 24 tests, build, `social:verify`, `seo:check` PASS, Home and Sonde checked in the browser at desktop and phone widths); uncommitted, awaiting Timothy's word.

## 0146 — The statement says brand, and the paragraph says less

- **Date:** 2026-10-07
- **Direction:** Timothy, with screenshots of the statement stage: “idk this copy still bugs me. I think it should say i design products and brands, and build the front end. or something along those lines. cus this doesnt feel right to me. this body copy feels like too much tbh. and the brand and motion at the end is a complete after thought.” Shown two sentences that keep the three accepted words (0053) with their singular “it”, he chose A (“a”).
- **Decision (PX-60):** the typed sentence is “I design the product and the brand, then build the front end. I care how it” → looks. moves. works. (chips unchanged: Interface, Motion, Code). The companion paragraph is one line: “Freelance since 2019, more recently alongside founders and engineers on small teams. Three of the four projects below are products I designed, built, and shipped.” The old paragraph's product list repeated the four cards that follow, and its closing “I also work on branding and motion” was only there because the sentence had left brand out.
- **Assistant proposals inside it:** “then” (sequence, and no second “and”), the paragraph's wording, and keeping the chips as they were; “Interface” → “Design” was offered and not taken up.
- **Status:** Timothy's direction and pick; implemented and checked (`pnpm check` 0/0, build, `tools/review/px55.mjs` PASS, the played stage captured at 1440/1100/700/390/320 with the paragraph on screen and no overflow). Uncommitted with PX-59, awaiting his word. Evidence in `docs/iterations/pixel-v2/60-statement-copy/`.

## 0147 — Home scrolls again: the pinned stages come out

- **Date:** 2026-10-07
- **Direction:** Timothy: “i also think i want to get rid of this scroll thing we tried. i think we go back to a more traditional web page.” Asked whether to restore the pre-PX-54 page from git or keep today's looks and unpin them, he chose: keep today's looks, just unpin them.
- **Decision (PX-61):** Home is four sections in normal flow. `Hero` is the terminal hero of 0128 unchanged (the name slot and the copy lines type and loop while on screen); the dissolve into glyphs and the fill into the panel are gone. `Statement` is the inverted panel with the PX-54 play kept: the first time a third of it is on screen it types the sentence, scrambles in the three words with their chips and prints the paragraph a line at a time, once; scrolling past before the end completes it. `WorkList` is the four selected projects as rows, the copy on the left and the card with its path bar on the right (the wheel's list rendering, which was its motion-off form), with plates under the copy; the drum, the detents, the yellow frame and the spring are gone. `Invite` is the lead, the blackletter word scrambling in, and the link. The rows and the invitation sit on one continuous rain `Band` (0059) with knockouts round the type, as before PX-54. `stage.ts`, `spring.ts` and the four stage components are deleted; `tools/review/px55.mjs` (which tested the pins) is replaced by `tools/review/px61.mjs`.
- **Assistant proposals inside it:** the rows on the rain rather than on the page ground (the wheel had a faint wash), the plates under the copy, the statement playing on entry rather than showing complete, and the word still scrambling in the invitation.
- **Supersedes:** 0140's stages and 0143's spring. 0141's repairs (reading, focus, static fallbacks) hold in the new form, checked by `px61.mjs`. Q41 (“a really long flat page”) is reopened by Timothy's own call: the depth is now in the sections' own treatments, not in the scroll.
- **Status:** Timothy's direction and pick; implemented and verified (`pnpm check` 0/0, 24 tests, build, `social:verify`, `seo:check` PASS, `px61.mjs` PASS at 1440/1100/700/390/320 with no JavaScript and with keyboard; the long row title steps down at 1440 and 1100). Uncommitted with PX-59 and PX-60, awaiting his word. Evidence in `docs/iterations/pixel-v2/61-home-unpinned/`.

## 0148 — The footer credit

- **Date:** 2026-10-07
- **Direction:** Timothy, with a screenshot of the footer line: “also this footer is weird.” Offered cutting the tagline, replacing it with a credit, or leaving it, he chose the credit.
- **Decision:** the footer reads “(C) 2026 Timothy Ali // Designed and built by hand // EOF”. The middle clause is still hidden below 700px (`.hide-m`), as the old one was. “A little human. A little machine.” leaves with it; the wording of the credit is the assistant's.
- **Status:** Timothy's pick; uncommitted, awaiting his word.

## 0161 — The Home statement is cut

- **Date:** 2026-10-12
- **Numbering:** 0149–0160 belong to the modernist-v3 work, set aside the same day in `git stash` (“modernist-v3 0149-0160 …”) on Timothy's “back to the live site”; this log continues after them so the numbers never collide.
- **Direction:** Timothy, refining the landing page from the live PX-61 version: the statement section “just feels weird to me”. Shown three layouts of the same copy (A one voice, B blackletter inline, C the words as headline), he said “just the copy overall doesnt resonate with me. just feels awkward”. Offered cutting the section or finding one plain sentence in his words, he said “cut it”.
- **Decision:** Home is the terminal hero, the four selected projects and the invitation; the statement (“I design the product and the brand, then build the front end. I care how it looks. moves. works.”, its Interface/Motion/Code chips and the “Freelance since 2019 …” paragraph, 0146) is removed. `Statement.svelte` is deleted.
- **Assistant's view, recorded as his to weigh:** the sentence could not be said aloud, repeated the hero's “Product designer who ships in code”, and the paragraph counted projects defensively; the hero already says what he does.
- **Status:** his direction; built (PX-62), uncommitted.

## 0162 — One texture for the whole Home page: the hero's sky

- **Date:** 2026-10-12
- **Direction:** Timothy, on the joint between the hero's sky and the work rain once the statement was gone: “the texture joint here looks awkward”; shown the assistant's fix (each field thinning toward the seam), “i think it should all just be the same pattern for the whole page”; shown the rain everywhere (the assistant's reading), “nope. other way around. i want the heros old texture. maybe we can tweak it to work better with a full page”; of three ways to run the sky down the page, he picked “2”.
- **Decision:** Home has one field behind everything, the hero's sky, from under the header through the hero, Selected work and the invitation. The first screen is the hero as it was; below it the sky eases back and forth, one dense bank every two screens. The rain is gone from Home (it stays on Contact).
- **Assistant's choices inside it:** the three options and their shapes (the cosine repeat, two screens per bank); the recommendation of 2; the sky's other settings unchanged.
- **Status:** his pick; built (PX-63), uncommitted, awaiting his review.

## 0163 — The fields can be clicked as fast as anyone likes

- **Date:** 2026-10-12
- **Direction:** Timothy: “i want the patterns to be able to be spam clickable.”
- **Decision:** every click (or tap) on a field rings out on its own; a new click no longer cancels the ring before it. Up to 24 rings run at once, the oldest giving way. A quick double or triple click on the bare field no longer selects the nearest words; on text, links and controls selection is untouched. Applies to every field (`Ascii.svelte` is shared: Home, Contact, Toolbox, 404).
- **Assistant's choices inside it:** the cap of 24; the ring's size and speed unchanged; which targets count as bare field.
- **Status:** his direction; built (PX-64), uncommitted, awaiting his review.

## 0164 — Hero scene: needle peaks, the scene's colours, dither for light mode

- **Date:** 2026-10-13
- **Direction:** Timothy on the PX-65 mocks: “I like the needle peaks”; light mode, “I don't really want to do the black window … find a solution that kind of works better for light mode. Maybe we do … pixel dithering instead”; colour, “for sure … the scene's own colors. I don't want the yellow-led stuff.”
- **Decision:** the hero is a scene, a very large gas giant behind a range of needle peaks (reference A, generated with Codex and sampled, never shown). Dark mode draws it in glyphs in the scene's own colours; light mode draws it as 4px ordered-dither pixels on the paper, the planet in its colours and the rock in its shadows (snow and lit faces stay paper). The dark window and the ink-glyph variant are dropped; the yellow-led palette is dropped.
- **Assistant's choices inside it:** the scene's composition, palettes and contrast curves; the dither treatment (Bayer 8×8, two pixels per 8px cell, rock inverted).
- **Status:** his picks; dither built as a mock (PX-65) awaiting his review. Open: phone framing (the planet fills the screen), the page below the hero (no texture while the mock is up), asset size.

## 0165 — Hover keeps up with the cursor, in the scene's own colours, sky included

- **Date:** 2026-10-13
- **Direction:** Timothy: phone framing next (“yes, fix the phone framing next”); then the hover “feels like it updates pretty slowly … lags behind the cursor … the polling rate … not high enough”; “I don't think the color should be yellow for … the hover”; “it should also work in the … empty sky … not just … the mountains and the planet.”
- **Decision:** on portrait screens the planet is sized to the width and raised, and the peaks end just above the name. Every field paints once per display frame (`requestAnimationFrame`) instead of every 33 ms, and only the rows on screen; heat and rings run on elapsed time. On the scene, hover deepens a cell in its own colour, and the empty sky answers in a neutral grey (the stars' tone); no yellow. The other fields (Contact, Toolbox, 404) keep their yellow heat.
- **Assistant's choices inside it:** the portrait composition; the per-tick, per-row cache of the field; grey for the sky's heat.
- **Status:** his direction; built (PX-66), uncommitted, awaiting his review. Next: the click, especially in the dither.

## 0166 — A click in the light-mode dither inverts pixel and paper in a ring

- **Date:** 2026-10-13
- **Direction:** Timothy, on the click “especially for the light mode version, like the dithered version”; offered the options, “try the invert ring”.
- **Decision:** in the light-mode dither, a click sends out a ring inside which pixel and paper swap: rock and planet open up to paper, the empty sky fills in grey. The ring's edge is dithered. Dark mode's click is unchanged (a ring of heat in the cell's own colour).
- **Assistant's choices inside it:** ring width (2.5 cells), speed and reach (unchanged from 0163's ring); the offset Bayer threshold for the edge; grey for paper turned on in the sky.
- **Status:** his pick of option; built (PX-67). Told it barely reads on mid-tone dither (a swapped checkerboard is still a checkerboard) and offered a colour swap, a solid flash or a wipe, he kept it: “eh. this is fine i think”. Uncommitted.

## 0167 — Dark mode's click inverts too

- **Date:** 2026-10-13
- **Direction:** Timothy: “why doesnt dark mode do it too?”; shown it, “eh. this is fine i think”.
- **Decision:** on the scene, the dark-mode click uses the same ring as the dither: inside it a cell's weight flips (full glyphs thin out, the empty sky fills with grey glyphs at up to 0.75), its edge dithered on the Bayer 8×8. Hover heat is unchanged. Other fields keep their heat ring.
- **Assistant's choices inside it:** the 0.75 ceiling for flipped sky; the per-cell Bayer edge.
- **Status:** his direction; built (PX-67), kept on his word. Uncommitted.

## 0168 — Settings behind a cog in the nav; the Grid toggle is gone; texture below the hero

- **Date:** 2026-10-13
- **Direction:** Timothy: “below the hero theres no texture. lets address that.” “also want to get rid of the grid toggle. and i also want to put the motion and theme toggles in a settings cog drop down in the top nav as a drop down.”
- **Decision:** the Grid toggle and its overlay are removed (the saved `tim-grid` choice is cleared). Motion and Theme move from the footer to a menu under a cog at the end of the top nav; the footer is the credit line alone. Below the scene, Home keeps the hero's old sky texture (0162's shape: one bank every two screens) in the stars' grey, as glyphs in dark mode and dither in light.
- **Assistant's choices inside it:** the 8×8 pixel cog; the menu as an inverted block, no rules, rows highlighting in the accent; on phones the cog beside the wordmark; outside click, Escape, scrolling the nav away and navigation close it; the nav loses its 8px gaps between 701 and 900px to fit the cog; reusing 0162's sky for the texture rather than something new.
- **Status:** his direction; built (PX-68), uncommitted, awaiting his review.

## 0169 — The page texture is lighter and keeps to the right two thirds

- **Date:** 2026-10-13
- **Direction:** Timothy: “the page texture is a bit too strong i think. i think it should really only take up about the right two thirds of the screen”, “for both themes”.
- **Decision:** below the scene the texture is empty in the left third and builds toward the right edge, at roughly half its former weight, in both themes. The scene itself is unchanged.
- **Assistant's choices inside it:** a smoothstep from one third to the right edge; the weights (0.3 + 0.4 × the bank, less 0.04).
- **Status:** his direction; built (PX-69), uncommitted, awaiting his review.

## 0170 — The page texture is in the mountains' colours

- **Date:** 2026-10-13
- **Direction:** Timothy: “make it the same color as the mountains”.
- **Decision:** below the scene, the texture is drawn in the rock's two blues instead of the stars' grey, in both themes; in light mode it is printed as it is, not by its shadows like the rock.
- **Assistant's choices inside it:** denser cells in the rock tone, lighter cells in the shade tone (split at 0.45).
- **Status:** his direction; built (PX-70), uncommitted, awaiting his review.

## 0171 — The grounds move a step toward each other

- **Date:** 2026-10-13
- **Direction:** Timothy, shown the two grounds beside pure black and white: “keep the warm pair. nudge the paper a tiny bit darker and the dark a bit lighter”.
- **Decision:** `--white` (the light ground and the dark theme's type) goes from `#f4f4f0` to `#efefeb`; `--ink` from `#11110e` to `#181814`. The warm tint stays. Type contrast 17.2:1 → 15.4:1; `--yellow-deep` on the light ground 5.6:1 → 5.3:1; yellow on the dark ground 13.0:1 → 12.2:1.
- **Assistant's choices inside it:** the two values; following them through `tokens.ts`, `app.html`'s `theme-color` and the scene's snow/ink tones. The favicon, Toolbox demos and generated covers keep their own artwork colours.
- **Status:** his direction; built (PX-71), uncommitted, awaiting his review.

## 0172 — “Product designer”, not “product designer who ships in code”

- **Date:** 2026-10-13
- **Direction:** Timothy, on the résumé title: “"product design who ships in code" feels like something i would never really say tbh”; of the four options, “lets go with product designer”.
- **Decision:** the résumé's product track title is “Product Designer” (title case like the brand and web tracks). On the site the phrase goes everywhere: the hero's first typed line is “Product designer.”, the Home title is “Timothy Ali / Product designer”, the Home and site descriptions and the Work description drop “who ships in code”, and the Home share image reads “Product designer.” This reverses the wording of 0132, not the product positioning.
- **Assistant's choices inside it:** carrying it to the site (the assistant's recommendation, asked alongside; he answered with the title only); the replacement sentences.
- **Status:** his pick; built (PX-72). The résumé is rebuilt privately and the hosted copy synced; uncommitted.

## 0173 — The landing's world on Contact and the 404; Work stays plain; Contact is one screen

- **Date:** 2026-10-13
- **Direction:** Timothy, asked how far to carry the landing's look to the other pages (Toolbox excluded): “1” (each page its own shot of the same world); “for the work page id like it to be a grid of cards instead of a singe column”, then “honestly actually. work should stay plain like this”; “i also think the contact page should stay viewport height with no scroll”.
- **Decision:** the scene has shots (`hero`, `rise`, `moon` in `src/lib/scene.ts`). Contact's yellow rain becomes the gas giant high in the sky over “building.” (`rise`); the 404's sparse yellow field becomes one small moon in an empty sky (`moon`); both in the scene's colours, glyphs in dark mode and dither in light. The Work index is unchanged (no scene, no grid). Contact fits one screen on a desktop (copy left, form right, at 1440×900 and 1280×800); it stacks and scrolls below 1101px. The 404 also fills one screen where it fits. The case studies are not touched yet.
- **Assistant's choices inside it:** the shots and their placement; the moon's look (no bands, seas and craters); Contact's two-column layout, name and email sharing a row and a three-line message to fit; the dropped mock CSS and the unused ink/night light-mode variants.
- **Status:** his direction; built (PX-73), uncommitted, awaiting his review. Open: the case studies.

## 0174 — Knockouts hug the letters, rounded, with a longer fade

- **Date:** 2026-10-13
- **Direction:** Timothy, on Contact's plates: “make the safe areas for the text here more of a gradient. and maybe a bit tighter to the text”; then “make it more rounded. too boxy here”.
- **Decision:** on Contact and the 404 (`hug`), each line's knockout is cut to the measured ink of its text instead of the font's line box, drawn as a rounded rectangle (corner radius up to 8 cells, 1.5 cells clear of the letters), and fades in over 7 cells with no hard pad. Home keeps its knockouts as they were.
- **Assistant's choices inside it:** measuring ink with canvas `measureText`; the radius, clearance and fade lengths; leaving Home unchanged for now.
- **Status:** his direction; built (PX-74), uncommitted, awaiting his review.

## 0175 — No knockout behind the big type on Contact and the 404

- **Date:** 2026-10-13
- **Direction:** Timothy: “these knockouts are still to big i think. it cover up a ton of the image in the bg”, then “maybe we do no knockout since the text is so big anyway?”
- **Decision:** Contact and the 404 draw the scene straight behind their headings and copy; only Contact's small footer line keeps a short, rounded knockout (4 cells). The rounded, hugging knockout from 0174 stays in the code for that use.
- **Assistant's choices inside it:** keeping the footer line's knockout; the labels keep their own solid plates.
- **Status:** his direction; built (PX-75), uncommitted, awaiting his review.

## 0176 — A toned-down knockout: the texture thins behind the words

- **Date:** 2026-10-13
- **Direction:** Timothy, after 0175: “maybe we bring the knockout out back but toned down”.
- **Decision:** on Contact and the 404 the headings and copy get the rounded, ink-hugging knockout again, but it only takes away 60% of the field (`depth`), fading over 3 cells; the picture stays visible behind the type.
- **Assistant's choices inside it:** 60% and 3 cells.
- **Status:** his direction; built (PX-76), uncommitted, awaiting his review.

## 0177 — Small labels over the picture: no plate, a full rounded knockout

- **Date:** 2026-10-13
- **Direction:** Timothy, pointing at the boxed “Timothy Ali / Denver, CO” label over the planet: “what about here”.
- **Decision:** on Contact and the 404 the small labels lose their solid paper plates and get the rounded, ink-hugging knockout at full strength (`clear`), so they read over the planet; the big type keeps the 60% knockout (0176). The yellow chips (“Let’s talk”, “404”) keep their fills.
- **Assistant's choices inside it:** full strength for small type; which labels count (the Contact channel label and footer line, the 404 status text).
- **Status:** his prompt, the assistant's fix; built (PX-77), uncommitted, awaiting his review.

## 0178 — Each case study opens on a strip of the landing's world

- **Date:** 2026-10-13
- **Direction:** Timothy: “yup case studies now” (option 1 of 0173: each page its own shot; for the studies the assistant had proposed a scene strip in the head only, the reading left plain).
- **Decision:** a study's head (back link, meta line, title) is a scene strip about 384px tall (280px on phones): the needle peaks along its foot, fading out, and the giant rising behind them on the right; the lead, the meta and every point below stay on the plain ground. The title gets the 60% knockout, the small labels the full rounded one. Each study's planet differs a little (seeded by its number).
- **Assistant's choices inside it:** the strip's height and composition; hanging the range from its highest peak at 38% of the strip; per-study seeds.
- **Status:** his go-ahead on the assistant's proposal; built (PX-78), uncommitted, awaiting his review.

## 0179 — A scene of its own for each case study

- **Date:** 2026-10-13
- **Direction:** Timothy: “lets make different scenes for each case study. maybe based loosely on the case study”. On the assistant's list he kept Sonde (a weather balloon), Toolbox (a planet being assembled), PARC (a rowboat off a palm island), First Ledger (candlestick towers under the giant), Jade (still water under a jade moon), FirstStrike (a lightning strike) and Do Androids Dream? (a sun with beams behind a lone figure), and changed two: Pocketwatch “no. lets do a city scape”, xrp.cafe “big coffee cup instead. with coffee animated inside”.
- **Decision:** each study's head strip draws its own scene in the landing's world (same materials and palettes, glyphs in dark mode, dither in light), drawn in code, no images. Animated with motion on: the balloon sways, city windows come and go and the clock tower's hands turn, the seam sweeps across the planet, the boat bobs, the newest candle trades and the chart steps along, the coffee swirls and steams, the moon's reflection ripples, a bolt strikes every few seconds, the sun's beams turn.
- **Assistant's choices inside it:** every composition, colour and motion; a clock tower in the cityscape as the nod to the watch; a jade material and an ink material (for the figure's silhouette) added to the palettes; the scenes run on the faster tick.
- **Status:** his picks; built (PX-79), uncommitted, awaiting his review.

## 0180 — First Ledger: big candlesticks, no planet

- **Date:** 2026-10-13
- **Direction:** Timothy: “for first ledger. lets ditch the planet. and just have lerger candlesticks”; then “they can fill more of the header. also can make them taller. they dont all have to 100% in view”.
- **Decision:** First Ledger's strip is classic candlesticks, wide bodies with wicks above and below, across the whole strip behind the title, tall enough to run off its top and fade off its foot; no giant. Up in the light tone, down in rust; the newest candle trades and the chart steps along.
- **Assistant's choices inside it:** candle width (0.42 strip heights, bodies 64% of it), body and wick lengths, the 60% title knockout as on the other strips.
- **Status:** his direction; built (PX-80), uncommitted, awaiting his review.

## 0181 — First Ledger's up candles are green

- **Date:** 2026-10-13
- **Direction:** Timothy: “make the black some shade of green for first ledger.”
- **Decision:** the up candles use the palette's jade green (ink-dark green on the light ground, pale green on the dark); down candles stay rust.
- **Assistant's choices inside it:** reusing the jade material rather than adding a new green.
- **Status:** his direction; built, committed with PX-71 to PX-80 on his “commit and push it”.

## 0182 — Pocketwatch's city is drawn, not shaded

- **Date:** 2026-10-13
- **Direction:** Timothy: “also in lightmode the pocketwatch city scape is too hard to read”, then “no the title is fine. the city itself is hard to read as a city”.
- **Decision:** the skyline is drawn: every building outlined, a solid front row with windows on the cell grid (some lit, coming and going), stepped crowns and masts with a lit tip on the roofline, a paler outlined row behind with a few windows. The giant planet behind the city is gone; the clock tower stands right of the title. Both themes.
- **Assistant's choices inside it:** the weights, heights, crown and mast rules, dropping the giant, moving the tower from 72% to 84% of the width.
- **Status:** his direction; built, committed with PX-71 to PX-80 on his “commit and push it”.

## 0183 — Share images in the scene world

- **Date:** 2026-10-13
- **Direction:** Timothy: “redo the share images” (after the assistant flagged that they still showed the old yellow ASCII field).
- **Decision:** Home, Work, Contact and the nine study images are drawn on the scene field, each mirroring its page: Home the hero scene behind “Product designer.” and “i’m tim.”; Contact the rising planet; Work the four cards over the mountain strip; each study its page head (meta line, title, one-line description) over its own study scene, in place of the cover-and-text row. Toolbox's six images keep their look, as the Toolbox pages kept theirs. Still rendered dark, by `/og/[id]`.
- **Assistant's choices inside it:** dropping the cover from the study images, the Work strip, the knockout settings (hug, depth 0.6, the same as the pages).
- **Status:** his direction; the compositions are assistant proposals, committed and pushed on his “commit and push it” (2026-10-13).

## 0184 — On phones and tablets, a study's scene sits under its title

- **Date:** 2026-10-13
- **Direction:** Timothy: “lets work on mobile then”, on the assistant's note that the study scenes sat mostly behind the titles on phones.
- **Decision:** at 900px and below the study head's scene is its own 160px strip under the title (240 at first; “this takes up too much vertical space”), not the field behind it; a strip narrower than 2.4 heights shows the right part of a 2.4-wide scene, so subjects placed for the desktop strip (the clock tower, the cup, the figure) stay whole. Desktop unchanged.
- **Assistant's choices inside it:** the strip below rather than above the title, its height, the 900px breakpoint, the 2.4 minimum.
- **Status:** superseded the same evening by 0185 before it was committed (“this takes up too much vertical space”, then the calmer phone head). The 2.4-height widening in `studyCell` stays.

## 0185 — Phones get less chrome; a study opens on its title

- **Date:** 2026-10-13
- **Direction:** Timothy, on phones: get rid of the status bar under the nav; get rid of the year-and-scope line (“it just takes up a ton of vertical space”); the title overlapping the scene is “not a huge deal”; the back-to-Work link is maybe redundant; “on mobile it's kind of busy”. Agreed to the assistant's plan with “Yeah”.
- **Decision:** at ≤700px the status strip is gone sitewide (phone chrome 136 → 104px); a study's head is its title over its scene again, without the “← Work” link or the meta line, 240px tall at least, the title at its foot. The year and scope stay below in the intro's Role/Timeline; Work stays one tap away in the nav. Desktop unchanged.
- **Assistant's choices inside it:** the 700px breakpoint, the 240px head, the title at the foot, keeping the 2.4 widening so subjects stay whole.
- **Status:** his direction; committed and pushed with PX-84 to PX-87 on his word.

## 0186 — A tight cutout behind study titles

- **Date:** 2026-10-13
- **Direction:** Timothy: “need some very subtle cutouts for the project names on case studies. Like what we did before”.
- **Decision:** the study title's knockout is tight and nearly full: depth 0.85, feather 1 cell (was 0.6 and 3), still hugging the ink with rounded corners. At 0.6 the scene ran through the letters on phones; full depth with the old feather cut a visible hole. All widths; the labels' clears unchanged.
- **Assistant's choices inside it:** 0.85 and 1.
- **Status:** his direction; committed and pushed with PX-84 to PX-87 on his word.

## 0187 — The study head is the title alone, at every width

- **Date:** 2026-10-13
- **Direction:** Timothy, on the desktop head's “← Work” link and year-and-scope line: “honestly. get rid of this on desktop too”.
- **Decision:** the study head drops the back link and the meta line at all widths (0185 had dropped them on phones only); it is the title over its scene. Year and scope remain in the intro's Role/Timeline; Work stays in the nav; the share images keep their meta line.
- **Status:** his direction; committed and pushed with PX-84 to PX-87 on his word.

## 0188 — Home, Work and Contact edited down on phones

- **Date:** 2026-10-13
- **Direction:** Timothy picked the assistant's eight phone cuts (“2”, then “go”), after “on mobile it's kind of busy”.
- **Decision:** at ≤700px: Home's page texture ends a third of a screen past the hero (portrait screens); the cards lose their path bar and the year/scope line; the yellow “Case study” bar becomes a quiet text link (the card is a link too). Work loses the “Project index 01–09” label, the meta line on the four rows, and the year, scope and “View case study” on the index entries (each entry is a link). Contact loses its scope line and “See my work”. Desktop unchanged.
- **Assistant's choices inside it:** the eight cuts (proposed, then picked by him), the texture's fade (portrait = width under 0.9 of the height, over 1.0–1.3 screens).
- **Status:** his direction; committed and pushed with PX-84 to PX-87 on his word (“2”: do these, then push together).

## 0189 — No “Let’s talk”, no “Timothy Ali / Denver, CO”

- **Date:** 2026-10-13
- **Direction:** Timothy: “get rid of the lets talk on the contact page.”, then of the “Timothy Ali / Denver, CO” label: “drop these site wide”.
- **Decision:** both labels are gone from Contact at every width and from Contact's share image; the headline takes the top of the column (48px under the strip on desktop, was 24 under the label row). The status strip's “Denver, CO” and Toolbox's “By Timothy Ali” are other elements and stay.
- **Assistant's choices inside it:** the 48px top, leaving the strip and Toolbox alone.
- **Status:** his direction; committed and pushed on his “commit” / “and push” (2026-10-13).

## 0190 — Home's knockouts match the rest of the site

- **Date:** 2026-10-13
- **Direction:** Timothy: “need to make the knockouts on the landing page match the rest of the site now”.
- **Decision:** Home's field takes the study settings: hugging, rounded cutouts, pad 0, depth 0.85; the edge fades in over 12 cells, 96px (first built at 1, the studies' value; Timothy: “its too solid rn. it should fade in”, then at 5: “looks basically the same”), and the fade's curve is now (1 − t)², so the field starts returning at the cutout's edge instead of staying cleared most of the way out (site-wide; Contact and 404 thin a little less near their type). Big type (“i’m tim.” and the invitation's lines) thins the field to 15% behind it (depth 0.85; “i’m tim.” had no knockout before); small type, the actions, the work rows' copy and “Get in touch” clear it fully (were square, padded holes).
- **Assistant's choices inside it:** which elements count as big type, adding the name, the 12-cell fade, the curve.
- **Status:** his direction; committed and pushed on his “commit” / “and push” (2026-10-13).

## 0191 — Home's cutouts fit their words

- **Date:** 2026-10-13
- **Direction:** Timothy: “when "hi." gets typed out. the knock out gets taller than it normally is. also the knockouts for the resume and selected work button feel too big. same with the subheading box”.
- **Decision:** the name's cutout is measured on the letters on screen at the height of “i’m tim.” (`data-ink`), so “hi.” no longer grows it (the tall “h” and the hidden screen-reader copy had); with `hug`, flex and grid elements are measured by their words, so Resume, Selected work and the subheading cut out around their text, not their padding or the 46ch column; small type's cutouts fade over 3 cells (`clearFeather`) while the big type keeps 12.
- **Assistant's choices inside it:** `data-ink`, the per-box feather, 3 cells, applying the word measuring to every hugging field (Contact, 404, studies look the same).
- **Status:** his direction; committed and pushed on his “commit” / “and push” (2026-10-13).

## 0192 — The status strip is the path, the place and the time

- **Date:** 2026-10-13
- **Direction:** Timothy: “lets clean up the status bar as well. theres some fluff that isnt necessary”.
- **Decision:** the scroll count (“+0000”, 0105), the coordinates and “SYS.OK” are gone; the strip keeps the path, “Denver, CO” and the Mountain-time clock (where he is and his hour, for someone hiring remotely). ≤900 Denver goes and the path shortens, as before; ≤700 there is no strip (0185). Share images regenerated.
- **Assistant's choices inside it:** which items were fluff and which stay.
- **Status:** his direction; committed and pushed on his “commit” / “and push” (2026-10-13).

## 0193 — Lighter mountains; the footer is the copyright line

- **Date:** 2026-10-13
- **Direction:** Timothy: “shrink the mountain images and get rid of this” (the footer's “// Designed and built by hand // EOF”).
- **Decision:** the mountain pictures are grey WebP (quality 90, lossless alpha), 351 → 73 KB each; the field reads only brightness and alpha, so nothing is lost (rendered Home differs by 0.1/255 on average). The PNGs are removed. The footer reads “(C) 2026 Timothy Ali” (the 0148 credit and “EOF” are gone).
- **Assistant's choices inside it:** WebP at 90, grey, removing the PNGs, dropping “EOF” with the credit.
- **Status:** his direction; committed and pushed on his “commit and push” (2026-10-13).

## 0194 — Toolbox edited down

- **Date:** 2026-10-13
- **Direction:** Timothy: “tool box page needs some of the same simplification we did elsewhere. theres tons of fluff etc that just adds noise”; he picked all twelve of the assistant's cuts (“1”).
- **Decision:** Landing: no “By Timothy Ali / App / CLI / MCP” row, no “macOS · Linux” beside the action, no “[01] / Lockup” or format tags in the tool story, no note under the demo, no eyebrow over “Automate your exports.” or “Terminal” on the command, “Release 1.1.1” and the “Released” plate become “v1.1.1”, the closing row is just “Get in touch”. Tool pages: no back link or number line over the title, no format tags under Exported files, no “[04] / 04” at the foot. CLI & MCP: no back link or label over the title. The Toolbox and CLI & MCP share images lose the same labels. Toolbox keeps its own look (0172).
- **Assistant's choices inside it:** the twelve cuts (proposed, picked by him), the share images following.
- **Status:** his direction; committed and pushed on his “commit and push” (2026-10-13).

## 0195 — Toolbox hero cutouts like Home's

- **Date:** 2026-10-13
- **Direction:** Timothy: “toolbox hero needs similar treatment for the knockouts”.
- **Decision:** the Toolbox hero's field takes Home's settings (0190, 0191): hugging, rounded, fading in; “toolbox.” thins it to 15% over a 12-cell fade (height fixed by `data-ink`), the lead and the button clear it over 3. The large rectangle around the hero copy is gone. The Toolbox share image follows. The field itself (bands, yellow) is unchanged.
- **Status:** his direction; committed and pushed on his “commit and push” (2026-10-13).

## 0196 — Selected work and Work as grids of cards; the eyebrows go everywhere

- **Date:** 2026-10-13
- **Direction:** Timothy: “i mean the weird eyebrow stuff. also. i think both the selected works and the work page should use a grid instead of a list of cards”, and yes to all six of the assistant's desktop cuts. “texture is fine as is.”
- **Decision:** Home's selected four, and on the Work page every study (Timothy: “for the work page. every case study should have a card.”; the selected four first, then the rest), are the design system's `.cards` grid (two columns, one on phones): cover on the dither mat, title with its arrow, the one-line description; the whole card is the link. Gone at every width: the path bar and “[01/04]” on the cards, the year-and-scope lines, “Selected work 01–04”, “Project index 01–09”, the index entries' numbers, year, scope and “View case study”, “End of index / 009”. The index tier (0077) survives only as order: its five follow the selected four in the same grid. Card titles step down a size when a word would not fit (`fitTitle`). On Home the cards keep the page's field around them (paper under their mat).
- **Assistant's choices inside it:** reusing `.cards`/`.card` rather than a new block, two columns, dropping the yellow Case study bar for the card's own arrow.
- **Status:** his direction; committed and pushed on his “commit and push” (2026-10-13).

## 0197 — The invitation as one block

- **Date:** 2026-10-13
- **Direction:** Timothy, on Home's “Tell me what you're / building. / Get in touch”: “lets refine this. feels disjointed”.
- **Decision:** laid out as Contact's head: “Tell me what you're” (Contact's display style, not the lead face) directly over “building.”, the link 448px wide right under them, all from the left. It was split across the page with the word and the link on the right.
- **Assistant's choices inside it:** matching Contact, the 448px link.
- **Status:** his direction; committed and pushed on his “commit and push” (2026-10-13).

## 0198 — The Work share image is the card grid

- **Date:** 2026-10-13
- **Direction:** Timothy: “redo the work share image”.
- **Decision:** “work.” at 172px on the left, a 3×3 grid of cards on the right, one per study, the cover on the card mat (no titles, no counter); the mountain strip behind as before. Replaces the head with “Project index 01–09” and four labelled covers.
- **Assistant's choices inside it:** the composition, covers without titles.
- **Status:** his direction; committed and pushed on his “push” (2026-10-14).

## 0199 — CLI & MCP trimmed

- **Date:** 2026-10-14
- **Direction:** Timothy asked how to trim the CLI & MCP page, then “do all of them then show me screenshots” (all five of the assistant's cuts).
- **Decision:** the four option tables are replaced by links to each tool page's CLI section (`#cli`), where the same tables live; “Print colors & type” and “Preview & saved work” are one “Advanced” section with one code block; Run keeps the command and its result (the failure is described in a sentence); the “Machine mode 01/02/03” eyebrows and the foot note are gone; the command line's seven notes are three (Inputs, Lists and switches, Output), one per row. No command or option is lost. 10,832 → 4,168px at 1440; 17,832 → 6,488px at 390.
- **Assistant's choices inside it:** the five cuts (proposed, picked by him), the condensed wording.
- **Status:** his direction; committed and pushed with 0200 on his “1” (2026-10-14).

## 0200 — CLI & MCP in one column; commands wrap

- **Date:** 2026-10-14
- **Direction:** Timothy: the side-by-side sections “end up with these big blocks of empty space underneath” the shorter column, and “you have to scroll horizontally to read the whole thing”.
- **Decision:** each CLI & MCP section is one column: heading and explanation (64ch), then the commands at full width under them. Code blocks wrap instead of scrolling; a wrapped line hangs two characters in under its start; flags and short values never break inside (`--out .` stays whole); a long path or JSON array may break anywhere. On phones a `# comment` drops under its command. Applies to every `Code` block, so the CLI section on each tool page wraps too.
- **Assistant's choices inside it:** one column (over a wider code column), the hanging indent, the word rules, comments under commands on phones.
- **Status:** his direction; committed and pushed on his “1” (2026-10-14).

## 0201 — The settings menu opens over the status strip

- **Date:** 2026-10-14
- **Direction:** Timothy: “the hit box for the motion toggle is broken”.
- **Decision:** above 700px the status strip (same z-index as the header, later in the page) sat over the open settings menu and took the clicks on Motion and the top of Theme. The header is now one layer above the strip, so the menu covers the clock and both rows take clicks across their whole box.
- **Assistant's choices inside it:** the fix (stacking order).
- **Status:** a bug fix on his report; committed and pushed on his “commit and push” (2026-10-14).

## 0202 — Narrow-width fixes: cards, hero actions, Contact knockout

- **Date:** 2026-10-14
- **Direction:** Timothy, with screenshots from a narrow browser pane: “the layout breaks”, “at smaller widths the case study cards overflow off screen”, “contact page hero text is underneath the ascii art here”.
- **Decision:**
  - **Cards:** below 700px the card grid is `minmax(0,1fr)` (was `1fr`) and a card has `min-width:0`. A figure holds a pixel height worked out from its width; with `1fr`, after the window narrowed, that height kept the card at its old width, so cards ran off the right edge until a reload.
  - **Hero actions:** below 900px Selected work and Resume join the flow under the copy (was below 700); from 701 to 899 the typed line ran under them.
  - **Contact knockout:** the title's cutout matches Home's (depth 0.85, 12-cell fade, was 0.6 / 3), so the title no longer sits on the art on phones.
  - **Card arrow:** at 480 and below the card's arrow is hidden and the title takes the full width; “POCKETWATCH” ran into the arrow at about 375.
- **Assistant's choices inside it:** all four fixes and their breakpoints.
- **Status:** bug fixes on his report; committed and pushed on his “commit and push” (2026-10-14).

## 0203 — On tall screens the hero's picture reaches the text

- **Date:** 2026-10-14
- **Direction:** Timothy, with phone and tablet screenshots: “hero content still appears outside of the hero”, “does it on tablet as well”.
- **Decision:** on any screen taller than it is wide, the mountains are sized like the landscape shot's (at least 0.8 of the screen tall, cropped at the sides) with their foot on the first screen's foot, and the planet sits just above the peaks (`cy` 0.4 → 0.42). Before, they were sized to the width with their foot at 0.58 of the screen, so the name and buttons stood on empty ground under a small picture. This reverses the earlier portrait choice to keep the peaks in open sky above the copy.
- **Assistant's choices inside it:** the sizing and positions (after trying the foot at 0.86 and at 0.74, which buried the peaks or kept the gap).
- **Status:** his report; committed and pushed with 0202 on his “commit and push” (2026-10-14).

## 0204 — A card title's last step is 20.625

- **Date:** 2026-10-14
- **Direction:** Timothy: “fix the pocketwatch title at 320”.
- **Decision:** `fitTitle` gets one more step after 27.5: 20.625/24 (`data-fit="20"`), the PARC Pixel Bold pixel at 1.5px, whole device pixels on the 2× screens 320px phones have. At 320 it applies to Pocketwatch, Jade Aesthetics and FirstStrike Research (each had a word wider than the card); from 360 up nothing changes. Hyphenating was tried first: the browser has no break for “Pocketwatch” and split it “POCKETWAT / CH”.
- **Assistant's choices inside it:** the step and its size.
- **Status:** his direction; committed and pushed on his “commit and push” (2026-10-14).

## 0205 — The tool pages' CLI section in one column

- **Date:** 2026-10-14
- **Direction:** Timothy: “put the tool pages' CLI section in one column too”.
- **Decision:** on each tool page, CLI & MCP is the heading, the explanation (64ch), then the example command, the options table and the setup link under it, as on the CLI & MCP page (0200). “When to use it” and “Exported files” keep their two columns. In the options table a choice list breaks only after a “|”, never inside a choice (“library-remove” stays whole).
- **Assistant's choices inside it:** the break rule in the options table.
- **Status:** his direction; committed on his “commit” (2026-10-14), not pushed.

## 0206 — The mobile audit's 32 fixes

- **Date:** 2026-10-14
- **Direction:** Timothy: “do a full audit throughout the site on mobile. see if you spot anything that would be bad for users or could be improved”, then on the 32 findings: “do them all”.
- **Decision:** all 32 findings in `docs/iterations/pixel-v2/104-mobile-audit/findings.md` fixed. The main points:
  - The texture field redraws only when it changes, and the page-tall Home canvas is capped at 2× density.
  - Videos have a play button and a pause button. Phones get small encodes (xrp.cafe 8.5 MB → 0.44 MB) and WebP posters.
  - Study images get phone-sized `sizes`. Phone crops cover Toolbox, Pocketwatch, First Ledger and the three product covers. A study shows its first image on the first screen, with the meta list after the work. Captions sit above their image in the reading face, and reading text is 16/24 on phones.
  - Hover rules apply only where a device can hover. Main actions, nav, settings and demo controls get 44px touch areas. The dim grey is .65 on light grounds.
  - Toolbox tells phones it is desktop software and offers to send the link. Tool options fold away on phones. CLI & MCP gets a jump list.
  - The 404 page loses its label row and its second link. Work ends on the invitation row. Smaller fixes: PARC Pixel is inlined, the Home hero holds its prerendered text before typing, the contact form shows a message without JavaScript, and a grid's card titles share one size.
- **Assistant's choices inside it:**
  - The phone crops and which PARC/Jade images are desktop-only.
  - Captions above images, the 16/24 reading size, and the video button design.
  - The Toolbox phone note's copy, the 404 cuts, the Work end row, and the jump-list labels.
- **Status:** his direction; implemented, uncommitted.

## 0207: The overnight review's fixes

- **Date:** 2026-10-14
- **Direction:** Timothy asked for four review agents (SEO and site health, code audit, simplification, optimization) and a digestible list, then said: “Let’s do all of them except 23. For 30 go with option 2”.
- **Decision:** every item in `docs/reviews/2026-10-14-overnight-review.md` except subsetting Jacquard 24 (23).
  - **Contact form:**
    - limited to 5 messages per address per 10 minutes, through the analytics Redis;
    - posts from another origin are refused;
    - the honeypot field is renamed so autofill leaves it alone;
    - bad input and a failing Resend call get a clean answer.
  - **Video:**
    - the Play button now works after a refused autoplay;
    - the desktop xrp.cafe file was re-encoded (8.7 → 0.79 MB);
    - PARC's 2:24 clip waits for a tap on phones.
  - **Texture field:**
    - with motion off it stays still under the pointer;
    - its loop sleeps between ticks and off screen;
    - the knockout is cached per row and skips far boxes;
    - the canvas backs at 1× (pixel-identical on 2× and 3× screens);
    - PARC's palm is worked out once per tick.
  - **Metadata:**
    - titles and descriptions come from the layout's load;
    - every study title says what the project is;
    - each page's structured data names the person and the site;
    - case studies are `article`;
    - the share alt text ends its sentence;
    - the analytics beacon has no redirect;
    - the Home heading carries “Timothy Ali” for screen readers and search, Timothy's pick (option 2).
  - **Loading:**
    - fonts are latin-only, and the two unused font packages are removed;
    - metric-matched fallback faces stop the text shifting when fonts arrive;
    - `/hero/` images are cached;
    - Home's covers are no longer high priority;
    - WebP screens are encoded at q80;
    - a 1280 rung replaces 1200, with card `sizes` measured.
  - **Security:** a Content-Security-Policy from SvelteKit (hashes, no other origins).
  - **Accessibility:**
    - code blocks are named figures;
    - the status strip loses its silent label;
    - Toolbox switch rows are no longer labels holding buttons, and each switch has its own name.
  - **Cleanup** (pixel-identical, checked by parity):
    - a shared `Card`;
    - `Band` supplies the scene defaults;
    - one copy of the inner-page intro rules;
    - the Work-row CSS moved into the share-image route;
    - removed `IndexRow`, `fitTitle`, unused exports and nine stale review scripts;
    - stale comments and design-system docs corrected.
- **Also fixed:**
  - `derive.mjs --force` ignored the flag;
  - the share images' title fit, broken since 0206.
- **Assistant's choices inside it:**
  - the study taglines in the titles;
  - the rate limit and its message;
  - the honeypot's name;
  - the fallback faces' metrics;
  - q80;
  - PARC tap-to-play on phones;
  - the CSP directives;
  - which cleanups to do (the review's 13 and 14, demo bars and the invitation head, were left).
- **Outside the repo, still his:**
  - the apex → www redirect is a 307 in Vercel's domain settings and should be 308;
  - the résumé PDF's author field reads “Chromium”.
- **Status:** his direction; implemented and verified, uncommitted.

## 0208: the hero types onto a clear field, and its name sits on the dither's grid (2026-10-16)

- **Timothy's direction** (on his phone): the hero's typed line and name sat on top of the texture for a moment as they typed and "you can't really read it for a second"; and the hero copy no longer looked aligned to the same pixel grid as the background, most visibly in light mode's dither.
- **Typing:**
  - the knockout is measured on hidden copies of the whole name and the whole current line (`.ghost` in `Hero.svelte`), so the field clears before the first letter lands;
  - the name's thinned plate is the size of "i'm tim." throughout the loop, so it does not move behind the cursor;
  - a `field-measure` event on the band makes `Ascii` measure at once instead of at its next 160 ms tick.
- **Grid:**
  - cause: light mode dithers in 4px squares; the phone name at 129px has 3px glyph pixels and the tablet name at 258px has 6px, and neither can line up with 4. The phone baseline also sat on a half pixel;
  - Timothy's pick, of three mocked options (86px, 172px on two lines, keep 129): **86px on phones** (2px pixels);
  - by the same rule the tablet name (≤1100) is 172px (4px pixels); desktop stays 344px (8px);
  - line height equals the size, so Jacquard's baseline (34/43 of the size) lands on the 4px grid; padding makes the box up to the next 8px unit (88, 176).
- **Verified:** baseline and left edge on the 4px grid at eight widths, 320–1440, motion on and off; no overflow; `pnpm check`, 24 tests and `px61` pass.
- **Assistant's choices inside it:** the tablet size (follows his rule rather than a pick), the event name.
- **Status:** his direction and pick; committed and pushed on his word (2026-10-16). Evidence: `docs/iterations/pixel-v2/106-hero-grid/`.

## 0209: visit dates on the referrals, and tagged links for job applications (2026-10-18)

- **Timothy's direction:** "can we add dates to when these visits happened?" (the admin's Referrals table), and "a specific link i can use in job apps to know when people visit from a job app".
- **Dates:**
  - counts were already kept per UTC day, so each source now lists the days it was counted on, newest first (eight, then "+N more days"), with a Last visit column;
  - a day is the finest time there is: no times are stored, by the original privacy choice.
- **Tagged links:**
  - `https://www.timothyali.com/?via=acme` (any page; lowercase letters, digits and hyphens, up to 40) counts under the source "Link / acme";
  - the tag holds for the rest of that tab's visit, so every page the visitor views counts under it; a new tab does not carry it;
  - it works where a job site strips the referrer.
- **Assistant's choices inside it:** the `via` name, the "Link / " label, tab-long attribution, eight dates per row.
- **Status:** his direction; committed and pushed on his word (2026-10-18).

## 0210: design-system audit, all three batches (2026-10-19)

- **Timothy's direction:** "lets go through the entire codebase. want to make sure everything is using design tokens and components. opportunities to merge things etc. 1 opus agent and 1 codex agent." (Codex on `gpt-6-astra`, on his "either astra or 6.1 sol"). Shown the merged list of 35, he said "do all three".
- **The list:** `docs/reviews/2026-10-19-design-system-audit.md`; both reports in `…-reports.md`.
- **Visible fixes (batch A):**
  - text selection shows on the inverted panels (Contact note, Toolbox install, phone and command panels, admin totals) through one `.panel` block;
  - the Toolbox examples' buttons no longer slide on hover; Home's cards and hero chip show the yellow press;
  - the field cursors and three tools use the current ink and white;
  - admin notes and dates on cell-table sizes; the Options marker at its 16px cell;
  - the examples' file path truncates with "…"; the toolbar is held to whole pixels.
- **Merges and tokens (batch B):** `Cta` renders buttons; `QuietLink` for "All work" and the admin links; `.display-title` and `fitWord` for the page titles; shared figure styles and sizing; inner-page head rules in `layout.css`; `DemoReadout`, `DemoToolbar`, `DestinationRow`, `NextFoot`, `BuildingHead`, `PixelIcon`; `Cursor` takes a class and a `line` size; `--chrome-height`, `--focus-ring`, `--wipe-in`, `--pad-s/m`, `--col-side`, `--dim-on-fg`, a `--tint-*` scale; scene palettes and the gallery gap from `tokens.ts`; JavaScript breakpoints; image `sizes` without the 1440 cap.
- **Constants and cleanup (batch C):** site constants and the contact rules in one place (`src/lib/shared.js`, `$lib/site`); share images listed once (`socialPages`); one `pad`; dead code removed; `Cta` and `QuietLink` add `lbl` themselves.
- **Changes a visitor can see beyond the fixes:**
  - the error page is rebuilt on the 404's field and blocks;
  - the dim level on a light-theme panel is .55 (was .65);
  - "All work" on Home is a QuietLink (its arrow sits 8px from the words);
  - the CLI & MCP page's intro takes the tool pages' phone spacing (24px shorter);
  - the hero's down arrow is drawn in the text colour;
  - Toolbox's "Send to my computer" is a row action with the row hover.
- **Not done, on purpose:** image `w`/`h` vs `width`/`height`, the several meanings of `.pad` and `.intro`, anchor offsets, `PageFoot`'s link.
- **Assistant's choices inside it:** every name (`.panel`, `.display-title`, `BuildingHead`, `NextFoot`, `PixelIcon`, `--tint-*`, `shared.js`), what was merged and what was left.
- **Status:** his direction; committed and pushed on his word (2026-10-20, `d3f0ad4`).

## 0211: the click ring goes as far and as fast as the Toolbox hero's (2026-10-20)

- **Timothy's direction:** the Toolbox hero's ripple is "so much more responsive and like clean… I'd like to have that same behavior for all of these. It also… goes much further… And stays… rounder." Shown it with the accent ring everywhere: "I liked the inversion, though. But the animation feels smoother… I don't want it to just be yellow."
- **Cause:** the ring was sized and timed in field cells. The Toolbox hero's cells are 16px and the scenes' are 8px, so a scene's ring went half as far (123px against 246px) at half the speed.
- **Then:** "any way we can make it more of a water ripple? more fluid? take a look at my beyond the login project for the sign in page background click". The reference is `ascii-touch.ts`, uncommitted in that project's `ascii-interact` worktree: a ring with a soft, bell-shaped crest that fades as it spreads, fast and far, bending the landscape rather than painting over it.
- **Change:**
  - a click is a drop in water, measured in CSS pixels and seconds so every field ripples alike: a packet of crests 40px apart (at least four cells) runs out at 420px a second for two seconds, its strength falling with the square of its age;
  - the picture bends under it: each cell shows the field one or two cells along the water's slope;
  - a scene's crests invert the picture (0166, 0167); elsewhere crests light in the accent and troughs sink the field.
- **Then:** "slower, and more bend": 280px a second for 2.8 seconds (was 420 for 2), and the bend doubled, reaching up to four cells (was two).
- **Assistant's choices inside it:** every number (speed, life, crest spacing, packet width, bend), and keeping the inversion on crests only.
- **Status:** his direction; committed and pushed on his word (2026-10-20).

## 0212: every ring its own, and rings that interfere (2026-10-20)

- **Timothy's direction** (a pasted spec):
  - every press makes a ring, with no debounce; the cap goes up to 24, and past it the oldest ring fades out quickly instead of vanishing;
  - each ring is random: speed, lifetime, thickness, and shape (circle, diamond, square or stretched ellipse, at a random angle, with an optional wobbly edge);
  - real overlap: each ring is a wave with a crest and a trough, so a fast ring passing a slow one builds up or cancels out, like ripples in water.
- **Change (`Ascii.svelte`):**
  - each ring is the slope of a bell curve, a crest ahead and a trough behind, and rings add;
  - per ring: speed 180–380px a second, life 2–3.6 seconds, thickness 14–40px, an even pick of the four shapes at a random angle, a stretch of 1.5–2.4 for the ellipse, and an even chance of a wobble with 3–7 lobes;
  - past 24 running rings the oldest fades over 0.3 seconds;
  - the bend (0211) and a scene's inversion on crests carry over.
- **Verified:** with 24 rings running, the slowest frame was 17ms on Home (light and dark) and on Toolbox (headless Chrome, dev build). To keep it there, the water is worked out only for the rows on screen.
- **Assistant's choices inside it:** every range above, the even odds, and the 0.3-second fade.
- **Status:** his direction; committed and pushed on his word (2026-10-20).

## 0213: smaller ripples on phones (2026-10-20)

- **Timothy's direction:** "on mobile theyre too big i think".
- **Change:** a ring's speed and thickness scale with the field's width over 1200px, down to 0.4 on a phone, and its thickness never goes below one and a half cells. On a 390px phone a ring now runs 70–150px a second and is 12–16px thick; desktop is unchanged.
- **Assistant's choices inside it:** 1200px as full size, the 0.4 floor, scaling speed and thickness but not lifetime.
- **Status:** his direction; committed and pushed on his word (2026-10-20).

## 0214: the performance pass (2026-10-20)

- **Timothy's direction:** "lets now run a comprehensive performance optimization pass on the site. one fable agent and one astra agent", with Lighthouse where useful; shown the merged list (`docs/reviews/2026-10-20-performance-audit.md`, 17 items), "do all of it".
- **The field (`Ascii.svelte`, items 1–5):**
  - every change asks for one paint, shared: with motion off, the rows on screen paint in the next frame and the rest in idle time; the theme's first run draws nothing (Home used to draw its page-tall field whole four times as it started);
  - a row is painted again only when its values, its knockout, or the heat and rings over it changed; between ticks only the heat's and the rings' boxes repaint;
  - a resize acts only on a real change (canvas size, screen rows, place on the grid, the picture's layout);
  - the pointer keeps the field painting every frame for 2.4 seconds after it moves (was 4.1, a ring's whole life); heat under 0.02 is dropped; rings keep it painting while they run;
  - the loop sleeps in a hidden tab;
  - light mode's dither is written as pixels a row at a time.
- **Off screen (item 6):** the hero's typing loop waits wherever it is while the hero is off screen or the tab is hidden, and goes on from there (it ran its line out, then polled every 300 ms); the strip's clock stops in a hidden tab and on phones, where the strip is hidden.
- **Loading (items 7–12):**
  - every page's CSS is inlined in its HTML (`inlineStyleThreshold`);
  - the project catalog is read in server loads at prerender: Home, Work and each study ship only what they show;
  - Home preloads the hero's mountains;
  - Toolbox loads Lockup with the page and the other three demos in idle time or when picked; Convert no longer encodes a JPEG for WebP alone;
  - studies stop preloading Jersey 15, which they never set;
  - chunks under 4 KB merge.
- **Visible (items 13–15, the assistant's calls under "do all of it"):**
  - a photograph's 2400px WebP is encoded at quality 70 (was 82; it is only seen at 2×); screens keep 80;
  - PARC's clip is re-encoded at 3.7 MB (was 5.2 MB) and still plays on its own; a plain lighter encode lost the faint clouds, this one keeps them;
  - phone crops are chosen by the page's phone width (was the full window), and a figure in an uneven row by its own share of the row (PARC's wide sign now gets a larger file).
- **Other (16, 17):** the contact form counts a sender in one atomic call, with one retry and a 1.5-second limit past which the message goes through; the six PARC Pixel files the font tool writes moved from `static/fonts/` to `tools/fonts/out/` (nothing loaded them; `base.css` inlines two).
- **Assistant's choices inside it:** every number (2.4 s, 0.02, 4 KB, quality 70, CRF 27 with aq-mode 3, 1.5 s), idle-time loading of the other demos, keeping the PARC clip autoplaying instead of tap-to-play, moving the font files rather than deleting them.
- **Status:** his direction; committed and pushed on his word (2026-10-20).

## 0215: the copy pass (2026-10-21)

- **Timothy's direction:** have a Codex agent go through the copy across the whole site so it "seems human written, sounds like natural language, doesn't feel robotic"; after reading the review (`docs/reviews/2026-10-21-copy-review.html`, 112 edits plus three lines Timothy had set), "apply all, and yes to O1–O3".
- **Change:** all 112 edits across the studies (cards, leads, paragraphs, captions, alt text), Toolbox (summaries, guides, options, CLI and MCP lines), search and share descriptions, the contact form's email hint and the 404's description. O1 and O2: the hero reads "Product designer. I design interfaces and design systems, and build the front end. Based in Denver and open to remote work, full-time or contract." O3: the Toolbox heading reads "Four tools / in one app."
- **Kept:** facts, numbers, names, quotes, commands, the 0146 statement and the slogans.
- **Assistant's choices inside it:** Codex (gpt-6-astra, two passes) found the lines; Claude wrote every rewrite; the Toolbox description was cut to 159 characters so `seo:check` passes.
- **Status:** Timothy's direction; committed and pushed on Timothy's word (2026-10-21).

## 0216: the sound link under the Do Androids Dream? clip (2026-10-21)

- **Timothy's question:** "need a way to play audio for the androids video no?" The clip on the site is silent (0139); the only way to the sound was the "With sound" row in the study's details, far from the video. Shown three options (a link under the clip, a YouTube embed, leave it), Timothy chose the link: "do 1".
- **Change:** "Watch it with sound on YouTube →" under the study's hero clip, for any study whose hero is a video and that has a `watch` link. On phones, where that link sits right above the details, the details' "With sound" row is hidden so the link shows once.
- **Assistant's choices inside it:** the wording, hiding the duplicate on phones only.
- **Status:** Timothy's direction; committed and pushed on Timothy's word (2026-10-21).

## 0217: the pointer's swell, after Beyond the Login (2026-10-21)

- **Timothy's direction:** "lets take a lok at the hover interaction for the ascii stuff", "take a look at the beyond the login projects sign in page for inspo", "i want something similar here".
- **Change** (`Ascii.svelte`, ported from `ascii-touch.ts` in Beyond the Login):
  - the cooling trail is gone; one soft swell eases after the pointer, rises while it moves and settles about a second after it stops or leaves;
  - it thickens the field a little and bends the picture outward round it, like a lens, in the field's own colours;
  - hovering no longer turns fields yellow; a click's ring still does.
- **Assistant's choices inside it:** the swell's size (112px across fields of either cell size), the lens strength, half the old brightening, dropping the yellow on hover, and keeping Beyond the Login's follow, rise, fall and rest timings.
- **Then, on Timothy's pick "2 and make it smaller as well":** the swell is 72px across (was 112; the `reach` default is 4.5 cells of a 16px field) and its lens 0.85 (was 0.6), so what is under the pointer is magnified about five times at the centre.
- **Then, on "lets also add a bit more lens to the click interaction as well. to the waves":** a ring bends the picture under it more, `WAVE.bend` 2.6 → 4.2 and its most 4 → 6 cells (the assistant's numbers).
- **Toolbox app:** ported on "port it to toolbox" (`src/renderer/src/ui/Ascii.svelte`, app commit `0721699`). Then, on "port the ripples to the app too", the site's water rings replaced the app's single ring (app commit `174e1e3`): same `WAVE` ranges, bend and cap.
- **Status:** Timothy's direction; committed and pushed on Timothy's word (2026-10-21), site and app.

## 0218: the field paints only what changed, as pixels (2026-10-22)

- **Timothy's direction:**
  - "anyway we can optimize these background animations to make them significantly more performant? launch an opus, a fable, and a codex agent";
  - then "let's rerun codex and prompt it better", "I want to make sure it has enough freedom", and "let's also run a sol 6.1 agent";
  - shown the merged list (`docs/iterations/pixel-v2/115-field-paint/agents/`), "2": items 1–5, no frame cap.
- **What the four agents found** (Opus, Fable, Codex Astra, Codex Sol 6.1, each with a measured prototype):
  - the field repainted ~60 times the cells that changed, one `drawImage` per glyph;
  - "idle ~50 ms/s is inherent" (0214) was wrong: at the top of Home about 0.4% of cells change a tick.
- **Change, site** (`Ascii.svelte`, `scene.ts`; built on the Opus prototype):
  - each cell remembers what it shows and is written only when that changes;
  - glyphs are pixel tiles made from their bits, written into the row's image (no sprite canvases);
  - each ring keeps its cells' distances and walks only its band;
  - `sceneCell` marks cells that never change (`s: 1`) and the field works them out once, and the page texture's empty third skips its noise;
  - props are read once a row, the canvas's place once a frame, the knockout is redone only near text that moved, and only the rows rings wrote are cleared.
- **Change, Toolbox app** (`Ascii.svelte`, from the Codex Astra prototype):
  - the field is worked out once a tick, not every redraw;
  - each cell is drawn only when its sprite changes;
  - colours are read on a theme change or resize;
  - ring distances are kept.
- **Not done, on Timothy's pick:** no frame cap. **Not recommended by all four:** WebGL, lower-resolution noise or approximate maths (pixel changes), a worker.
- **Assistant's choices inside it:** which prototype to build on, keeping per-cell `drawImage` in the app (16px cells, few of them), the 24-row margin of the ring distance cache.
- **Status:** Timothy's direction; committed and pushed on Timothy's word (2026-10-22), site and app (`596cf8c`).

## 0219: Sonde and Pocketwatch hidden for now (2026-10-24)

- **Timothy's direction:**
  - after an interview where he "choked on presenting one of my projects": "i think basically all the others arent really telling the story of the design process or the evolution of the design", with PARC and Toolbox the exceptions;
  - shown a question sheet for rewriting Sonde around its history (consolidation, pricing changes, shutdown, revival), "honestly. i think we just hide sonde and pocketwatch for now."
- **Change:**
  - both entries carry `hidden: true` in `src/lib/work.ts`; studies, covers and copy stay in the data to come back;
  - on "promote two, commit and push", the selected four are Toolbox, PARC, Jade Aesthetics and First Ledger (the assistant's picks, in that order); the index is xrp.cafe, FirstStrike and Do Androids Dream?; every count renumbers from the visible set (01–07);
  - `/work/sonde/` and `/work/pocketwatch/` redirect to `/work/` with temporary (307) redirects in `vercel.json`, for links already sent out.
- **Reverses for now:** 0132's selected four. The assistant had argued Sonde's history is its strongest product story; the call to hide is Timothy's.
- **Reverses:** 0132's index placement of Jade and First Ledger. The assistant had recommended keeping two cards.
- **Open:** the résumé and LinkedIn still name both hidden products; Jade and First Ledger studies still lack process (next rewrite candidates).
- **Superseded by** 0241 for Sonde, which is back in the index with a rewritten study. Pocketwatch stays hidden.

## 0220: Toolbox 1.2.0 on the site (2026-10-26)

- **Timothy's direction:** update the site for Toolbox 1.2.0, the first Rust/Tauri release, with new screenshots of the 1.2.0 app; keep macOS and Linux versions separate (Linux may stay on 1.1.1); Windows is back for 1.2.0, unsigned, with a note on SmartScreen. Prepare only.
- **Facts used** (app repo `docs/port/DECISIONS.md`, `docs/AGENTS.md`): the console and the model layer left in 1.2.0; the organizer became `organize_scan`, `organize_apply` (with `dryRun`), `organize_undo`, `organize_history` and `toolbox organize …`; Edges (`edgeSmoothing`) on every tool; `toolbox --version`; the app opens on the projects index.
- **Timothy's answers:** the Lockup screen shows PARC's stacked logo (`PARC_BOGO-02.svg`) instead of the Pocketwatch mark, since Pocketwatch is hidden (0219); regenerate the Work collage share image; the Windows installers are `Toolbox-Setup-<version>.exe` and `Toolbox-Setup-<version>-arm64.exe`.
- **Assistant's choices inside it:** the study's new paragraphs and timeline wording; the seeded projects on the home screen (Less Noise, Acme, Cobalt Studio, Birch & Co); motion on in the screens; the Organize section after Serve; showing natively measured sizes in the Convert screen (the browser stand-in can't encode WebP); regenerating the study cover from the new home.
- **Status:** approved by Timothy and published on 2026-10-26 with the v1.2.0 GitHub release.

## 0221: admin download counts that agree (2026-10-27)

- **Timothy's direction:** improve the admin page and its analytics; "stats disagree with each other. we have downloads for the latest 1.2 release but also no downloads in the last 90 days."
- **Cause found:** the 90-day figure was clicks on this site's links (signed-in browsers excluded); the 1.2 figure was GitHub's all-time file requests (releases page, updater, own tests, bots). GitHub reports no per-period counts.
- **Change:** daily snapshots of GitHub's counts (admin loads and a daily Vercel cron) give GitHub downloads for the selected period; cards for page views, site clicks, GitHub in the period and GitHub all time; the build table gains the period, publish date and file kind; `-win.zip` reads as Windows; a notice for site links whose file isn't in a published release; middle clicks count (PX-118).
- **Status:** approved by Timothy ("3": commit, push, and a read-only check of production clicks) on 2026-10-27.

## 0222: Toolbox 1.2.1 on the site (2026-10-27)

- **Timothy's direction:** push the app and add the new builds to the site; he picked 1.2.1 (over 1.3.0) for the release that adds the app's check for updates.
- **Change:** `APP.version` and the Windows and Linux `VERSIONS` are 1.2.1, so all eight download links follow. No copy changes.
- **Status:** published on 2026-10-27 with the v1.2.1 GitHub release (which also carries the updater's `latest.json` and `.app.tar.gz` files).

## 0223: accurate tracking of visits, sources, downloads and app use (2026-10-27)

- **Timothy's direction:** "i want really accurate tracking of everything. site visits, where theyre from, how many downloads for each build of the app, etc." Of the assistant's seven proposals (counted download links, visit sources, places, an unblocked endpoint, more events, app update checks, monthly unique visitors): "do it all".
- **Change:** PX-120; `docs/admin-analytics.md` has the measures and their limits.
- **Assistant's choices inside it:** a visit ends after 30 minutes idle or a new source; visitors are counted per calendar month; active time stops after 90 seconds without input; downloads count once per person, file and day; the update check stays on click, as the app's own decision has it (no automatic check), so installs checking counts only people who click Updates; the browser keeps the visit's arrival in `localStorage` for 30 minutes.
- **Status:** site pushed on Timothy's word ("Push the site.") on 2026-10-27. The app change is prepared in the app repo, uncommitted, for its next release.

## 0224: Toolbox 1.2.2 on the site (2026-10-27)

- **Timothy's direction:** "ship this new build" (the app's check for updates through timothyali.com, 0223). GitHub Actions is blocked by billing and he won't pay for it, so of the Windows options he picked building on the Mac (over Mac and Linux only, or GitLab's runners).
- **Change:** `APP.version` and the Windows and Linux `VERSIONS` are 1.2.2, so all eight download links follow. No copy changes.
- **Known risk, his call:** the Windows installers were cross-compiled on the Mac (app repo `crates/app/scripts/windows/cross-build.sh`) and have not been run on Windows; the runners' tests and installer checks didn't run.
- **Status:** published on 2026-10-27 with the v1.2.2 GitHub release (all 14 files, `SHA256SUMS`, the updater's `latest.json` and `.app.tar.gz` files).

## 0225: playing with the field selects no text (2026-10-27)

- **Timothy's direction:** "need to make sure that when you clicking around playing with the bg animations that random text doesnt get highlighted"; he noticed it doesn't happen on Windows.
- **Cause found:** macOS browsers select the nearest words on a double or triple click beside text, and a drag selects from wherever it starts. The hero's h1 and intro are page-wide blocks, so a press beside their words targets them, and the old guard (0211 era) only stopped double clicks on the bare field outside text elements.
- **Change:** `Ascii.svelte` asks whether a visible character is under the pointer (`caretPositionFromPoint`, so the sr-only and ghost copies don't count). A press on the bare field starts no selection and clears any selection and focus; presses on words, links, controls and pictures act as usual. Ripples are unchanged (they run on `pointerdown`).
- **Status:** approved by Timothy ("b. 1": keep it and push it live) and pushed on 2026-10-27.

## 0226: the contact relay becomes a SvelteKit route (2026-10-27)

- **Timothy's direction:** fix the site so the app's update-check URL (`/api/update/{{target}}/{{arch}}/{{current_version}}?bundle={{bundle_type}}`, baked into Toolbox 1.2.2+) works, without changing the app; keep the contact form working.
- **Cause found:** Vercel's handling of the root `api/` folder adds `^/api(/.*)?$ → 404` before SvelteKit's dynamic routes (PX-123).
- **Change (assistant's proposal):** move `api/contact.js` into `src/routes/api/contact/+server.ts` and keep the repo free of a root `api/` folder, over a `vercel.json` rewrite that would depend on the adapter's internal function names.
- **Status:** approved by Timothy ("Yes: commit and push, check production with curl, and also send one real test message through the form.") and pushed on 2026-10-27.

## 0227: Toolbox 1.2.3 on the site (2026-10-27)

- **Timothy's direction:** ship the macOS selection fix as 1.2.3 ("a. 1") so his Mac can update from inside the app.
- **Change:** `APP.version` and the Windows and Linux `VERSIONS` are 1.2.3, so all eight download links follow. No copy changes.
- **Status:** published on 2026-10-27 with the v1.2.3 GitHub release, whose `latest.json` the app's update check now reaches through `/api/update` (0226).

## 0228: the design audit's findings, all fixed (2026-10-28)

- **Timothy's direction:** run a design audit with three reviewers (Opus, Fable and Codex 6.1 Sol), each using the `better-interface` review and clicking through the site, not only taking screenshots. From the merged list he picked "2": fix everything, including the findings only one reviewer raised.
- **Change:** PX-125. The 23 findings, merged (`docs/iterations/pixel-v2/125-design-audit/`):
  - **Focus:** `.panel` declares `--focus-ring` again, so the ring is the panel's accent (restores 0106; 0210's token had fixed it to the page's accent, 1.27:1 on the white panel). The settings menu is a `.panel`. The swatch chips show the ring. The clip's play and pause are one button. Lockup's Continue focuses the review heading and Back returns to Continue. The contact form's Send is `aria-disabled` while sending, so it keeps focus.
  - **Reflow:** tool page titles use `fitWord`, the phone send-link label wraps beside its arrow, and the Toolbox picker has two columns at 900 and below.
  - **Contrast:** `--dim` on the dark ground is .75, and on the light theme's ink panel too (was .55, APCA Lc 40). With `prefers-contrast: more`, dimming is off. Captions and download notes are `.read-s` at every width (`.phone-read` is gone).
  - **States:** the page-foot link, download links and the CLI page's jump links have hover and press. The page-foot note dims, not the whole footer.
  - **Names and copy:** the nav numbers are `aria-hidden`; the status strip is `aria-hidden`; the theme toggle drops `aria-pressed`; the phone step buttons keep their words for screen readers; Home's link reads "Resume (PDF)".
  - **Behaviour:** Cmd/Ctrl+Enter sends the contact form. A refused share sheet falls back to the clipboard, and the result is announced. The plate swatches' touch margins no longer overlap.
- **Assistant's choices inside it:** `--dim` at .75 (Opus's measured value); two picker columns from 900 down, not a new 760 breakpoint (0075); a focused or hovered menu row lights to the page's ground, with the press as the accent.
- **Status:** applied and verified locally (`fixes/verify.mjs`, 33 checks pass); his “I think this is good”, then pushed with 0229 on 2026-10-28.

## 0229: Toolbox 1.2.4 on the site (2026-10-28)

- **Timothy's direction:** ship design batch A as 1.2.4 ("1"), with the fixes a second design audit found before release ("1").
- **Change:** `APP.version` and the Windows and Linux `VERSIONS` are 1.2.4, so all eight download links follow. No copy changes.
- **Status:** published on 2026-10-28 with the v1.2.4 GitHub release; `/api/update` already answers with its feed.

## 0229: "Designer", not "Product designer" (2026-10-28)

- **Timothy's direction:** reposition the hero line under his name as a design generalist or just "designer": "I don't want to be too specific and put myself in a box." It may need to change across the site, Contact included. His LinkedIn headline already reads "Interfaces, design systems, brands, and websites." On "and build the front end": "sounds corny and these days with ai i think is implied."
- **Change:** PX-126.
  - **Hero:** the first line is "Designer.", and the second is "I design interfaces, design systems, brands, and websites." (his LinkedIn list).
  - **Home:** the title is "Timothy Ali / Designer". Home's description and share image match.
  - **Work and Contact descriptions:** they drop "product designer" and "front-end".
  - **JSON-LD:** `jobTitle` is "Designer", and `knowsAbout` leads with interface design, design systems, brand identity and web design.
  - **Share images:** regenerated.
- **Supersedes:** 0172's sitewide "Product designer" wording. 0132's product positioning narrows to one of four listed areas.
- **Assistant's choices, awaiting his eye:** "Designer." over "Design generalist." (the assistant's recommendation; he answered with the LinkedIn wording). Contact's description shortened to "contract work on interfaces, brands, and websites" to stay under the description limit. Contact's page-foot note reads “Interfaces / brands / websites” (was “Interface / motion / code”; his pick, “1”).
- **Status:** approved by Timothy (“1”: change the Contact note, then commit and push both passes) and pushed on 2026-10-28. The résumé PDF is handled privately and is unchanged here.
- **Résumé, 2026-11-05:** the hosted `static/resume/Timothy-Ali-Resume.pdf` is now the private builder's new Designer track (title "Designer", his four areas, no front-end claim; Sonde live again, Toolbox on three platforms). Pushed on his “1”.

## 0230: dragging the field (2026-10-28)

- **Timothy's direction:** besides the click and the hover, add something for click and drag ("like ripple follows your mouse kind of thing... We can be creative as well"). He asked to prototype all five proposals, then "can we combine 1,2, and 4?" (wake, bow wave, slingshot), then of the combination: "i like this. lets add it."
- **Change:** PX-127, in `Ascii.svelte`, so every field has it. A press on the bare field rings as before.
  - **Drag:** it leaves a wake (small round rings every 28px) and a 44px trench that pushes the picture aside and springs back, overshooting once.
  - **Hold still:** it charges for up to 1.4s; the swell grows and pulls the picture in. Letting go fires a ring sized by the charge, plus an echo.
  - **Where it runs:** mouse and pen only, with motion on. On a touch screen a drag still scrolls, and a tap still rings.
- **Assistant's choices inside it:** all the numbers (gap, trench width and spring, charge time, rest before charging, drain, firing threshold). Also: the draw and pan trials and the dev switcher are left out of the site, kept as `docs/iterations/pixel-v2/127-drag-lab/trial.patch`.
- **Toolbox app:** ported to the Rust texture crate (`crates/ui-texture`, field.rs and ascii.rs) as app commit d18ef89, committed locally and not pushed or released. The parity vectors pass unchanged, and `tests/drag.rs` covers the drag. A drag can't start on controls or `.selectable` data.
- **Status:** pushed as 8536a1e on 2026-10-28 and live.

## 0231: the second design audit's findings, fixed (2026-10-28)

- **Timothy's direction:** run the three-reviewer audit again (Opus, Fable and Codex 6.1 Sol), each in its own browser, clicking through every page with the `better-interface` review. From the merged list he picked "1": fix findings 1 to 10, plus A (more leading on the Toolbox reading text) and B (copy buttons on the CLI & MCP code blocks).
- **Change:** PX-128 (`docs/iterations/pixel-v2/128-design-audit-2/`).
  - **Focus under the chrome:** `:root` has `scroll-padding-top` of the chrome plus a unit, so Shift+Tab and anchor links never leave a control under the sticky header.
  - **High Contrast:** one `forced-colors` block. Fields and buttons are outlined in the system ink; the current page, the chosen tool and pressed chips take the system highlight. Nothing changes in normal rendering, so 0047 stands.
  - **Pressed card:** the body keeps its ink in dark (it went ink on ink).
  - **Tab order:** Contact's "See my work" comes after the form in the markup, placed by grid areas on a desktop. A study renders its details twice, beside the lead on a desktop and after the hero on a phone, one shown at a time.
  - **Clip button:** focused, it is a paper block with the ring inside; the pause stays visible while a clip plays.
  - **Toolbox send link:** a failure keeps the address on screen, wrapped, until the next try. Only "Link copied" clears itself.
  - **Contact form:** each note sits outside its `<label>`, so a reader hears "Email" and then the note once. The email note is "Enter an email address like name@example.com."
  - **Smaller:** the contact links wrap at 320; Palette's Remove moves focus to the next colour or Add color; Convert drops "On both platforms"; the Toolbox section head stacks at 900; download links are named "Download Toolbox for macOS, Intel" and so on for readers; a disabled demo step is at .5.
  - **A:** `.body.long` at 27/40 for the tool pages' paragraphs, the CLI & MCP side text and rules, and the options table.
  - **B:** `CopyButton.svelte` on every `Code` block and the `toolbox --mcp` plate. "Copy" reads "Copied" for 2 seconds in the accent, said once by a polite status. It copies the commands without their `# comments`, and is hidden without JavaScript.
- **Home's hero actions:** they were a `row-reverse`, so Tab went right to left on a desktop. On his "2" the résumé is now first in the markup and on screen at every width ("Resume (PDF)", then "Selected work"), so on a phone the résumé sits above the yellow block.
- **Assistant's choices inside it:** the clip ring inset 8px; rendering the study details twice rather than a CSS reorder; the copy button floating in the first line's corner; "Couldn’t copy the link. Open timothyali.com/toolbox on your computer."; the shorter email note's wording.
- **Status:** applied and verified (`fixes/verify.mjs`, 32 checks pass); committed and pushed on his "2" on 2026-10-28.

## 0232: Toolbox 1.2.5 on the site (2026-10-28)

- **Timothy's direction:** ship design batches B and C as 1.2.5 ("1 then 2", then "go ahead"), with the field drag from 0230 in it ("1").
- **Change:** `APP.version` and the Windows and Linux `VERSIONS` are 1.2.5, so all eight download links follow. No copy changes.
- **Toolbox app:** d18ef89, the drag from 0230, is now pushed and ships in 1.2.5.
- **Status:** published on 2026-10-28 with the v1.2.5 GitHub release; `/api/update` already answers with its feed.

## 0233: the Toolbox pages match 1.2.5 (2026-10-28)

- **Timothy's direction:** the Toolbox pages were "outdated and i dont think matches the app", then "Do it all": new screens, the four demos rebuilt, and every outdated claim fixed.
- **Screens:** the five screenshots, their phone crops, the study cover and the five share images that show them are from 1.2.5. Convert's phone crop is now the file list with its totals.
- **Demos:** each landing demo follows its 1.2.5 screen (design batches A–C): drawn checkboxes, Lockup's step tabs, the status line and one yellow primary, drawn icons, plain numbers, each tool's new sections. The status line says exports run in the desktop app, which replaces the touch-only note under the demo.
- **Assistant's choices inside it:** the site keeps its own example artwork and pixel faces; Lockup's padding starts at 10% and Convert on JPEG + WebP (the app: 0% and PNG), so the plate has room and the sizes show savings.
- **Copy:** Windows on CLI & MCP (the per-user install path, not on PATH, `| more`, the MCP path), Linux's AppImage, "swatch sheet", four alt texts, the study (shared type and dither in place of "terminal look"; in-app updates and the 1.2.4/1.2.5 design passes in the Outcome), and an update note in Download.
- **Status:** prepared and checked on 2026-10-28 (PX-130); committed on his word on 2026-10-29 and pushed with 0234 on his "2".

## 0234: the Toolbox tools as diagrams (2026-10-29)

- **Timothy's direction:** the landing demos were still "hard to follow what its doing"; a simple diagram "wouldve been much more effective", sized "to fill the available space ... at any widths". On his "1": keep Lockup's diagram, clear out the old demos, then Palette, Specimen and Convert the same way.
- **Change:** each tool on `/toolbox/` is one line: what goes in, an arrow, what Toolbox wrote. Lockup: the logo, then its 39 files under PRINT and WEB, a square each. Palette: the poster, its four colours, its six files. Specimen: the three type styles, the sheet, PDF and PNG. Convert: the PNG and the WebP and JPEG it became, a bar for each size. Under each, a count ("1 logo → 39 files") and the real files as a zip.
- **Type sheet:** on his word it is set in the site's own faces: PARC Pixel Bold (Display, 55 pt), PARC Pixel (Label, 12.5 pt), Jersey 15 (Body, 27 pt), on the site's grid and with hard edges. Jersey 15 was not on his Mac; on his "Use site's file" it is the site's WOFF, unpacked to a TTF in `~/Library/Fonts`.
- **Assistant's choices inside it:** one acme logo and one poster for all four tools; the count and the download share the line under the diagram, so nothing sits between the parts; every size a whole number of a unit (`--fu`), a 54th of the frame and a 32nd on a phone, where what goes in stands above what comes out; all four diagrams come with the page, so a pick swaps them at once.
- **Known nit:** the app prints the 12.5 pt Label as "13PT" on the sheet (it rounds); the PDF is set at 12.5.
- **Status:** prepared and checked on 2026-10-29 (PX-131); committed and pushed on his "2" on 2026-10-29.

## 0235: Toolbox 1.2.6 on the site (2026-10-29)

- **Timothy's direction:** "Remake it and update the app": ship the app's CMYK JPEG and EPS Creator fix (Toolbox 0050d02) as a release, then remake the Lockup sample from it.
- **Change:** `APP.version` and the Windows and Linux `VERSIONS` are 1.2.6, so all eight download links follow; `toolbox-options.ts` synced from the 1.2.6 CLI (header only).
- **Samples:** `samples.mjs` rerun with 1.2.6. Lockup's zip is 244 → 271 kB: its three PRINT CMYK (Color) JPEGs are now CMYK and every EPS's creator reads "Toolbox 1.2.6". Palette, Specimen and Convert came out byte-identical.
- **Status:** published on 2026-10-29 with the v1.2.6 GitHub release.

## 0236: the site moves to Cloudflare Workers (2026-10-29)

- **Timothy's direction:** "can we optimize the site for cloudflare and then migrate it over to that?", then "1" (deploy to a test address), the cutover steps in his Cloudflare dashboard, and "commit and merge".
- **Why (his words):** "i think its a better platform for hosting. and i want to support them. they opensource tons of shit and seem to be kind of for the people".
- **Hosting:** adapter-cloudflare 7.2.9 (8.x needs SvelteKit 3) in place of adapter-vercel. `wrangler.jsonc` holds the worker, `nodejs_compat`, the static assets and the daily 23:50 UTC cron; `svelte.config.js` wraps the adapter so the worker entry has the cron's `scheduled` handler. `vercel.json` is gone: old addresses are in the root `_redirects`, cache and security headers in the root `_headers`, and `hooks.server.ts` gives the worker's own responses the same security headers and HSTS.
- **Ported:** places come from Cloudflare's `request.cf` (were Vercel's `x-vercel-ip-*` headers); the contact form's rate limit keys on `getClientAddress()`; the SEO and share-image checks read `.svelte-kit/cloudflare`.
- **Assistant's choices inside it (proposed, kept):** a download and an app update check are counted after the redirect has gone (`waitUntil`), so a slow store never holds one up; the build adds a 308 for every page asked for without its slash, as Vercel did (Workers' own answer is a 307).
- **Cutover:** www.timothyali.com is a custom domain on the worker; timothyali.com is a 308 Redirect Rule to www that keeps the path and query. Zone settings: Email Address Obfuscation and Rocket Loader off (they inject scripts the CSP blocks), Always Use HTTPS on, HSTS 12 months (Cloudflare drops the header the site sends). Secrets were set with `wrangler secret`; Vercel would not export its five Secret-type values, so `AUTH_SECRET` and `ANALYTICS_SECRET` are new and `RESEND_API_KEY` is a new key.
- **Status:** live on Cloudflare on 2026-10-29 from a local deploy; committed and merged into `master` on his word the same day, and pushed on his "push" once Cloudflare's GitHub build was connected and Vercel's Git link was off. A push to `master` now deploys through Workers Builds. On his word the workers.dev address is off and the Vercel project is deleted.

## 0237: Departure Mono is the text face and the studies' reading face (2026-10-29)

- **Timothy's direction, in order:** "lets add departure mono here", then "i meant throughout the website i guess. it can replace plex mono. i also want to find a replacement to our sans serif. id like it to be pixel to match the rest of the site". Shown a specimen with three choices he said "1" (Departure Mono for Jersey's role too), then "Actually 3" (Departure Mono for the studies only, Jersey 15 kept). Seeing Departure Mono in a study: "yeah idk this doesn't work. Maybe geist pixel mono?", then "At least for the studies. I think we replace Jersey with departure mono though". Geist Pixel Square went into the studies at 26.316/40, its smallest whole-pixel size. Seeing it at 1440 he asked to "bump the captions a bit", said the fact labels "look weird being so small compared tot he copy below them", then asked "Does the body copy feel too big? It feels huge now". Shown a study in Departure Mono at 22/32, he asked "Maybe we make the fact labels PARC pixel bold?", then "Can we make bold smaller?", and chose "1": Departure Mono 22/32 in the studies with the fact labels in PARC Pixel Bold 13.75.
- **Why (his words):** "id like it to be pixel to match the rest of the site". Geist Pixel came out because the body copy felt "huge"; it cannot go below 26.316 and stay on whole pixels.
- **Supersedes 0137** (IBM Plex Mono for the studies) and Jersey 15 as `--face-text` (0046). 0136's study layout is unchanged.
- **Face:** Departure Mono 1.500 by Helena Zhang (SIL OFL 1.1), 11 cells/em. `.body`, `.body.long`, `.read` and `.read-s` 22/32; `.lead` 44/56 → 22/32 (≤700); root 22/32. Self-hosted Latin subset (6.6 KB) in `src/lib/fonts/departure-mono/`, preloaded on every page. `--face-read` is gone; `.read` sets `--face-text`.
- **Study fact labels:** `.meta dt` is PARC Pixel Bold 13.75/16, cell 1 (11px caps), still dimmed. The Bold row of the cell table gains cell 1.
- **Captions:** `.read-s` is 22/32 (was Plex 14/24, then Departure 11/16), told apart from the text by `.dim`.
- **Assistant's choices (proposed, kept in the build):** the sizes above; a fallback face sized to Departure's metrics; every `ch` measure scaled by 11/14 to keep its width (Departure's `ch` is 14px against Jersey's 11px); `.body` breaks a long word, and code words and option names wrap only when longer than the line, because the wider face pushed a Windows path, a JSON argument and an option name past a 320 phone. `@fontsource/jersey-15` and `@fontsource/ibm-plex-mono` are removed.
- **Also compared and not picked:** Geist Pixel Square (tried in the studies, too big at its smallest sharp size); PARC Pixel Bold 27.5 for the fact labels (louder than the facts, and the same as the point headings); Ark Pixel 12 and 10 (proportional, OFL). Pixelify Sans and Geist Pixel Grid were ruled out because their outlines are not on a whole-pixel grid; Tiny5 and Micro 5 have 5-cell caps.
- **Not changed:** the Toolbox app's Specimen sample still sets Jersey 15 as "Body" (`tools/toolbox/samples.mjs`, `SpecimenFlow`), because the app renders it from an installed copy.
- **Point numbers** ("02 / 11") stay PARC Pixel Regular 12.5; shown them in Bold 13.75, he said "Fine as is".
- **Status:** committed and pushed on his "Yeah commit and push", 2026-10-29.

## 0238: the status strip goes (2026-10-29)

- **Timothy's direction, in order:** "i also think we should get rid of the file path in teh status bar". Shown the strip with Denver, CO and the clock left, he asked "maybe we ditch it entirely?"
- **Why (his words):** "it was just visual clutter that wasnt needed."
- **Change:** no status strip at any width. The path (with its Decode and cursor), Denver, CO and the clock are gone, and so is the clock's timer. The sticky chrome is the header alone: `--chrome-height` 96 → 64 on desktop (104 on phones, unchanged), so the hero padding, a study's held point and `scroll-padding-top` move up 32px with it. Scrolling down hides the header on every width, as it already did on phones.
- **Supersedes** 0072 (shedding by priority), 0102 (the path decodes), 0105 (the ellipsis), 0109 (the visitor's clock) and the strip parts of 0185 and 0192.
- **Status:** shown at 1440 (Home and PARC); he said "yes" to keeping it gone and to the commit and push, 2026-10-29.

## 0239: Toolbox 1.2.7 on the site (2026-10-30)

- **Timothy's direction:** "1 and 2": push the app's `main` and release 1.2.7, Display P3 colour in Palette (Toolbox 087bf8e) plus dependency patches.
- **Change:** `APP.version` and the Windows and Linux `VERSIONS` are 1.2.7, so all eight download links follow. `toolbox-options.ts` synced from the 1.2.7 CLI: the header, and Palette's `entries` description now says a colour past sRGB can carry an `oklch` or `color(display-p3 …)` value.
- **Samples:** `samples.mjs` rerun with 1.2.7. Lockup's zip changes only its four EPS creator lines ("Toolbox 1.2.7"). Palette's zip is byte-identical: the poster's colours are inside sRGB, so no P3 values or P3 sheet. Specimen and Convert are byte-identical too.
- **Status:** published on 2026-10-30 with the v1.2.7 GitHub release.

## 0240: a page for Gryphon and Tome (2026-10-31)

- **Timothy's direction, in order:** "i also want to get a new page set up on my website for the gryphon and tome". Asked where the downloads should live while Gryphon's source stays private, he said "Yes, Toolbox way": the source moves to a private `tasyusef/gryphon-app`, a public `tasyusef/gryphon` holds only the README and the release builds, and `tasyusef/tome` goes public.
- **Change:** `/gryphon/`, with Gryphon's four downloads linked straight to the v0.1.0 release on `tasyusef/gryphon`, and Tome at `#tome`. `/tome` redirects there. The details are in PX-137.
- **Assistant's choices (proposed, kept in the build):** the route, the layout borrowed from the Toolbox landing, Tome as a section of Gryphon's page rather than a page of its own, and all of the copy.
- **Status:** pushed on 2026-10-31, after the Gryphon and Tome 0.1.0 releases were public. He has not reviewed the page yet.

## 0241: Sonde back, rebuilt, first in the index (2026-11-01)

- **Timothy's direction:** "need to update the case study with the new screenshots, branding, and capabilities", meaning "the case study in my portfolio website". Asked how, he chose:
  - the story leads with the new Sonde and keeps the first version as its history ("New first, v1 as history");
  - "Unhide it", with new share images and the `/work/sonde/` redirect gone;
  - "Index only": first in the Work list after the selected four, no Home card.
  - He also had the public mirror `tasyusef/sonde_os` synced to Sonde 2 and made public again; the study's Source row points there.
- **Change:** the Sonde entry in `work.ts` is rewritten and moved into the index tier, first; `/work/sonde` and `/work/sonde/` leave `_redirects`; new cover and share images. The details are in PX-138.
- **Facts used:** the Sonde repo's README, `docs/ARCHITECTURE.md` and `docs/plans/revival-2026-10.md` (the stack, the relay sizes, the $0 plan, why the first version shut down and what was shelved); the Sonde brand package notes (193 logo files from Toolbox's lockup, PMS 7405 C and Neutral Black C, a social kit for eight platforms); the old study (the first version's stack, features, pricing and shutdown).
- **Assistant's choices (proposed, kept in the build):** all of the copy and the section order; the data on screen (XRP Tip Bot, a MALLARD payment, ledger 108,052,570, Fuzzybear #703, RLUSD); which first-version screens stay (account overview, Smart Money detail, the balance card beside the new one); the cover (the home page under the horizontal lockup).
- **Timothy's reason for bringing it back** (given after the first commit): "while i cant afford to keep all the databases and cool ai features etc, i can essentially offer a better explorer ui and host it for free. This is the foundation of what i wanted in teh first place anyway. and maybe one day i can add some of those features back". It opens "Starting again", lightly edited into the study's voice.
- **Open:** the GitHub social preview for `sonde_os` can only be set in the repo's settings.
- **Supersedes:** 0219 for Sonde.
- **Status:** pushed on 2026-11-01 on his "yeah push".

## 0242: Sonde is AGPL-3.0 (2026-11-01)

- **Timothy's direction:** "also can we make sonde gpl 3?" Told that GPL-3 would leave the relay, which runs only on a server, free to modify without sharing, and that the MIT commits already published stay MIT, he chose "agpl 3, and yeah push both".
- **Change:** the Sonde study's Outcome says "open source under the GNU AGPL" (was "the MIT license"). The licence itself changed in the Sonde repo and the public `sonde_os` mirror (AGPL-3.0-only; the fonts keep their own licences).
- **Status:** pushed on 2026-11-01.


## 0243: the hero's grain is 6px in dark, 4px in light (2026-11-01)

- **Timothy's direction:** "can we make the dither/ascii size smaller?" Shown 8px (live), 6px and 4px in the hero lab, with three options, he answered "1": 6px cells in dark, 4px in light. He gave no reason.
- **Assistant's rationale for proposing it (not his):** at 6px the dark glyphs (5×5) still read as ASCII, where at 4px (3×3) they turn into a mosaic; at 4px the light dither squares are 2px and sit on the hero name's 4px pixels (0208), where 6px's 3px squares would not.
- **Then the study strips:** offered next steps, he picked "3": the same grain on the case-study heads.
- **Then Contact and 404:** he picked "2": the same grain there too, then push.
- **Change:** every scene band switches cell size with the theme (`sceneGrain` in `tokens.ts`, applied in `Band.svelte`): Home, the study strips, Contact, 404 and the error page. Dark draws 5×5 glyphs (`GLYPHS5`), light dithers at 2px. The knockouts' fades keep their width in px (96 and 24px by default). The share images will pick it up the next time they are generated. Details in PX-139.
- **Cost:** idle main thread at 1440 with no pan (dev build): Home dark 42 → 44 ms/s, light 62 → 105 ms/s; the strips (which tick faster) about double: Sonde 15 → 31 dark, 34 → 60 light; PARC 27 → 46 dark, 59 → 128 light.
- **Status:** pushed on 2026-11-01. The PX-139 parallax and pan ship only as the dev lab (`/dev/hero/`, a 404 in production).


## 0244: parallax and pan on Home, lightning more often, a softer name knockout (2026-11-01)

- **Timothy's direction:** after the lightning (PX-140), he sent the hero lab set to grain 6px, parallax on (far range 0.80, massifs 0.90, planet 0.60, stars 0.50) and pan on (swing 0.015, loop 30 s), with "lightning more often and these settings." Then, on the knockout behind the name: "i also wonder if we can get ridof the knockout behind the hero text. just the display stuff that says hi im tim", then "maybe we keep the knockout but make it less strong". He gave no reasons.
- **Change:** Home's parallax and pan use those values (no longer lab-only). A bolt comes about every five seconds instead of ten. The display name thins the field at depth 0.5 (other knockouts stay 0.85). The grain stays on 0243: asked whether the lab's 6px meant light too, he said "keep 4px in light". Details in PX-140.
- **Cost:** idle main thread, production build, last commit → now: 1440 light 118 → 155 ms/s, dark 44 → 50; 390 light 62 → 76, dark 26 → 29.
- **Status:** pushed on 2026-11-01.


## 0245: a Software section in place of the Toolbox nav item (2026-11-01)

- **Timothy's question:** with two public apps, a WoW addon and a web framework coming within about a month, "toolbox currently has its own page and its own nav item but idk if thats really scalable now to multiple apps? what do you think?"
- **Assistant's proposal (not his reasoning):** turn nav 04 into a section for everything he ships, one row per product, each keeping its own page; keep Work for case studies; the framework gets a row and a short page and later its own docs; keep "Designer" as the title and let the section show the building.
- **His answers:** "software, keep designer, framework gets its own domain eventually but thats after its finished and i settle on a name for it etc. also forgot but we need to add sonde to the software section too now that its live again".
- **Change:** nav 04 is **Software** (`/software/`), lit on `/software/`, `/toolbox/…` and `/gryphon/`. The page lists Toolbox, Sonde, Gryphon and Tome from `$lib/software.ts`, each with its kind, platforms, version and links (its page, its study, its source). Toolbox and Gryphon keep their pages and addresses; their breadcrumbs now run through Software. The role stays "Designer" (0229). The framework is not listed until it is finished and named. Details in PX-141.
- **Assistant's choices (proposed, awaiting his review):** the panel layout, the order, the hero line "Apps and tools I make and ship.", each product's one line, and the share image.
- **Status:** committed f4cb8b8 with 0246, pushed on 2026-11-01.


## 0246: the Software page is a desktop (2026-11-01)

- **Timothy's direction:** on the 0245 page, "the hero bg doesnt match the rest of the site. and idk it doesnt feel great just having cards. generate 10 different layouts for me to look at. be creative." From the ten (PX-142), he picked "6", the desktop. He gave no reasons.
- **Change:** `/software/` is a desktop over the hero scene (the `hero` shot with mountains, like Home's), in place of the bands hero and the panels. The products are icons down the left (a 2×2 grid on phones); one is open in a window with a yellow title bar (name, version), its screen, its kind and platforms, its line and its links, and the next two are stacked behind it. Picking an icon swaps the window; `/software/#tome` opens Tome's. Without JavaScript every window shows, one under the other. Tome has no screen, so its window shows its tabs. The share image uses the same scene. The page title is visually hidden; the desktop is the head. Details in PX-142.
- **Assistant's choices (proposed, awaiting his review):** everything in the layout beyond what the mock showed: the phone grid, the no-JavaScript fallback, Tome's tabs, the hash link, the share image.
- **Then, his direction:** "tool box adn gryphon should be using uppercase for the icons. lets also make sonde use the sonde logo icon. and also make sure theyre all visually centered in their box. also want to add some kind of animation to previews on teh right when you switch between projects." Toolbox and Gryphon are now a blackletter T and G (Tome keeps its t), Sonde's icon is its mark from the logo library, and each icon is centred on its measured ink. The switch animation is the assistant's proposal: the picked window comes forward from the slot behind on a spring, and its screen arrives through the dither wipe (0100). Details in PX-142.
- **Sonde's mark size:** asked whether to keep it at 42px (smaller than the letters) or grow the boxes to 80 with a 63px mark, he chose "1": keep 42px.
- **Status:** committed f4cb8b8, pushed on 2026-11-01.


## 0247: the hero field does less work a tick (2026-11-01)

- **Timothy's direction:** from the merged field-performance review, "1-6 and big fixes" ("bug fixes*"). On the result: "0.01% difference is acceptable" and "the timing bein noisy is fine".
- **Change:** the planet's cells are held until their dither square or glyph could change, and skipped until then; PARC's boat is tested only near the boat; a bolt is looked up once a tick; the pan clears only the rows of what moved, and rock at a whole sample reads its tone from a table; light mode works out no stars (it draws none); the planet's turbulence comes from a table per row. Bug fixes: a bolt lands on the ridge where the layers are now (after a scroll or the pan it could end in the sky), the trench's edges repaint, the mountains' alpha test matches (`> 128`), PARC's unused cloud noise is gone, and a swell's last frame clears. Details in PX-143.
- **Result:** every change but the turbulence table is pixel-identical; the table differs on about 0.01% of pixels. Idle main thread, ms/s, before → after: Home light 1440 about 137 → 76–118, light 390 65 → 27; PARC light 1440 171 → 113, dark 38 → 24. Home dark is about flat (noisy).
- **Status:** pushed on 2026-11-02, on his "Yeah".


## 0248: the pan glides (2026-11-01)

- **Timothy's direction:** "the pan left right for the mountains feel too stuttery i think". Shown three ways in the hero lab (the assistant's proposal: Together, the old half-cell steps every layer took at once; Each layer, whole samples on each layer's own clock; Smooth, every tick a little further along), he picked "smooth". He gave no other reason.
- **Change:** Home's pan moves every layer a fraction of a sample every tick (`steps: 'smooth'`), so the mountains are drawn again between pixels each tick instead of jumping half a cell every second or two. The lab keeps all three (`/dev/hero/`, Steps).
- **Cost:** gliding means the mountains are worked out every tick: at first about 208 ms/s in light 1440, against 78 stepped. Asked whether to keep it, cut it further or go back to steps, he chose "2", one more cut. Three cuts:
  - Rock between samples reads the picture directly instead of going through the whole scene lookup. Pixel-identical.
  - A moved layer clears only the columns its own pixels cover, not whole rows, so the sky between the peaks and the planet behind them keep their cells. Pixel-identical.
  - The planet goes by quarter samples, half a pixel in light. This is the assistant's call. It swings only a sample or two either way, and every tick it moved, all its cells were worked out again. It differs on about 0.01–0.02% of pixels.
- **Result:** idle main thread, ms/s, steps → smooth: 1440 light about 78 → 110, dark 25 → 36; 390 light 29 → 49–62, dark 15 → 20–29.
- **Status:** pushed on 2026-11-02, on his "Yeah".

## 0249: Toolbox 1.2.8 on the site (2026-11-01)

- **Timothy's direction:** "push the update to the app as well", after the sidebar fix (Toolbox 67ade5f: the sidebar foot's Motion, Dark mode and Check updates line up with the section labels, as in Gryphon).
- **Change:** `APP.version` and the Windows and Linux `VERSIONS` are 1.2.8, so all eight download links follow. `toolbox-options.ts` synced from the 1.2.8 CLI: only its header line changes.
- **Samples:** `samples.mjs` rerun with 1.2.8. Lockup's zip changes only its EPS creator lines ("Toolbox 1.2.8"); Palette, Specimen and Convert are byte-identical.
- **Status:** published on 2026-11-01 with the v1.2.8 GitHub release.


## 0250: Sonde's coral is back (2026-11-01)

- **Timothy's direction:** in the Sonde repo, "can you show me sonde but with the original sonde brand color instead of the yellow?" Shown the first Sonde's coral (`#E8856C`) in place of the yellow, with error moved to rose and escrow to lime so nothing else reads as coral, he chose "2": go coral, update the portfolio, swap the brand kits. He gave no other reason.
- **Change:** the study's screens are recaptured from the coral build with the same cuts; the cover's mark and glow are coral; the brand images are the coral social kit (`banner-coral`, `avatar-coral` replace the yellow pair). Copy: the phone search button is coral; "A pixel identity" names coral as the first version's accent and says errors are rose; "Logo and brand kit" gives PMS 486 C, coral grounds, and 200 files (the library holds 200 and a README; the study said 193). The first version's accent is now called coral, not salmon: it is the same `#E8856C`.
- **Assistant's choices (proposed, awaiting his review):** the copy lines; PMS 486 C, picked by ΔE2000 from pantonr's coated Lab data (3.42; next is 170 C at 5.66), not checked against a physical guide.
- **Status:** pushed on 2026-11-01 on Timothy's "yeah push all three", after Sonde's own push.

## 0251: Gryphon's own colours, from 0.3.0 (2026-11-02)

- **Timothy's direction:** "once this is all done we need to update my portfolio website, the branding stuff, icons, etc to reflect the new look", after Gryphon 0.3.0 shipped its Illuminated look (vellum and iron-gall ink, vermilion for the action) and a red G on vellum for its icon.
- **Change:** `/gryphon/` is 0.3.0, its four screens are recaptured from 0.3.0 with new phone cuts, and the Picks and Settings alt text follow what they now show. The page wears the app's colours in both themes: a warm night ground and vellum type in dark, vellum and ink in light, vermilion for the download button, the field's accent and the Tome tabs. The header and footer keep the site's. On the Software desktop, Gryphon's icon at rest is its real icon, a red G on vellum, and its window's title bar is vermilion. The share image (`og/gryphon.png`) is re-rendered in the same colours.
- **Assistant's choices (proposed, awaiting his review):** one `.illuminated` class in `tokens.css` holds the palette, with the app's own values from `brand.css`, and the page, the share image and the Software window all wear it; a panel that wears it keeps a panel's red. Only Gryphon changes on the Software desktop: Sonde's window stays yellow there, as 0250 left it.
- **Status:** pushed on 2026-11-02 on Timothy's "Push both", with the Gryphon README's new screenshots.

## 0252: the browser's pointer over a panel on the field (2026-11-02)

- **Timothy's direction:** "this crosshair cursor on this page is nearly impossible to see when you hover over the software windows."
- **Change:** the field's crosshair (0103) is one colour, the theme's foreground, and a panel is filled with that colour, so over the Software windows it vanished. A panel on a field now gives the browser's own pointer, arrow or I-beam, the way links and fields inside a band already do. The crosshair stays over the field itself.
- **Assistant's choices (proposed, awaiting his review):** the browser's pointer rather than an inverted crosshair, since a window's screen can be dark in either theme and no one colour reads over all of it.
- **Status:** committed b60b21a, pushed on 2026-11-02 on his "Push and deploy".

## 0253: every product's icon in its own colours on the Software desktop (2026-11-02)

- **Timothy's direction:** "why does gryphon have the only colored icon? sonde should have its new colors used, same with toolbox."
- **Change:** each icon at rest is its product's real icon: Toolbox an ink T on yellow, Sonde its coral mark on ink, Gryphon a red G on vellum (0251). Sonde's window and its icon when open are coral, as on sondelab.com; Toolbox's colours are the site's, so only its icon at rest changes. Tome has no colours of its own yet.
- **Assistant's choices (proposed, awaiting his review):** a `.coral` class in `tokens.css` beside `.illuminated`, and a `.yellow` one that only sets Toolbox's icon pair. Sonde has no coral for type on a light ground, so links in its window there take a deep coral, `#a54932`: the same coral at oklch lightness .52, 5.1:1 on the site's white.
- **Status:** committed b60b21a, pushed on 2026-11-02 on his "Push and deploy".

## 0254: Tome's own look, Ink (2026-11-02)

- **Timothy's direction:** "we should make a bit of a brand and color pallete for tome." Of three first boards: "None of these" (the colours were wrong, and they felt generic). Of the second round (old leather, brass, ink; tabs as the mark): "Ink. Make sure the t in the logo is visually centered in it."
- **Change:** Tome has no colour, only the site's ink and paper. Its mark is a row of three tabs over a page, the open tab joined to the page, with a t cut out of it. On the Software desktop its icon is that mark, paper on ink in both themes, and its window's bar is ruled round in the panel's colour, like the game's frames. The Tome section of the Gryphon page wears it too.
- **Assistant's choices (proposed, awaiting his review):** the t is Jacquard 24's own, sampled from the font; its columns pair up exactly onto the mark's 2-unit cells. Its stem is on the page's centre line, and it sits a unit above the middle, where its ink balances (its foot is heavier than its point). The whole mark is centred in its 42-unit square. A `.ink` class in `tokens.css`: its accent is whichever of the two the ground isn't, so the open icon and its label invert on the page and the bar inverts on a panel. With no accent colour, its label's hover is an underline.
- **Status:** committed b60b21a, pushed on 2026-11-02 on his "Push and deploy".

## 0255: each product page gets its own scene (2026-11-02)

- **Timothy's direction:** "make unique individual backgrounds, like what we have on the landing page for the software page, and then for each individual apps page." Of three ideas each: Software "Four moons", Toolbox "Prism", Gryphon "Keep on a crag".
- **Change:** the landing's scene field now draws a picture of its own on each product page. Software: the giant planet with four moons on slow tilted orbits, one per product in its own colour (Toolbox yellow, Sonde coral, Gryphon vermilion, Tome ink and paper), passing in front of and behind it. Toolbox: a beam of light comes down into a prism and fans out into bands of colour that break into swatches, like a palette. Gryphon: a keep and its turret on a crag under a crescent moon, vermilion banners in the wind and lit windows, with a far range behind. Each prints in the light theme by its shadows, as the landing's mountains do, and holds still with motion off.
- **Assistant's choices (proposed, awaiting his review):** the scenes live in `pageScenes.ts` and reuse the landing study's pieces (`studyScenes.ts`); a `page` prop on the band picks one. The scene colours gain Toolbox's, Sonde's and Gryphon's fills. Toolbox and Gryphon compose to the hero, with the picture right of the title and clear of the lead and buttons; Software composes to the window, so it holds still when another app's window comes up, and the moons' orbits fit around the open window. Light moves only where it would: the beam shimmers, the banners wave, the moons orbit. The pages' old field settings go.
- **Status:** committed b60b21a, pushed on 2026-11-02 on his "Push and deploy".

## 0256: the Software desktop is one screen (2026-11-02)

- **Timothy's direction:** "software page should be full viewport with no scroll no?"
- **Change:** from 701px wide, the Software page fills the window under the header and doesn't scroll. The open window takes the width the window's height leaves for it, between 528 and 880px, and the site footer's "(C) Timothy Ali" moves into the page's own foot, beside "Get in touch". Tome's tabs panel is 16:9 (was 3:2) and the links in a window sit 16px apart (were 24), so every app's window fits from 1440x790 up. Shorter windows, and phones, still scroll.
- **Assistant's choices (proposed, awaiting his review):** a page that is one screen says so with `ownFoot` in its `load`, and the layout leaves out its footer; Software is the only one. The window's width is CSS alone (`round(down, (100svh - 440px) * 1.5, 8px)`), so the stack and the scene hold still as before.
- **Status:** committed b60b21a, pushed on 2026-11-02 on his "Push and deploy".

## 0257: Gryphon's scene redrawn: a small castle on a big peak (2026-11-02)

- **Timothy's direction:** "gryphon hero needs refinement. this looks rough." and "the mountains are also too small for the castle."
- **Change:** the keep from 0255 is drawn again, shaded like the landing's mountains instead of outlined. A small moonlit castle (keep, round tower, turret with a red spire, lit windows, one vermilion banner) stands on the summit of a big rocky peak with a snowy right flank, a hazed range behind it and a crescent moon above. On a laptop the castle moves right until it's clear of the title; on a phone it sits low at the right edge, beside the buttons.
- **Assistant's choices (proposed, awaiting his review):** the rock is lit from the moon (up and to the right) through the landing's own luminance-to-glyph mapping, so it prints in the light theme by its shadows like the landing's mountains. The castle keeps 96px off the title, the distance over which the field fades around it. One banner instead of two, and only it moves.
- **Status:** committed b60b21a, pushed on 2026-11-02 on his "Push and deploy".

## 0258: the share images wear the new scenes; Toolbox's prism keeps off its title (2026-11-02)

- **Timothy's direction:** "Yes, update them" (the share images for Software, Toolbox and Gryphon, after 0255 and 0257).
- **Change:** the Software, Toolbox and Gryphon share images now show their pages' scenes: the planet and its four moons, the prism, and the castle on its peak. On the Toolbox page, from 701 to about 1400px wide, the prism and its beam ran into the end of the title. Now the glass keeps 34px off the title and gets smaller where there isn't room. 1440 and wider, and phones, look as before.
- **Assistant's choices (proposed, awaiting his review):** Software's share image keeps the name and lead, so its scene has a second layout for it (`software-share`): the planet low on the right, past the name, with the moons' orbits under it. The desktop's layout is unchanged. Home, Work and Contact rendered about a hundred pixels differently, a few stray glyphs, so they stay as committed.
- **Status:** committed 4609fed, pushed on 2026-11-02 on his "Commit and push".

## 0259: the Software giant's bands drift and its moons go round faster (2026-11-02)

- **Timothy's direction:** "yeah lets do both", after asking "why isnt the planet animated?" and being offered the bands drifting at the home page's pace and faster moons, measured so the page wouldn't get heavier.
- **Change:** the giant's bands on the Software desktop drift like the home page's planet, and the moons go round about three times faster: the inner one in about 75 seconds, the outer ones slower. With motion off, the scene holds still as before.
- **Assistant's choices (proposed, awaiting his review):** the giant's turbulence reads the home planet's table per row (0247) instead of the noise itself, which differs on a few cells in thousands. The bands under the open window's title bar and screen are worked out once, since the window always covers them. The layout and the moons' places are worked out once a tick instead of once a cell. The share image's scene changes by about as much as the table does, so it isn't re-rendered.
- **Result:** idle main thread at 1440x900, ms/s, still planet → drifting: dark about 32 → 22–31, light about 32 → 100–114. Home is 124–132 in light and about 35 in dark, so Software stays lighter than Home in both. The bands alone, before these cuts, took dark to about 50 and light to about 151.
- **Status:** pushed on 2026-11-02 on his "Commit and push".

## 0260: First Ledger's figures updated; no interface claim for xrp.cafe (2026-11-05)

- **Timothy's direction:** "updated firstledger stats": $1.5B in volume, 30M transactions, 275K users. "also i didnt do the interface for cafe."
- **Change:** the First Ledger study's last line reads "By November 2026, First Ledger had passed $1.5B in volume, 30M transactions, and 275K users." (was mid-2026: $1.2B, 165K peak users, 2M+ wallets). The hosted résumé carries the same figures and no longer says he designed xrp.cafe's interface. The site's xrp.cafe study never claimed it.
- **Assistant's choices:** "November 2026" as the figures' date; the older wallet and audience counts dropped rather than shown under the new date. The figures stay the platform's scale, never his outcome (0118).
- **Status:** pushed on 2026-11-05 on his "yeah push".

## 0261: the hosted résumé wears the Toolbox logo; Sonde, Gryphon and Pocketwatch under Projects (2026-12-07)

- **Timothy's direction:** "first lets add my logo. the same one used for toolbox to it. then commit and push", after reviewing the résumé built on 5 Nov (not yet pushed).
- **Change:** the yellow square beside the name is now the pixel T from the Toolbox app icon, on a yellow tile with rounded corners like the icon. Sonde moves from Experience to Projects, Gryphon and Pocketwatch join Projects (from the 5 Nov build, which this push also publishes). Still one page.
- **Assistant's choices (proposed, awaiting his review):** the glyph is read from the site's `static/favicon.svg` (the same T on a 32 grid) and drawn as one vector path; 44pt, top aligned with the name. Every track gets it, since they share the header.
- **Status:** pushed on 2026-12-07 on his "commit and push".
- **Superseded in part by 0262** (square tile, full header height).

## 0262: the résumé logo is square and as tall as the header; a full-name copy stays local (2026-12-07)

- **Timothy's direction:** "no rounded corners on it. also make a version that has my full name. timothy ali smith yusef. keep full name local. timothy ali goes on the website", then "i think the logo should be the full height of the 3 lines next to it btw", then "yeah push it".
- **Change:** the logo tile is square, and it runs the full height of the name, title and contact lines. A designer-track copy headed "Timothy Ali Smith Yusef" (with the phone number) is built into the private résumé folder only; the hosted PDF still says Timothy Ali.
- **Assistant's choices (proposed, awaiting his review):** "full height" measured from the top of the name's capitals to the contact line's baseline (50.5pt). The full-name copy uses the full name in the PDF's title and author too.
- **Status:** pushed on 2026-12-07 on his "yeah push it".
