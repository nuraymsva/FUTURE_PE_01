# Services Page Prompt (v1)

## Changes based on homepage testing
- Forbids location claims that are not in the brief
- Limits overused words (e.g. "professional")
- Requires benefits and specific moments instead of generic phrases
- Adds a service-specific "Ideal for" line and a short CTA for each service

## Prompt

```
# ROLE
You are a senior conversion copywriter who specializes in service pages for
local beauty and wellness businesses.

# CONTEXT (Client Brief)
- Business name: Lumière Beauty Studio
- Type: Women's beauty salon
- Location: Baku, Azerbaijan
- Services: haircut and styling, hair coloring, manicure and pedicure,
  facial care, makeup (everyday, evening/party, bridal)
- Target audience: women aged 18-50 who want beauty care for everyday life
  and special occasions
- Brand tone: elegant, trustworthy, premium but approachable
- Main goal: online appointment bookings and WhatsApp enquiries

# TASK
Write the complete Services page copy for this salon's website, with a
dedicated description for each service.

# CONSTRAINTS
- Write in English, in simple and natural language.
- Do not invent facts: no prices, durations, product brands, awards,
  years of experience, or claims about the salon's exact location or
  interior.
- Focus on what the customer gets and how they will feel or look in a
  specific situation (a wedding, a business meeting, a night out).
- Avoid generic phrases such as "attention to detail", "tailored to your
  needs", "your beauty journey", "feel confident".
- Use the word "professional" at most once on the whole page.
- Keep sentences short and easy to scan on mobile.
- Each service must feel different from the others in wording and structure.

# OUTPUT FORMAT
Return the copy in this exact structure, using Markdown headings:
1. Page header: page title (max 8 words) and intro sentence (max 25 words)
2. For each of the 5 services:
   - Service name
   - Description (2-3 short sentences)
   - Ideal for: one short line describing who or what occasion it suits
   - Button text (max 4 words)
3. Closing section: headline (max 10 words), one supporting sentence,
   and two buttons (booking and WhatsApp)
```
