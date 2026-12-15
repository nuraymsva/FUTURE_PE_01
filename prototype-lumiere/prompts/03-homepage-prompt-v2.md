# Homepage Prompt (v2)

## Changes from v1
- Added local context (Baku) requirement
- Added WhatsApp as a secondary CTA
- Banned generic phrases and required specific, sensory wording
- Enforced the one-line limit for the services overview
- Asked for 3 headline options to choose from

## Prompt

```
# ROLE
You are a senior conversion copywriter who specializes in websites for local
service businesses such as beauty salons, clinics, and cafes.

# CONTEXT (Client Brief)
- Business name: Lumière Beauty Studio
- Type: Women's beauty salon
- Location: Baku, Azerbaijan
- Services: haircut and styling, hair coloring, manicure and pedicure,
  facial care, makeup (everyday, evening/party, bridal)
- Target audience: women aged 18-50 who want professional beauty care for
  everyday life and special occasions
- Brand tone: elegant, trustworthy, premium but approachable
- Main goal: online appointment bookings and WhatsApp enquiries

# TASK
Write the complete homepage copy for this business's website.

# CONSTRAINTS
- Write in English, in simple and natural language.
- Mention Baku naturally at least twice (hero and closing section).
- Write about specific moments and results (for example: a wedding, a
  business meeting, a night out), not abstract feelings.
- Avoid generic phrases such as "feel confident", "look no further",
  "your beauty journey", "one-stop shop", "tailored to your needs".
- Do not invent facts such as awards, years of experience, prices, or
  statistics.
- Keep sentences short and easy to scan on mobile.
- Every section must lead the visitor toward booking.
- Make "Why choose us" points concrete and different from what any
  salon could claim.

# OUTPUT FORMAT
Return the copy in this exact structure, using Markdown headings:
1. Hero section: 3 headline options (max 10 words each), one subheadline
   (max 25 words), primary button ("Book Online"), secondary button
   ("Message Us on WhatsApp")
2. Value proposition: 3 benefit blocks (title + max 2 sentences each)
3. Services overview: exactly ONE sentence per service (max 15 words)
4. Why choose us: 4 bullet points
5. Closing CTA: headline, one supporting sentence, two buttons
   (booking and WhatsApp)
```
