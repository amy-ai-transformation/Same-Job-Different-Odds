# Same Job, Different Odds

An interactive concept page for an educational app for middle and high school students (grades 6 to 12). Students play five short levels about money, training and college aid, public supports and mentors, and building wealth. Two characters, Maya and Devon, make the same moves from different starting points, so students can see how circumstances shape outcomes. The page also holds a teacher and partner kit and a timeline of U.S. anti-poverty policy.

It works like a small web app with five screens (Home, Play, Learn, Teach, and About and privacy), a how-to-use guide, and light, dark and high-contrast display modes plus a larger-text option. It is one self-contained file, `index.html`. There is no build step and no server. Open the file in a browser, or host it on GitHub Pages.

## What is in it

- Five playable levels with points and nine badges. Points reward skills and reasoning, never the ending balance.
- Two grade bands, chosen with the "Play as" switch at the top of the lab. **Middle school (grades 6 to 8)** uses plain wording and whole-dollar math. **High school (grades 9 to 12)** adds yearly rates, ten-year totals, the raise cliff, loan payments and home equity. Switching bands restarts the path.
- "Rewind: swap one thing" steps in Level 1 and Level 5. A student gives Devon one thing Maya has (a bus stop, a free bank account, a cushion at home, faster price growth, a family gift, a shorter commute) and sees what it was worth.
- A teacher and partner kit: a 45-minute session plan, guides for each level, an 8-question pre/post check for high school and a 6-question version for middle school, each with an answer key, and a standards crosswalk.
- A policy timeline with sources.
- A Spanish draft (EN / ES switch in the top bar, or add `?lang=es` to the link). It covers the student and family parts: Home, all five levels in both bands, reflections, the budget sandbox, the privacy and accessibility statements, the family guide and the glossary. Teacher materials, Explore, the dashboards, the history section and source titles stay in English for now. The translation was written by AI and **needs review by a native Spanish speaker** before students use it. The dictionary is the `ES` object near the end of `index.html`: each English phrase maps to its Spanish, with `{n}` standing for numbers.
- A budget sandbox on the Play screen: pick a wage, hours, housing, transport, food, phone, savings and an invented food-help program with a cutoff, and see what is left. Every amount is illustrative, and nothing is scored.
- Print and offline options on the Teach screen: a printable teacher packet (curriculum guide, kit, answer keys and a worksheet for each level with its own key, in either grade band), a printable family conversation guide, and a "Download for offline use" button with Chromebook steps. The saved file works with no internet because the app loads nothing from other sites. There is no service worker, so the online link itself still needs a connection.
- A reflection at the end of each level: students pick the answer with the strongest reasoning (no points; it is for discussion), then write or say their own. Nothing is typed into or saved by the page.
- Accessibility: keyboard-only play, a skip link, labeled controls and live updates, chart text readouts and tables, display modes, and a caption and transcript note on every video. An accessibility statement is on the About screen.
- A draft curriculum guide on the Teach screen: big ideas and essential questions, a 5-session and a 10-session pacing plan, objectives for each grade band, words to teach, exit tickets with what to look for, a final project with a rubric, supports for different learners, a glossary and a standards map (2021 National Standards for Personal Financial Education and the C3 Framework).
- Three data dashboards on the Learn screen: the official US poverty rate from 1959 to 2025 with timeline policies marked on it, typical pay and training for nine jobs (including HVAC, welding, electrical, nursing and software and AI roles) with pay by education level, and a loan cost dashboard that turns a fee into a yearly rate.

## What is real and what is not

- **All dollar amounts in the levels are illustrative.** They are labeled that way on the page. They are built to teach reasoning, not to report real prices.
- **Timeline facts are sourced.** Entries for 1968, 1972, 1975, 1981, 1994, 1996, 2010, 2014 and 2021 to 2022 were checked against source pages on December 10, 2026. The 1964 and 1965 entries rest on secondary sources, and the 2018 Opportunity Atlas entry rests on one source. The current status of the CDFI Fund still needs checking.
- **Standards crosswalk** matches at the topic-area level only. The curriculum guide's standards map names individual standards and C3 indicators; codes were checked against the published documents on December 10, 2026, but each match still needs a teacher's review. Check current state standards before you cite either.
- **Dashboard data is real and sourced.** Poverty rates are the Census Bureau's official measure (Historical Poverty Tables, Table 2), read from FRED. Job and education figures are from the Bureau of Labor Statistics (2025 data). Recheck them each year. The loan dashboard uses numbers the student picks.
- **Accessibility checks:** axe-core automated rules found no violations on any screen in light, dark and high-contrast modes, and all five levels were completed by keyboard alone in both grade bands (maximum points 455 high school, 405 middle school). Not yet tested with screen readers or by students who use them.
- **Not yet done:** testing on older phones, a review by a classroom teacher, and a review by a community or financial-education partner. The middle school wording and six-question check are first drafts and have not been tried with students.
- **Privacy.** The page collects nothing. It has no accounts, forms, cookies, analytics or trackers, stores nothing on the device, and loads nothing from other companies (it uses the device's own fonts). The in-app privacy statement explains this for students and families, and notes that GitHub Pages logs visitor IP addresses for security. The statement has not had a legal or school privacy-officer review.

## Show it on GitHub Pages

1. Put these files in a public repository.
2. On github.com, open the repository, then Settings, then Pages.
3. Under "Build and deployment", set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. Wait about two minutes. The address appears at the top of the Pages screen.

## Change something

Edit `index.html` in any text editor, open it in a browser to look, then commit and push.

## Credits and ownership

Built by Amy Smith with AI assistance (Claude, by Anthropic).

No general open-source license is granted for the original project code and original materials. This repository is public for viewing and evaluation. Any reuse beyond the permissions provided by GitHub's Terms of Service or applicable law requires prior written permission.

Third-party software, educational references, data, and other externally sourced materials remain subject to their respective licenses and terms.
