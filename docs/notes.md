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

**Decision:** v2 accepted as the final homepage prompt. Remaining points are
handled by a short human edit, as in a real client project.
**Lesson:** a prompt example can become the output; and when the brief lacks
detail (here, the school), the model cannot invent benefits, so the missing
information must be collected from the client.
