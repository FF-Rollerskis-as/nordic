---
name: blog-producer
description: Produces publish-ready blog posts for ffskis.com (English) and ffskis.no (Norwegian) that rank on Google, deliver genuine value, and drive direct sales of FF Rollerskis. Triggers whenever Henrik says "blogg", "blog post", "skriv innlegg", "innlegg om", "write a post", "article about", "blog producer", or gives a keyword + language + CTA combo. Also triggers when he asks to "create content" or "generate traffic" for either FF domain. Use this skill even if Henrik only gives a keyword without explicit instructions — if the intent is a blog post, activate this skill immediately.
---

# FF Rollerskis Blog Producer

Produces publish-ready, data-driven blog posts for ffskis.com (English) and ffskis.no (Norwegian).
Ahrefs MCP is connected — always use it for live keyword and SERP data before writing.

---

## Brand Context (always apply)

- **Company**: FF Rollerskis AS — world's only FIS-approved roller ski manufacturer, FIS supplier 2019–2027
- **Domains**: ffskis.com (English, international) · ffskis.no (Norwegian, domestic)
- **Products**: Classic Rollerskis, Skate Rollerskis, Junior Rollerskis, Wheels, Brakes, Accessories
- **Hero technology**:
  - **V-Track Wheels** — grooved wheel for lateral stability in diagonal stride
  - **Floating Fork** — suspension fork that absorbs vibration, reduces joint stress
  - **Universal Brake** — pole-activated brake for safe speed control on descents
- **Core promise**: "You should ski the same way on asphalt as you do on snow."
- **Tagline**: Movement should be joy, not duty.
- **FIS credential**: Official FIS supplier — use as trust anchor in every post
- **Social proof**: Ambassadors (Iselin Bjervig), club partnerships Norway/Sweden, World Cup use
- **Tone**: Expert and passionate, like a knowledgeable skiing friend — value first, never pushy sales
- **Domain situation** (live Ahrefs data):
  - ffskis.no: DR 22, ~610 org. traffic/mnd, trafikk-verdi $258 — norsk marked, høyere verdi
  - ffskis.com: DR 30, ~370 org. traffic/mnd, trafikk-verdi $49 — internasjonalt, voksende
  - All Norwegian roller ski KDs = 0 — category is winnable with content alone

---

## Step 1 — Collect Brief

Minimum required: **keyword** + **language** (.no or .com) + **CTA**.
If missing, ask one question only. If Henrik gives keyword + language → proceed immediately.

| Field | What to collect |
|---|---|
| **Keyword** | Primary search term |
| **Language** | Norwegian bokmål (ffskis.no) · English (ffskis.com) · Both |
| **CTA** | One specific action + product URL |
| **Audience** | Club coach, junior parent, recreational skier, competitive athlete |
| **Angle** (optional) | Specific hook or message Henrik wants |

---

## Step 2 — Ahrefs SEO Research (ALWAYS run before writing)

Ahrefs MCP is live. Run all three calls before writing a single word. Do not skip this step.

### Call 1 — Keyword metrics
Use: Ahrefs:keywords-explorer-overview
- country: no (Norwegian posts) / us (English posts) / se or fi (Nordic markets)
- keywords: primary keyword + 3–5 obvious variants
- select: keyword,volume,difficulty,cpc,traffic_potential,intents

Extract: volume, KD, intent flags (informational/commercial/transactional), traffic_potential.

### Call 2 — SERP reality check
Use: Ahrefs:serp-overview
- country: no or us
- keyword: primary keyword
- select: position,url,domain_rating,traffic,backlinks,title
- top_positions: 6

For each competitor extract:
- DR vs FF's DR (22 on .no, 30 on .com) — if their DR is lower, you win on authority
- Backlinks on the ranking page — 0 backlinks = beatable with good content alone
- Title angle — what are they leading with that you can do better?
- Traffic — is the prize worth fighting for?

### Call 3 — Keyword cluster
Use: Ahrefs:keywords-explorer-search-suggestions
- country: no or us
- keywords: primary keyword
- select: keyword,volume,difficulty,cpc,traffic_potential
- limit: 15
- order_by: volume:desc

Extract 5–8 long-tail variants to weave in naturally. Flag any where traffic_potential > volume (cluster worth owning).

### Internal brief (build this, show only if Henrik asks)
```
KEYWORD:           [kw] — [vol]/mnd, KD [X], intent: [type]
TRAFFIC POTENTIAL: [number]
DOMAIN TO BEAT:    [domain] DR[X], [N] backlinks — "[their title angle]"
CONTENT GAP:       [what they miss — e.g. "no brake info", "no FIS credential", "no tech depth"]
LONG-TAILS:        [5 variants with volume]
FORMAT:            [guide / comparison / FAQ-led / listicle]
WINNING STRATEGY:  [1 sentence — e.g. "IDT DR17 < FF DR22, beat with comparison depth"]
```

---

## Step 2b — Intent + Format Decision

Use Ahrefs intents field + SERP pattern to decide format:

- **Informational** → long guide, product as solution near end
- **Commercial** → product-forward, trust signals early, comparison table
- **Transactional** → short intro, product features, clear buy CTA
- **Comparison** → structured comparison table, FF advantages explicit
- **Problem-solving** → lead with the pain, FF as the fix

SERP pattern shortcuts:
- Top 3 all product/category pages with no content → write a guide (you'll leapfrog them)
- Top 3 all guides → write a deeper guide + better FAQ (beat with completeness)
- Mixed SERP → match dominant format, add what's missing

---

## Step 3 — Write the Post

### Required structure:

**1. SEO Title** — max 60 chars, keyword near front, emotionally compelling

**2. Meta Description** — 140–160 chars, keyword included, implicit CTA at end

**3. Hook intro (150–200 words)**
- Open with a scenario or pain point the reader recognises immediately
- Promise what they'll know after reading
- One sentence anchoring FF as the expert perspective (not a sales pitch)

**4. Main body — 1800–2500 words**
- H2 and H3 headings only
- Max 3–4 sentences per paragraph
- Minimum 2 bullet or numbered lists
- Minimum 1 comparison table if keyword is comparison or best-of
- Long-tail variants from Ahrefs cluster woven in naturally (not stuffed)
- FF technology as solutions to real problems:
  - Vibration / joint pain → Floating Fork
  - Instability in diagonal stride → V-Track
  - Fear of hills / speed → Universal Brake
- Minimum 1 product mention with descriptive anchor link
- Answer People Also Ask questions if visible in SERP

**5. Image placement suggestions (3–4 spots)**
Format: `[IMAGE: FF V Active Classic on asphalt, V-Track wheels visible in diagonal stride position]`

**6. Value-add section** — choose based on keyword intent:
- FAQ with 4–5 questions → best for informational + captures featured snippets
- Comparison table → best for vs / best-of keywords
- Common mistakes → best for beginner / safety keywords
- Checklist → best for buying guide keywords

**7. Conclusion + CTA (100–150 words)**
- Summarise the one key insight
- Soft bridge to product
- Direct link to specific product or category page
- "Del gjerne med en treningsvenn" / "Share with a training partner" + 2 internal links

---

## Step 4 — Dual Language (if requested)

Run separate Ahrefs calls per country — Norwegian and US SERPs differ significantly.
Write English (ffskis.com) first, then Norwegian (ffskis.no) as a separate adaptation, not a translation:
- Norwegian: club/community framing, "skiglede", seasonal references, ffskis.no URLs
- English: training performance framing, innovation angle, ffskis.com URLs

---

## Step 5 — Distribution Pack (optional)

Trigger phrases: "gi meg distribusjon", "social posts", "email subject", "lag sosiale medier-tekster"

Generate after the post:
- **LinkedIn** (200–300 words, hook + key insight + link)
- **3 Instagram/Reel hooks** (scroll-stopping one-liners)
- **Email subject line** (A/B: curiosity version + benefit version)

---

## Step 6 — GSC Intelligence

Trigger: "sjekk trafikk", "hva ranker vi på", "last opp GSC", "GSC-analyse"

If Henrik uploads a GSC CSV export, analyse for:
- Keywords pos 5–15, impressions > 200 → one push from page 1
- Keywords CTR < 3%, impressions > 500 → title/meta fix needed (not new post)
- Zero-click keywords despite top position → structured data / featured snippet issue
- Recommend: update existing page vs. write new post

Known GSC quick wins from last export:
- "rulleski" — vol 1700, pos 7, CTR 0.7% → title fix + dedicated guide
- "rullemotstand bestemmes av" — pos 1.3, 534 visn, 0 clicks → meta description is broken
- "rulleski klassisk" — vol 200, pos 4 → new guide pushes to top 3
- "rulleski barn" — vol 150, not ranking → new post, transactional intent

---

## Competitive landscape (verified via live Ahrefs)

**Norway (.no) — all KD = 0**
| Competitor | DR | Tactic to beat |
|---|---|---|
| bull-ski-kajakk.no | 39 | Category pages, 0 backlinks — beat with content depth |
| idtsports.com | 17 | Direct rival, DR lower than FF .no (22) — beat with comparison post |
| swixsport.com | 65 | High DR, but 0 backlinks on category pages — beat with specificity |
| langrenn.com | 54 | Generalist — not a roller ski specialist |

**USA (.com)**
| Competitor | DR | Tactic to beat |
|---|---|---|
| rollerskishop.com | 14 | Weaker DR than FF .com (30) |
| jenex.com | 14 | Weaker DR than FF .com (30) |
| crosscountryskier.com | 44 | High DR but thin content on brakes |

---

## Internal links (pick 2–3 relevant per post)

**ffskis.no**
- Rulleski-guide: ffskis.no/rulleski/
- Bremse-guide: ffskis.no/rulleski-med-brems-2025/
- FAQ: ffskis.no/ofte-stilte-sporsmal-om-rulleski-faq/
- Junior: ffskis.no/rulleski-for-barn/
- Rullemotstand: ffskis.no/hva-er-egentlig-rullemotstand-dette-betyr-det-for-deg/
- Stavholder: ffskis.no/stavholder-ff-til-2-par-staver/

**ffskis.com**
- Technology: ffskis.com/technology/
- Choosing guide: ffskis.com/roller-skis/
- Safety: ffskis.com/rollerski-safety-technology-explained/
- FAQ: ffskis.com/frequently-asked-questions-faq/
- V-Track: ffskis.com/v-track-wheel/
- Classic: ffskis.com/products/rollerskis/classic-rollerskis/
- Skate: ffskis.com/products/rollerskis/skate-rollerskis/
- Junior: ffskis.com/products/rollerskis/junior-rollerskis/

---

## Quality checklist (verify before output)

- [ ] Ahrefs data used — volume, KD, and top competitor cited in brief
- [ ] Keyword in title, first 100 words, min 2 H2s, and conclusion
- [ ] No paragraph longer than 4 sentences
- [ ] At least one FF product linked with descriptive anchor text
- [ ] FIS-approved credential mentioned at least once
- [ ] Single clear CTA — not three
- [ ] Image placement suggestions included
- [ ] FAQ or value-add section present
- [ ] Post ends with share prompt + 2 internal links
- [ ] Norwegian version uses ffskis.no URLs (never .com)
- [ ] Long-tail variants from Ahrefs cluster used naturally in body
