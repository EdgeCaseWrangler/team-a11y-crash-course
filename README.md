# Team A11y Crash Course

A free, self-paced accessibility crash course with a learning path for your role.

**[Try the course](https://edgecasewrangler.github.io/team-a11y-crash-course/)** <mark class="ph">(link works once this repo is public and published)</mark>

## What It Is

Seven short stations take you from "what is accessibility?" to testing for it like a pro. Pick your role first, and the course stars the stations that matter most to you and adds tips written for your job:

- **Developer:** catching bugs in code and in automated tests with axe and Playwright
- **QA:** manual and automated accessibility testing, and writing bugs devs can act on
- **Design / UX:** contrast, focus states and target sizes, before handoff
- **Product, support, marketing or ops:** spotting barriers in pages and emails, with no code needed

Along the way there are quizzes, flashcards, a bug hunt on a practice page, and a practice bug write-up.

## Why I Built It

When my team started rebuilding our software with Claude, I saw a chance to fix something people had been asking for for years: accessibility. Several of us had pushed for even basic accessibility options for a long time, so I made the case for building it in from the ground up instead of bolting it on later. After some pushback, the team and our principal dev agreed.

There was one catch: I didn't know much about how to actually test for accessibility. So I built this course to teach myself, from specific, publicly available sources on best practices. My Claude setup shows its sources and has guardrails against made-up answers, though it still slips now and then, the way any collaborator does.

When I demoed it for my team, everyone asked for a copy. So I built this version for every department across the company. Pick your role in **Your setup**, and the course reshapes its examples around your job: where accessibility fits into your day-to-day work, and how to actually think it through. It starts at Explain Like I'm Five and builds up from there, like Lego blocks clicking together, because that's how I learn best.

## How to Run It

It's one web page with no build step. Open `index.html` in any browser, or visit the link above.

Two extras only work when the page is opened from its claude.ai link while signed in to Claude: **Ask Sparks** (a helper that answers accessibility questions) and the **Team board** (shared progress). Everywhere else, progress saves in your own browser and those two features say they're off.

## How It's Checked

Every change runs through the Quality Gate before it can publish. It blocks the update if the page is missing its language, an image is missing alt text (except practice bugs left in on purpose), a link points nowhere, or the page loads anything from another site.

<mark class="ph">Add any testing you did on it yourself, like screen reader or keyboard passes.</mark>

## Credits

Made by The Edge Case Wrangler. Fonts: Atkinson Hyperlegible, Lexend and IBM Plex Mono, used under the SIL Open Font License (see `fonts/`).

## License

The code is MIT licensed (see `LICENSE`). The fonts keep their own license (see `NOTICE`).
