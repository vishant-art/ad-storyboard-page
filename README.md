# ad-storyboard-page

A storyboard an editor builds from: real 9:16 frames tagged footage, graphic or 3D, a frame-accurate beat sheet, a timeline strip and a build plan.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/ad-storyboard-page ~/.claude/skills/ad-storyboard-page
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. A browser to open the page. For real frames you need the voice-over or footage and word timestamps from any transcriber.

## First run

Open the example page to see the layout (macOS; on other systems open the file in your browser):

```bash
open ~/.claude/skills/ad-storyboard-page/templates/storyboard.html
```

It shows a made-up 5.3-second ad: a timeline strip, four frame cards tagged 3D, transition or motion graphic, a beat sheet and design notes. Then in Claude Code, say: "Make a storyboard page for this ad. The line is: <your line>. Word timings are in words.json."

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
