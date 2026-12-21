---
name: find-qualified-titles
description: "Use when finding real role-holders at known company domains from an ICP, especially prompts like 'find all job titles at these companies', 'find qualified titles', 'find RevOps or marketing-ops buyers', or when exact title discovery should precede paid people search."
---

# Find Qualified Titles

Given a list of companies and an ICP in plain English, find the people who hold the matching roles, starting from each company's real title roster instead of guessed keywords. The roster is free, the ICP match is one small AI call per company, and you spend on contacts only at the end.


## When to use

- The user asks who currently holds a particular office at the company.
- The user asks for nuanced functions or real job titles at named companies, such as "AI leadership at Mount Sinai".
- "Find all job titles at these companies", or "what roles exist at X".
- "Find the marketing ops, RevOps, or Salesforce buyers at these accounts."
- Any time you would otherwise guess title keywords and miss real titles, such as "Revenue Architect" for "VP Sales" or "GTM Systems" for "Sales Ops".

Do not start with a paid people search here. The roster answers "what titles exist at this company" for free; people search is for when you already know the persona and need volume.

## Inputs

- A CSV or a list of company domains. A `domain` column is required; `company_name` and `company_linkedin` are optional.
- The ICP in plain English.

## Steps

Run only steps 1–3 in a Play with company domains and title criteria. Keep the contact roster local. For step 5, send only approved names and company domains to Findymail.

1. **Get each company's title roster.** `company_titles` with the company domain. It is free.
2. **Flatten the roster to a plain list of strings.** The tool declares no getters, so read one persisted row to see where the titles landed (recent runs put them under `output.titles`) before writing the extraction.
3. **Filter the roster to the ICP.** One `deeplineagent` call per company with a `jsonSchema` of `{matched_titles: string[], reasoning: string}`. Spell out what to include and exclude, for example "Marketing Ops, Sales Ops, RevOps, Salesforce admin or architect; senior IC and above; exclude recruiters, finance, support, and plain reps", and tell it to return only exact strings from the list. Pass the full roster; do not trim it first.
4. Match exact titles and employer against an approved work-only roster locally. If no roster is available, return the matched titles and flag the gap in holder coverage. Never fetch full profiles to fill it.
5. For approved rows only, look up verified work email by name and company domain with Findymail. Leave misses blank.

- **The AI filter is only as good as the ICP prompt.** Be specific about what is in and out.
- For sizing a market instead of qualifying titles at named companies, follow `build-tam.md`.
