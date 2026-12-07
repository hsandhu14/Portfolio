# LOG.md: TCSS 490 Portfolio (Artifact 1)

**Author:** Harman Sandhu
**Repo:** https://github.com/hsandhu14/Portfolio
**Live site:** https://hsandhu14.github.io/Portfolio/

This is my record of what I asked the AI for while building my portfolio site, what came back, and what I changed along the way.

## Setup

- **Chat AIs used:** ChatGPT first, then Claude (free plan)
- **Stack:** Plain HTML with Tailwind CSS (CDN), FontAwesome icons, and the Inter font. A single `index.html`, front end only.
- **Hosting:** GitHub Pages

## Entry 1: First attempt in ChatGPT

**What I asked:** I asked ChatGPT to build the portfolio site from the Artifact 1 assignment: an intro, five artifact cards, and links for my log and repository.

**What came back:** A working page with the cards and links in place.

**What I changed / what it misread:** The colors were too light for me and I prefer darker colors. I put together my own darker design (`portfolio_temp.html`) with a dark-mode toggle, a sticky header, a hero section, and a card grid where Artifact 1 is highlighted as "Active" and cards 2 to 5 are dimmed as "Upcoming".

## Entry 2: Switching to Claude

**Why I switched:** I wanted to try something new and learn to use Claude better, since we will be using Claude Code for the rest of the term.

**What I asked:** I gave Claude the full assignment text and asked it to help build the site.

**What came back:** A simple single-page site with an intro, five cards with title, link, and reflection areas, plus a template for this log. It used plain CSS with a light or dark theme based on the device setting.

**What I changed / what it misread:** It was not the look I wanted, so I kept using my own darker Tailwind design and used Claude for edits to it.

## Entry 3: Adding my name

**What I asked:** I shared my page and asked Claude to add my name, Harman Sandhu.

**What came back:** My name added in the browser tab title, the header brand (logo changed from "CS" to "HS"), the hero badge, and the footer. The rest of my design stayed the same.

**What I changed / what it misread:** Nothing needed fixing. Claude also pointed out what the page was still missing for the assignment: an About section, a reflection on the Artifact 1 card, ideas on cards 2 to 5, working links, and this log file.

## Entry 4: About Me section

**What I asked:** I told Claude I'm a senior at UW Tacoma, that I enjoy coding, and that my goal is to build five nice artifacts I can use on my resume.

**What came back:** A new "About Me" section between the hero and the artifacts grid, matching the rest of the design.

**What I changed / what it misread:** Nothing needed fixing.

## Entry 5: Links

**What I asked:** I gave Claude my GitHub username (`hsandhu14`) and repo name (`Portfolio`) and asked it to fill in the links.

**What came back:** All five placeholder `#` links were replaced. The two LOG.md buttons point to `LOG.md` in the repo and the three repository buttons point to the repo itself. They open in a new tab.

**What I changed / what it misread:** Claude could not test the links in a browser, so I need to click each one after deploying.

## Entry 6: Ideas for cards 2 to 5

**What I asked:** I asked the AI for ideas for what I could use as placeholders on cards 2 to 5. I told it I want to make a web app for one of my projects this quarter, and that even a calendar would be nice.

**What came back:** Four ideas, starting with my calendar web app idea, plus ideas for a data tool, a study tool, and something for a real user.

**What I kept:** These are only brainstorming and I am not held to them:
- Artifact 2: a calendar web app
- Artifact 3: an expense tracker with charts
- Artifact 4: a study tool that turns class notes into flashcards and quizzes
- Artifact 5: a tool for a real user, such as a club or small business

## Entry 7: Artifact 3 card

**What I asked:** I asked Claude Code to replace the Artifact 3 placeholder ("Idea: Expense Tracker") with my finished project, jobtrack.

**What came back:** An active card matching the Artifact 2 style, with the title, a summary, a reflection, tech tags, and two buttons: one to the repository and one to the eval results.

**What I changed:** I didn't build the expense tracker idea. I built a job application tracker instead because it's useful for my internship search and fit the "model does real work" requirement better. The reflection is a draft that I need to read over and put into my own words.

## Entry 8: Artifact 4 card

**What I asked:** I asked Claude Code to add the BattleShip game I'm contributing to on GitHub to the next open artifact slot.

**What came back:** Claude Code found the repo (`nferencko/BattleShip`), but it only had a README and a `.gitignore` so far, with no game code yet. Instead of writing a summary for code that doesn't exist, it turned the Artifact 4 placeholder ("Idea: Study Helper") into an "In Progress" card with a short note and a link to the repo. It also fixed the release counter, which still said "2 / 5" even though three artifacts were active.

**What I changed:** I'm doing the BattleShip team project instead of the study helper idea. Once the game is playable, I'll update the card with a real summary, my part of the work, the tech stack, and a reflection, and mark it Active.

## Entry 9: Artifact 4 completed

**What I asked:** I asked Claude Code to mark the BattleShip card as completed and write a few sentences about what I learned and did, using the team's repository (`manimann13/BattleShip`).

**What came back:** Claude Code read the repo and found the game is finished and live on Render. It also pointed out that my only commit was a one-line README change, so it didn't want to write that I built features I didn't build. I chose to present it as a team project instead: the summary describes what the team built, and the reflection is about what I learned from how the team worked (personal branches, pull requests and deployment).

**What I changed:** The card is now marked Completed, the release counter says 4 / 5, and the button links to the live game. There's no repository button because the repo is private. The reflection is a draft that I need to read over and put into my own words.

## Entry 10: Artifact 5, the moonshot

**What I asked:** I gave Claude Code my moonshot idea, Convoy, a group road-trip coordinator for Teslas, and asked it to add it to the portfolio as the moonshot project.

**What came back:** The last placeholder ("Idea: Tool for a Real User") became a Moonshot card with a dashed violet border so it stands apart from the finished artifacts. It explains the problem (Tesla's navigation plans charging for one car at a time, so a group gets split across Superchargers) and the idea (connect every car through the Tesla Fleet API and plan for the whole group). The status is "Planning, details to come," and there are no repo or demo links yet.

**What I changed:** The release counter stays at 4 / 5 because the moonshot isn't built yet. I'll add the details, links and a reflection once the project takes shape.

## Entry 11: Moonshot renamed to Veyntro, progress update

**What I asked:** Convoy is now called Veyntro. I asked Claude Code to read the repo (`manimann13/veyntro`) and update the moonshot card with what has been built, and to say that I'm building the user interface next.

**What came back:** Claude Code found that Phases 1 and 2 (of 6) are built: sign-in, creating and joining trips, vehicle and settings screens, a Convex backend that checks trip membership, a car simulator, and CI with tests and a secret scan. The repo lists Mankirat Mann as the owner and nearly all commits are his; my commit added the idea of showing gas cars a route with a fuel stop that lines up with the group's charging stop. Like BattleShip, the card is now a team project: the summary describes what the team built, a "My part" section states my contribution and that I'm building the user interface next, and it links to the repository.

**What I changed:** The card is marked "Moonshot, In Progress" with the status "Phase 2 of 6, demo Dec 7." The release counter stays at 4 / 5 until the beta ships. I'll add a reflection and update "My part" once the UI work is done.

## Entry 12: Veyntro week 3 / 5 progress

**What I asked:** I asked Claude Code to take the Veyntro update from Mankirat's portfolio (`manimann13.github.io/Portfolio`) and add it to my moonshot card as my week 3 / 5 progress.

**What came back:** Claude Code read the Veyntro entry from his site's `cards.js`. Phase 3 (the secure Tesla API connection) and Phase 4 (the automatic group charging stop) are both finished and merged, and Gemini's audits found 7 and 9 issues that were all fixed. The first live test, a simulated car on a real Seattle to Portland trip, found the 29 Superchargers along I-5 correctly and exposed a ranking bug that was then fixed. The card now has a "Week 3 / 5 progress" list under "Built so far," and the next step listed there is Phase 5 (sending the stop to each car's navigation, ready status, off-route alerts and notifications).

**What I changed:** The status now says "Phase 4 of 6 done." The release counter stays at 4 / 5, and "My part" is unchanged until the UI work is done.

## Entry 13: Veyntro week 4 / 5 progress

**What I asked:** I gave Claude Code two screenshots of the latest Veyntro update (dated 12/06/2026) and asked it to add them to my moonshot card.

**What came back:** A "Week 4 / 5 progress" list under the week 3 list, using the update's own wording: Phases 1–4 done, what is in progress in Phase 5 (sending the stop to each car, group ready times, a Supercharger map, privacy cleanup and TestFlight setup), how the app is built (Mankirat makes the product, privacy and cost decisions and approves every merge; an AI lead writes specs and tests first; Codex, Claude and Gemini build each task; every change is reviewed; about 600 automated tests), and what's next: multi-stop trips, the live Tesla connection, a TestFlight beta and a field test with real cars. The summary now uses the update's description of the app. The update was written in Mankirat's voice, so the card says "Mankirat makes" where it said "I make."

**What I changed:** The status now says "Phase 5 of 6 in progress." The release counter stays at 4 / 5, and "My part" is unchanged until the UI work is done.

## Deployment

1. Uploaded `index.html` and `LOG.md` to the root of the `Portfolio` repo.
2. Turned on GitHub Pages (Settings > Pages, deploy from the `main` branch, root folder).
3. Opened the live site and tested the buttons and the theme toggle.

## Reflection

- **What went well:** I knew the look I wanted, so I built my own darker design, then used Claude for quick edits like my name, the About section, and the links.
- **Where the AI misread me:** Both first versions (ChatGPT's and Claude's) had lighter colors than I wanted, so neither was the final look.
- **What I'd do differently:** I would think about what I want to ask Claude and come up with a plan first, instead of winging what to say.
- **Did I switch AIs?** Yes, from ChatGPT to Claude, to try something new and learn to use Claude better before we use Claude Code for the rest of the term.
