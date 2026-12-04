# Taste starter: plain HTML

## No download: copy this into Claude

Copy the whole box below (the copy button is at its top right) and paste it into Claude at claude.ai. If you just did the taste session, paste it into **that same chat**, so Claude still has your photos and your taste profile. Claude builds your site in the chat, right next to it. Nothing to download or install.

```
Build my website with me, step by step, using the starter at
github.com/OfCourseCreatives/taste-starter-html. Read these files first:

https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/CLAUDE.md
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/FRAMEWORK.md
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/prompts/00-taste-to-design-system.md
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/index.html
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/css/tokens.css
https://raw.githubusercontent.com/OfCourseCreatives/taste-starter-html/main/css/site.css

Follow CLAUDE.md. Ask me one question at a time.

If my taste profile and photos are already in this chat, start from them:
they are my inspiration. Then ask me about the brand, who it is for and the
one thing the site must do. Then turn my taste into a design system (brand
brief, colours from my photos, fonts, type scale, spacing, five "never"
rules), and tell me which photo each rule came from. If they are not in this
chat, start with move 01 and ask me for two or three sites I love.

Show my design system as an artifact first. When I say yes, build my homepage
as one HTML artifact, starting from the starter's index.html and css, styled
only with my design system. Never invent facts about my business; put gaps in
[BRACKETS].
```

If Claude says it can't open the links, turn on **Web search** in the chat's tools menu and paste it again. Or click **+**, then **Add from GitHub**, and add this repo.

Want your own copy of the files to put online later? Click **Use this template** at the top of this page.

More ways to start, including Claude Code, are in [START-HERE.md](START-HERE.md).

A blank wireframe website in plain HTML and CSS. It is grey on purpose. You add
the taste. It is the starting point for the workshop "Designing with Taste in
the Age of AI", where you restyle it step by step with Claude using the seven
moves in `FRAMEWORK.md`. There is no build step, no npm and nothing to install.

## Start here

Use Claude in the browser or Claude Code. Both follow the same seven moves. Full steps are in [START-HERE.md](START-HERE.md).

**A. Claude in the browser:** download the ZIP, create a Claude Project, upload the files and paste the master prompt from `START-HERE.md`.

**B. Claude Code:** click "Use this template" or fork the repo, clone it, open the folder in Claude Code and say "start". Claude greets you and begins move 01.

## The 7 moves

Do them in order.

- [ ] 01. [Collect inspiration](prompts/01-inspiration.md): screenshots and notes in `references/`
- [ ] 02. [Decide the one goal](prompts/02-goal.md): the one thing the site must do
- [ ] 03. [Create your design system](prompts/03-design-system.md): brand, voice and rules in `BRAND.md` and `DESIGN.md`, then `css/tokens.css`
- [ ] 04. [Ask for options](prompts/04-options.md): two or three homepage directions
- [ ] 05. [Add your real content](prompts/05-real-content.md): replace the `[BRACKETS]`
- [ ] 06. [Review and give notes (phone and desktop)](prompts/06-review.md): notes, not vibes, and a phone check
- [ ] 07. [Approve and launch](prompts/07-launch.md): your yes, a real link, and `DECISIONS.md`

## What is in the folder

- `index.html`, `about.html`, `services.html`, `contact.html`: the four pages
- `css/tokens.css`: every design decision (colours, fonts, sizes, spacing)
- `css/site.css`: layout, built only from the tokens
- `BRAND.md`, `DESIGN.md`, `references/`: your brief, your rules, your inspiration
- `design-system.html`: a page that shows your colours, type, spacing and rules from the tokens
- `skills/my-brand/SKILL.md`: a Claude skill that loads your design system first
- `prompts/`: one prompt per move, plus `08-use-your-system-everywhere.md`
- `CLAUDE.md`: instructions Claude reads when it works in this repo
- `START-HERE.md`: setup steps and a master prompt for Claude in the browser
- `studio/contact.json`: who to contact for help (Claude reads it, do not edit)

## Your design system

- `design-system.html`: open it to see your rules. It reads `css/tokens.css`, so it updates when the tokens change. It is linked in the footer.
- `skills/my-brand/SKILL.md`: a skill you fill in during move 03, so Claude follows your system for anything it makes.
- `prompts/08-use-your-system-everywhere.md`: prompts for a post, flyer, newsletter, deck and brand sheet that match your site.

## Preview

Open `index.html` in your browser by double-clicking it. After each change,
refresh the page. To check the phone view, make the browser window narrow.

## Put it online

Pick one.

- **GitHub Pages:** push the repo to GitHub, then go to Settings, Pages, and deploy from the `main` branch, root folder. Your link appears after a minute.
- **Netlify Drop:** drag the whole folder onto the Netlify Drop page. You get a link straight away.
- **Vercel:** import the repo in Vercel. It needs no build settings for plain HTML.

The contact form does nothing until you connect it to a form service. Ask
Claude to do it in move 07.

## A Next.js version

Prefer React and Next.js? See the sibling template: https://github.com/OfCourseCreatives/taste-starter-next

## Need help?

Taylor McGhee at Of Course Creatives can help if you are stuck or want something bigger than this template, such as booking, payments, a full brand or hosting setup.

- Email: hello@ofcoursecreatives.com
- Book a call: https://cal.com/ofcoursecreatives/30min
- LinkedIn: https://www.linkedin.com/in/tayloramcghee
- Website: https://ofcoursecreatives.com

## Credit

Made for the Designing with Taste in the Age of AI workshop by Taylor McGhee, Of Course Creatives.

Licensed under the MIT License. See `LICENSE`.

## Came from the taste session?

Put your taste profile and photos in `taste/`, then paste `prompts/00-taste-to-design-system.md`. Claude turns your taste into the brand's design system: colours from your photos, type, spacing and "never" rules, each tied to the photo it came from.
