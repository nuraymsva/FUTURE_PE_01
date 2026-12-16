# Testing Notes (Orxideya Beauty Studio)

## Homepage v1 Evaluation (ChatGPT)
**What worked:**
- Followed the requested structure exactly
- All services from the brief were included
- No gown mention, no superlatives, no medical or result claims
- No invented prices, awards, or statistics

**Issues found:**
- Invented fact: "Every day" added to the opening hours (brief only gives 10:00-18:00)
- "28 May" reads like a date instead of an area of Baku
- Unconfirmed claims: flexible scheduling around the wedding, training in
  "both areas" at the school
- Filler descriptions for Laser Hair Removal, Brow & Lash Lamination, and
  Keratin / Botox ("for those interested in this treatment")
- Hero buttons do not lead to calling or WhatsApp
- Headline options 1 and 3 are too similar
- Cliché in closing headline ("Make Your Next Occasion Special")
- Mixed British and American spelling

**Changes planned for v2:** forbid adding working days, fix the area wording,
limit school claims to its name, require a situation in every service line,
make hero buttons contact-focused, require distinct headline angles, and
fix the spelling variant.

## Homepage v2 Evaluation (ChatGPT): Final Prompt Version
**Improvements over v1:**
- Removed the invented working days; hours written exactly as in the brief
- "28 May area of Baku" reads correctly as a location
- School mentioned by name only, with no programme claims
- Hero buttons now lead to WhatsApp and phone
- Three headline options use different angles
- Services lines now name concrete situations
- Consistent American spelling

**Remaining issues:**
- An example written in the prompt ("ahead of a summer holiday") was copied
  word for word into the output; examples in prompts can be repeated by the model
- Intro mentions "everyday makeup", which is not in the brief
- School-related blocks contain no real customer benefit because only the
  school's name is known
- "Complete Bridal Preparation" overstates coverage
- Closing headline is a cliché; "special occasion" is repeated often
- Brow/lash, manicure/pedicure, and ombre/balayage were split into separate
  items

## Services Page v1 Evaluation (ChatGPT): Final Prompt Version
**What worked:**
- Used the exact fallback line for services without confirmed details
- Used only confirmed facts (bridal details, nail types, laser areas)
- No invented facts, no gown mention, no medical or result claims
- Opening hours, address, and booking channels written correctly
- No prompt examples were copied into the output (lesson from homepage v2)

**Issues found:**
- Keratin & Botox placed under Beauty Care instead of Makeup & Hair
  (inconsistent with the brief and the homepage)
- "Home to the school" implies the school is inside the salon (not confirmed)
- Several "Good for" lines only repeat the service name
- "Contact our team" repeated many times
- Hair Coloring describes ombre and balayage but lists nothing under
  "What's included"
- Instagram link contained a ChatGPT tracking parameter (utm_source)
- Clichés such as "our team is ready to assist"

**Decision:** v1 accepted as the final Services prompt. The remaining
weaknesses come mainly from missing client information (keratin, lamination,
school), so the real fix is collecting those details from the client. The
other points were handled with a human edit.
**Decision:** v2 accepted as the final homepage prompt. Remaining points are
handled by a short human edit, as in a real client project.
**Lesson:** a prompt example can become the output; and when the brief lacks
detail (here, the school), the model cannot invent benefits, so the missing
information must be collected from the client.

## CTA v1 Evaluation (ChatGPT): Final Prompt Version
**What worked:**
- Honest urgency based only on the real rule that appointments are required
  in advance (no "limited spots" or invented offers)
- Trust section used only confirmed facts
- No gown mention, no medical claims, no superlatives
- Each CTA has a different headline and button text
- Included pre-filled WhatsApp messages and A/B alternatives as requested

**Issues found:**
- Opening hours written as "10:00 AM-6:00 PM", inconsistent with other pages
- British spelling ("Enquire") despite the American spelling rule
- Cliché headline ("We're Here to Hear from You")
- Repeated content between the Bridal CTA and the Trust section
- Booking and Location WhatsApp messages are too similar; one is awkward
  ("at your Baku location")
- "Get Directions" needs a map link that is not available in the brief

**Decision:** v1 accepted as the final CTA prompt. Issues were fixed in a
human-edited final version.

## Tone Adaptation Evaluation (ChatGPT)
One template was used for three fictional businesses (cafe, clinic, agency).
Only the business brief and the tone profile changed.

**What worked:**
- Tone differs clearly: warm and conversational for the cafe, calm and
  factual for the clinic, short and direct for the agency
- No invented facts, prices, offers, or medical claims
- Opening hours matched the briefs

**Issues found:**
- The agency copy used clichés ("stand out", "effective", "grow your online
  presence") and result-style wording, despite the "no buzzwords" instruction
- The clinic sub-headline listed services instead of a benefit, and
  "professional assessment" could imply a diagnosis
- The cafe copy repeated "welcoming" and used filler ("sweet moments")
- The tone note is the model's own judgement and is not proof of the tone

**Decision:** accepted as a demonstration of the template. The agency tone
would need a stricter banned-phrases list in a real project.
