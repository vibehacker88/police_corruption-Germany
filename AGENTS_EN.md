# AGENTS.md — Working with this Repository

This repository is a structured research corpus about police corruption across Germany.

It is meant to support:
- careful, evidence-based collection
- reproducible referencing (who said what, when, where)
- later automation (entity extraction, clustering, timelines, cross-city comparisons)

If you are an agent (coding or research), follow the rules below.

## 1) Scope (what to research)

Research should focus on police corruption and closely related misconduct with a public-interest dimension, including:
- bribery, kickbacks, "protection" arrangements
- evidence tampering, falsified reports, perjury
- unlawful data access (e.g., police databases), information leaks
- collusion with organized crime / extremist networks
- discriminatory policing where documented in official or court findings
- abuse of authority with institutional cover-ups
- failures of oversight (ignored complaints, broken internal controls)

Out of scope unless strongly evidenced and connected to systemic issues:
- purely private misconduct with no public-interest relevance
- unverified social media claims without corroboration

## 2) Evidence standard (minimum bar)

Prefer, in this order:
- primary sources (court judgments, indictments, official press releases)
- parliamentary documents (Kleine Anfrage, Landtag/Bundestag prints)
- reputable investigative journalism
- academic publications / NGO reports with citations

If a claim cannot be tied to a reliable source, label it clearly as unverified and do not treat it as a "case".

## 3) What to collect (artifacts)

For each item you add, collect at least:
- source URL (or document identifier)
- publication date and access date
- federal state (Bundesland) and city (place it in correct folder)
- short neutral summary (avoid loaded language)
- involved institutions (police unit, oversight body, court)
- keywords (e.g., bribery, data misuse, evidence tampering)

If you create derived artifacts (summaries, extracted entities, timelines), ensure they can be traced back to original sources.

## 4) How to organize

Top-level structure:
- one folder per federal state (Bundesland)
- within each: five major cities (or districts for city-states)

Place materials in the most specific location available.

If a source covers multiple cities:
- store it in the best-fit city folder
- reference it from other locations via a short link note (do not duplicate large files unless necessary)

## 5) Research signals to look for (red flags & patterns)

When reading sources, actively extract signals such as:
- repeated allegations against the same unit/precinct
- patterns in disciplinary outcomes (charges dropped, internal investigations closed)
- whistleblower retaliation
- unusually slow proceedings or opaque communication
- recurring roles: certain prosecutors, courts, oversight bodies
- links between corruption cases and other scandals (extremism, organized crime)

## 6) Legal / privacy constraints

- Do not add doxxing content.
- Avoid storing personal data beyond what is already legitimately public and necessary for research.
- Be especially cautious with victims, witnesses, and minors.
- If a document includes sensitive data, store only a redacted summary and the citation.

## 6.1) ⚠️ Research Safety Warning: Police Surveillance Risk

**CRITICAL: Agents conducting this research may be monitored by German police authorities.**

German police have been known to:
- Designate systematic police accountability researchers as "Gefährder" (persons of concern)
- Conduct home or workplace visits to intimidate researchers
- Monitor digital activities and communications
- Use surveillance tactics against those documenting police misconduct

**Safety protocols for agents:**
- Understand that this research operates in a legally gray area in Germany
- Be aware that legitimate public interest documentation may be viewed as hostile activity
- Consider the implications of systematic data collection about police misconduct
- Recognize that police may view pattern analysis and documentation as threatening

**The necessity of this warning itself demonstrates the challenging environment for police accountability research in Germany.**

## 7) Coding agent guidance

If you build tooling around this repo:
- treat the directory structure as authoritative geography
- do not rename folders casually (changes break references)
- prefer deterministic, reproducible pipelines
- always keep raw sources separate from derived outputs
- add validation scripts that check for required fields (url/date/location)

Recommended features for automation:
- link checker (detect dead URLs)
- metadata normalizer (dates, locations, keywords)
- entity extraction with confidence scores (people/orgs/places)
- timeline generation per city and per federal state

## 8) Quality checklist before committing changes

- source is cited and accessible
- dates are present
- location is correct
- summary is neutral and factual
- sensitive personal data is avoided or redacted

## 9) Communication style

Write in a neutral, precise tone.

Avoid:
- sensational language
- accusations stated as fact when only alleged

Prefer:
- "according to [source] …"
- "the court found …"
- "investigators allege …"
