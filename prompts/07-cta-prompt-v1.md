# CTA Content Prompt (v1)

## Purpose
Generate booking, contact, and enquiry call-to-action content for the website.

## Lessons applied from earlier prompts
- Positive instruction: each CTA must state a clear reason to act
- No invented facts (phone numbers, hours, prices): placeholders are used
- Previously used headlines are passed as context to avoid repetition

## Prompt

```
# ROLE
You are a senior conversion copywriter who specializes in call-to-action
content for local beauty and wellness businesses.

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
- Headlines already used (do not repeat or closely imitate):
  "Your Next Beauty Appointment Starts in Baku.",
  "Your Next Appointment Starts Here",
  "Let's Plan Your Next Beauty Appointment"

# TASK
Write three CTA sections for the website: a Booking CTA, a Contact CTA
(WhatsApp and phone), and an Enquiry CTA (a short enquiry form section).

# CONSTRAINTS
- Write in English, in simple and natural language.
- Do not invent facts: no prices, discounts, offers, opening hours, phone
  numbers, addresses, or response times. Where such details are needed,
  use placeholders in square brackets, for example [WhatsApp number].
- Each CTA must give the visitor one clear reason to act now, based on a
  real situation (for example: booking ahead for a wedding, getting ready
  for a business meeting, asking a question before choosing a service).
- Avoid generic phrases such as "look your best", "feel confident",
  "your beauty journey", "tailored to your needs", "attention to detail".
- Use the word "professional" at most once in total.
- Each CTA must have a different headline, a different first word, and a
  different button text.
- Button text must be max 4 words and start with an action verb.
- Keep sentences short and easy to scan on mobile.

# OUTPUT FORMAT
Return the copy in this exact structure, using Markdown headings:
1. Booking CTA: headline (max 8 words), supporting text (max 2 sentences),
   primary button text, secondary text link
2. Contact CTA: headline (max 8 words), supporting text (max 2 sentences),
   WhatsApp button text, phone button text, one line for opening hours
   using the placeholder [opening hours]
3. Enquiry CTA: headline (max 8 words), supporting text (max 2 sentences),
   form field labels (name, phone or WhatsApp number, service of interest,
   preferred date, message), submit button text, and a short confirmation
   message shown after sending (max 20 words)
4. Three alternative button texts for each CTA, for A/B testing
```
