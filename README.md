<h1 align="center">Video studio skills</h1>

<p align="center"><b>Run a small video studio on your own computer: study what works, direct the voice, make the music and post everywhere.</b></p>

<p align="center"><img src="assets/demo.gif" width="830" alt="Animation: someone asks &quot;Study this video I like, then plan mine the same way.&quot;, the skills run, and a before and after appears"></p>

```
npx skills add mohanadbarakattt/video-studio-skills
```

Then ask your AI:

> Study this video I like, then plan mine the same way.

Free, [MIT](LICENSE), no account.

## Before and after

Made-up measurements. Why does this video work?

| Before | After |
|---|---|
| It feels fast and fun | 34 seconds, 14 cuts, 2.1 s a shot<br>Question at 1.8 s, answer at 29 s<br>0.6 s of quiet before the loudest hit |

## What is inside

Free tools measure the video, so the plan copies a method and not somebody's work. Drafts first, always.

| Skill | Job |
|---|---|
| `set-up-studio` | Free tools for each job, their licence traps and a folder plan |
| `study-a-video` | Measures why a video you like works, so you copy the method and not the video |
| `direct-the-voice` | Gives every line a tone, then checks speed, pauses and force |
| `drawn-presenter` | A talking drawn host, made offline |
| `make-music-with-code` | Background tracks that loop, with nothing sampled |
| `post-everywhere` | One video, many channels, drafts first |

**Needs:** FFmpeg for studying videos, Node.js for music and the presenter. The voice and posting skills need nothing.

## Install

**Any coding agent** (Claude Code, Codex, Cursor and others): `npx skills add mohanadbarakattt/video-studio-skills`

**Claude Code plugin:**

```
/plugin marketplace add mohanadbarakattt/video-studio-skills
/plugin install content-manager@video-studio-skills
```

**ChatGPT, Gemini or any other AI:** give it [all-in-one.md](all-in-one.md), the whole kit in one file.

**By hand:** copy the folders in `skills/` into your agent's skills folder. For Claude Code that is `~/.claude/skills/`.

## What it will not do

- It can measure how a video is made. It cannot know why it got views.
- FFmpeg is needed for studying videos, and Node.js for the music.
- Nothing is posted until you say so.

## More free kits

[SEO and GEO skill](https://github.com/mohanadbarakattt/seo-geo-skill) · [Website skills](https://github.com/mohanadbarakattt/website-skills) · [Marketing team skills](https://github.com/mohanadbarakattt/marketing-team-skills) · [Sales team skills](https://github.com/mohanadbarakattt/sales-team-skills) · [Reverse engineering skills](https://github.com/mohanadbarakattt/reverse-engineering-skills) · [Explainer video skills](https://github.com/mohanadbarakattt/explainer-video-skills) · [Desktop app skills](https://github.com/mohanadbarakattt/desktop-app-skills) · [Product launch skills](https://github.com/mohanadbarakattt/product-launch-skills) · [CV skill](https://github.com/mohanadbarakattt/cv-skill) · [Builder skills](https://github.com/mohanadbarakattt/builder-skills)

All of them, with pictures and an AI connector: [mbai-group.com/open-source](https://mbai-group.com/open-source)

Did it help, or go wrong? [Open an issue](https://github.com/mohanadbarakattt/video-studio-skills/issues) and say what you asked and what came back.
