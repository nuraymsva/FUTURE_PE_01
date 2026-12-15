# CTA Content Prompt (v1): Orxideya Beauty Studio

## Purpose
Generate booking, contact, trust-building, urgency-based, and location-based
call-to-action content for the website.

## Lessons applied from earlier tests
- Only confirmed facts are allowed; honest urgency is based on the real
  rule that appointments are required in advance
- No example sentences inside the prompt (they can be copied into the output)
- Headlines already used on other pages are passed as context to avoid repetition
- Fallback wording is not repeated: "contact our team" is limited

## Prompt

```
# ROLE
You are a senior conversion copywriter who specializes in call-to-action
content for local beauty and wellness businesses.

# CONTEXT (Client Brief)
- Business name: Orxideya Beauty Studio
- Type: Premium beauty salon with a bridal focus
- Location: Rixard Zorge Street 17A, 28 May area, Baku, Azerbaijan
- Phone / WhatsApp: +994 12 598 88 99
- Instagram: orxideyabeauty_vip
- Opening hours: Every day, 10:00-18:00
- Booking: appointments are required in advance; by phone, WhatsApp, or
  Instagram
- Services: bridal hairstyle and makeup, engagement and henna-night looks,
  evening / party makeup, haircut and coloring (including ombre and
  balayage), keratin and Botox hair treatments, manicure and pedicure,
  brow and lash lamination, laser hair removal, Make Up & Hair Style School
- Target audience: women aged 18-50, including brides and guests preparing
  for weddings, engagements, and celebrations
- Main goal: phone, WhatsApp, and Instagram enquiries; bridal bookings

# CONFIRMED TRUST FACTS (the only trust points you may use)
- Bridal service gets more time and uses more premium products
- The salon has its own Make Up & Hair Style School
- Open every day, 10:00-18:00
- Booking by phone, WhatsApp, or Instagram
- Bridal service includes accessories and a small lipstick container for
  touch-ups during the wedding

# HEADLINES ALREADY USED ON OTHER PAGES (do not repeat or closely imitate)
- "Your Wedding Day Look Begins at Orxideya"
- "One Salon for Hair, Makeup, and Beauty Care"
- "Elegant Looks for Every Celebration"
- "Plan Your Look with Orxideya"
- "Book Your Appointment at Orxideya"

# TONE
Premium and classic, elegant but welcoming. Confident, simple language.
Warm, not stiff. No slang.

# TASK
Write five CTA sections for the website: a Booking CTA, a Contact CTA, a
Bridal CTA with honest urgency, a Trust-building section, and a Location CTA.

# CONSTRAINTS
- Write in English (American spelling), in simple and natural language.
- Use only the facts in this prompt. Do not invent prices, discounts,
  offers, availability ("limited spots"), response times, awards, years of
  experience, statistics, or customer reviews.
- Urgency must be honest. Base it only on the fact that appointments are
  required in advance. Do not imply that spots are running out and do not
  name dates or seasons.
- Trust-building copy may use only the confirmed trust facts above.
- Do not claim a location advantage such as "city center" or "easy to
  reach". State the address as a fact.
- Do not mention wedding gowns. The salon does not sell or rent them.
- Make no medical or guaranteed-result claims.
- Do not use superlatives such as "best", "leading", or "number one".
- Avoid generic phrases such as "look your best", "feel confident",
  "your beauty journey", "attention to detail", "tailored to your needs",
  "make it special", "special occasion".
- Use the phrase "contact our team" at most once in total.
- Use the word "professional" at most once in total.
- Each CTA must have a different headline, a different first word, and a
  different button text. Headlines max 8 words.
- Button text must be max 4 words and start with an action verb.
- Keep sentences short and easy to scan on mobile.

# OUTPUT FORMAT
Return the copy in this exact structure, using Markdown headings:
1. Booking CTA: headline, supporting text (max 2 sentences), primary
   button, secondary button
2. Contact CTA: headline, supporting text (max 2 sentences), WhatsApp
   button, phone button, Instagram link text, opening hours line
3. Bridal CTA (honest urgency): headline, supporting text (max 2
   sentences), button
4. Trust-building section: headline and 3 short points using only the
   confirmed trust facts
5. Location CTA: headline, supporting text (max 2 sentences) with the
   address, button text for opening directions
6. For each CTA: one short pre-filled WhatsApp message the visitor can send
   (max 20 words, written in the first person, no invented details), and
   two alternative button texts for A/B testing
```
