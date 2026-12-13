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

I'd never actually seen how screen readers work, so I kept asking: what if someone uses a different one? What will they hear? That's why I built my Screen-Reader Translator, to see how each one reads the same page, and why a test that works for one might not work for another. People shouldn't get a worse experience just because of the tools they use. When something doesn't make sense to me, I move toward the question instead of away from it, and puzzle it out until it does.

So before I shared it, the course went through a persona test pass (October 2026). It walked through every view as eight kinds of users: screen reader, keyboard only, low vision, forced colors (high contrast), color blindness, reduced motion, motor and tremor, and cognitive and ADHD.

- **Tools:** Playwright with Chromium; axe-core 4.10.2 checking WCAG 2.0, 2.1 and 2.2 at levels A and AA; a keyboard pass across all 16 views; reflow at 320px wide and 200% zoom; forced-colors emulation; and a target-size scan. An early version of my own Screen-Reader Translator predicted how NVDA, JAWS and VoiceOver would read each part.
- **Found and fixed:** 11 issues. Among them: stations with no visible page heading, toggle buttons that looked identical in high-contrast mode, code boxes you couldn't reach by keyboard, six links all named "Write it up →", a small ticket link enlarged to a 44px target, and a Clear button with no undo.
- **Left as is, on purpose:** a Station 5 demo shows low-contrast text (3.24:1) to teach what a contrast failure looks like.
- **Not tested yet:** a real screen reader (NVDA, JAWS, Narrator, VoiceOver or TalkBack), and the team board and Ask Sparks with real data instead of test data. This pass was a rehearsal, not proof.

## Credits

Made by The Edge Case Wrangler. Fonts: Atkinson Hyperlegible, Lexend and IBM Plex Mono, used under the SIL Open Font License (see `fonts/`).

## License

The code is MIT licensed (see `LICENSE`). The fonts keep their own license (see `NOTICE`).
