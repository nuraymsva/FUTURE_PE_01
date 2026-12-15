# Services Page Prompt (v3)

## Changes from v2
- Added a positive requirement: each description must state one concrete
  benefit for the customer
- Banned filler sentences that only repeat the service name
- Required varied "Ideal for" lines
- Required a closing headline that does not start with "Your Next"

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
- Already used on the homepage (do not repeat): "Your Next Beauty
  Appointment Starts in Baku."

# TASK
Write the complete Services page copy for this salon's website, with a
dedicated description for each service.

# CONSTRAINTS
- Write in English, in simple and natural language.
- Describe ONLY the services listed in the brief. Do not add extra
  treatments or claims (for example, covering grey hair, specific
  techniques, or skin results).
- Do not invent facts: no prices, durations, product brands, awards,
  years of experience, or claims about the salon's exact location or
  interior.
- Focus on a specific moment or situation for each service (a wedding, a
  business meeting, a night out), not on abstract feelings.
- Avoid generic phrases such as "attention to detail", "tailored to your
  needs", "your beauty journey", "feel confident", "look your best",
  "deserve", "busy schedule", "enjoy every moment", "take a break".
- Use the word "professional" at most once on the whole page.
- Mention Baku once, naturally, in the page header or closing section.
- Keep sentences short and easy to scan on mobile.
- Each service description must open with a different sentence structure
  and a different first word.
- Every button text must start with "Book" and be max 4 words.
- Each service description must include one concrete benefit for the
  customer (for example: hair that is easy to style at home, nails that
  stay neat for work, makeup that looks natural in daylight). Do not make
  medical, skin-result, or guaranteed-outcome claims.
- Do not write filler sentences that only repeat the service name
  (for example "explore our hair coloring service").
- Each "Ideal for" line must name a different situation. Use the phrase
  "special occasions" at most once on the whole page.
- The closing headline must not start with "Your Next".

# OUTPUT FORMAT
Return the copy in this exact structure, using Markdown headings:
1. Page header: page title (max 8 words) and intro sentence (max 25 words)
2. For each of the 5 services:
   - Service name
   - Description (2-3 short sentences)
   - Ideal for: one short line
   - Button text
   For Makeup only, describe the three styles (everyday, evening/party,
   bridal) as three short bullet points instead of a paragraph.
3. Closing section: headline (max 10 words, different from the homepage
   headline above), one supporting sentence, and two buttons (booking and
   WhatsApp)
```
