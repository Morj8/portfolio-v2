# Portfolio v2: project notes

## Purpose
Single-page English portfolio for Morag Gil, hosted on GitHub Pages at
https://morj8.github.io/portfolio-v2/ (repo `Morj8/portfolio-v2`, branch `main`, folder `/`).
v1 (`Morj8/portfolio`, `/mnt/c/web/10x/morags-portfolio`) is separate and must not be changed.

## Files
- `index.html`: the page (header, about, achievements, skills, experience timeline, education, contact, footer)
- `style.css`: all styles (system font, accent `#0f766e`, 760px container, one mobile breakpoint at 600px)
- `images/profile.jpg`: profile photo (copied from v1)
- `.nojekyll`: tells Pages to serve files as is
- `prompts/`: private planning notes, git-ignored, never commit

Plain HTML + CSS only. No JS, frameworks or build tools. Use relative paths only (the site lives under `/portfolio-v2/`).

## Content rules
- Real facts only, from Morag's LinkedIn profile (https://www.linkedin.com/in/morag-gil-6a8670111/) or facts she confirmed. Never invent numbers, projects, results or skills.
- Current employer is written "Palo Alto Networks" (not "CYBR" or "CyberArk").
- Header headline is "Enterprise Technology & AI Transformation" (Morag's choice, 2026-11-27). Don't lead sections with "business applications"; the term may appear later in a sentence.
- Job titles in the Experience timeline stay exactly as on LinkedIn (e.g. "Business Applications & AI Automation Manager").
- Dates are as on LinkedIn (Tetro Apr 2018 – Dec 2020 overlaps Complete Business Solutions Aug 2020 – Dec 2021; kept as is).
- No phone, email, home address, or the LinkedIn PDF in this repo. It is public.
- No Languages or "Currently learning" sections.
- Contact shows LinkedIn and GitHub links only.

## Rules
- Never commit `prompts/` or any `.pdf`. Never force-push.
- No secrets or tokens in files.
