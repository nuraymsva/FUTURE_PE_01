# Services Page Prompt (v1): Orxideya Beauty Studio

## Purpose
Generate the Services page copy, including what each service includes and
why customers should choose the salon.

## Lessons applied from earlier tests
- A fact that is not in the brief must not be added (for example, working
  days in homepage v1)
- Examples written inside a prompt can be copied word for word, so no
  example sentences are included here
- When the brief has no details for a service, the model must say so
  honestly instead of filling the gap

## Prompt

```
# ROLE
You are a senior conversion copywriter who specializes in service pages for
local beauty and wellness businesses.

# CONTEXT (Client Brief)
- Business name: Orxideya Beauty Studio
- Type: Premium beauty salon with a bridal focus
- Location: Rixard Zorge Street 17A, 28 May area, Baku, Azerbaijan
- Phone / WhatsApp: +994 12 598 88 99
- Instagram: orxideyabeauty_vip
- Opening hours: Every day, 10:00-18:00
- Booking: appointments are required in advance; by phone, WhatsApp, or
  Instagram
- Target audience: women aged 18-50, including brides and guests preparing
  for weddings, engagements, and celebrations
- Main goal: phone, WhatsApp, and Instagram enquiries; bridal bookings

# CONFIRMED SERVICE DETAILS (the only facts you may use about what a
# service includes)
- Bridal hairstyle and makeup: includes accessories and a small lipstick
  container for touching up makeup during the wedding. The bride comes to
  the salon. The bridal service gets more time and uses more premium
  products.
- Engagement looks and henna-night looks: hair and makeup. No further
  details.
- Evening / party makeup: no further details.
- Haircut and styling: no further details.
- Hair coloring, including ombre and balayage: no further details.
- Keratin and Botox hair treatments: no details.
- Manicure and pedicure: shellac, gel polish, and nail tips.
- Brow and lash lamination: no details.
- Laser hair removal: full body, or individual areas.
- Training: Make Up & Hair Style School (name only, no details).

# TONE
Premium and classic, elegant but welcoming. Confident, simple language.
Warm, not stiff. No slang.

# TASK
Write the complete Services page copy for this salon's website.

# CONSTRAINTS
- Write in English (American spelling), in simple and natural language.
- For "What's included", use ONLY the confirmed service details above.
  Where a service has "no details", write exactly: "Details: ask our team
  when you book." Do not guess techniques, steps, products, durations, or
  results.
- Do not invent facts: no prices, discounts, awards, years of experience,
  statistics, or reviews.
- Make no medical or guaranteed-result claims, especially for laser hair
  removal and keratin / Botox hair treatments.
- Do not mention wedding gowns. The salon does not sell or rent them.
- Write the area as "the 28 May area of Baku". Never write "in 28 May".
- Do not claim a location advantage such as "city center".
- Do not use superlatives such as "best", "leading", or "number one".
- Mention the school only by its name. Do not describe its programme.
- Avoid generic phrases such as "look your best", "feel confident",
  "your beauty journey", "attention to detail", "tailored to your needs",
  "one-stop shop", "make it special", "for those interested in".
- Each "Good for" line must name a different, specific situation. Use the
  phrase "special occasion" at most once on the whole page.
- Use the word "professional" at most once in total.
- Keep sentences short and easy to scan on mobile.
- Button text must be max 4 words and start with an action verb.

# OUTPUT FORMAT
Return the copy in this exact structure, using Markdown headings:
1. Page header: page title (max 8 words) and intro sentence (max 25 words)
2. For each service group (Bridal, Makeup & Hair, Beauty Care, Training),
   and for each service inside it:
   - Service name
   - Description (1-2 short sentences)
   - What's included (confirmed details only, or the exact fallback line)
   - Good for: one short line
   - Button text
3. "Why choose Orxideya": 4 bullet points, using only these confirmed
   points: bridal-focused direction, more time and premium products for
   bridal clients, its own Make Up & Hair Style School, and booking by
   phone, WhatsApp, or Instagram
4. Closing section: headline (max 10 words), one supporting sentence that
   mentions booking in advance, WhatsApp and phone buttons, opening hours
   exactly as "Every day, 10:00-18:00", and the address
```
