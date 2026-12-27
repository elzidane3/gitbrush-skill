<a href="https://gitbrush.thailandcodes.bond"><img src="https://github-readme-builder.zidane33.workers.dev/svg/banner?type=waves&color=0%3A0b0e14%2C55%3A14506e%2C100%3A22b8e6&angle=90&height=240&kicker=AGENT%20SKILL&text=GitBrush&fontSize=64&fontColor=ffffff&textStyle=solid&desc=Design%20your%20GitHub%20profile%2C%20block%20by%20block&descSize=18&descColor=a5e3f7&fontAlign=50&animation=rise&fx=none&fxSpeed=12&v=5" alt="GitBrush" width="100%"></a>

<p align="center">
  <a href="https://gitbrush.thailandcodes.bond"><img src="https://github-readme-builder.zidane33.workers.dev/logo.svg" alt="GitBrush logo" height="72"></a>
</p>

<p align="center">
  The agent skill for <a href="https://gitbrush.thailandcodes.bond">GitBrush</a>, the GitHub profile README builder by ThailandCodes - Zidane.
</p>

## Install

```sh
npx skills add elzidane3/gitbrush-skill
```

Or paste this prompt to your agent and let it install the skill itself:

```text
Install the GitBrush skill by running: npx skills add elzidane3/gitbrush-skill
Then use it to design my GitHub profile README. Ask me first for my name,
GitHub username, what I do, my skills, my links, and the colors I want.
Do not invent any of my details.
```

Using a regular AI chat instead of an agent? Copy [`SKILL.md`](SKILL.md) into the chat, or upload the file, then ask for your profile. The [GitBrush skill page](https://gitbrush.thailandcodes.bond/skill) walks through both ways.

## Made with

[GitBrush](https://gitbrush.thailandcodes.bond) is built by ThailandCodes - Zidane, in plain JavaScript, HTML, and CSS. No framework, no build step.

<p align="center">
  <img src="https://github-readme-builder.zidane33.workers.dev/svg/skills?i=js,html,css,cloudflare,git,github,discord,figma&perline=8&gap=10&mode=logo&display=normal&visible=8&speed=3&animate=true&badgeH=28" alt="JavaScript, HTML, CSS, Cloudflare, Git, GitHub, Discord, Figma">
</p>

- **Languages:** JavaScript, HTML, CSS, and hand-written SVG. The editor, the templates page, and Brusher, the assistant inside the site, are all vanilla front-end code.
- **Hosting:** one Cloudflare Worker serves the site and draws every block as a live SVG image, so a finished profile is a single `README.md` with nothing else to upload.
- **Storage:** Cloudflare KV holds uploaded images, and a Durable Object keeps the private admin counters and model settings.
- **Live data:** the GitHub API feeds the stats, repos, and contributions blocks, and the Discord API feeds the nameplate card, badges included.
- **Brusher:** the in-site assistant runs on Gemini and NVIDIA models, picked by request difficulty, with fallbacks when a model does not answer.
- **Type and icons:** Readex Pro for Arabic, Space Grotesk for Latin, Lucide icons in the interface, and the sky-cyan identity drawn as SVG.

Prefer clicking? The same blocks are editable by hand in [GitBrush](https://gitbrush.thailandcodes.bond), with ready-made starting points on the [templates page](https://gitbrush.thailandcodes.bond/templates).

## License

MIT. Made by ThailandCodes - Zidane, powered by [GitBrush](https://gitbrush.thailandcodes.bond).

<a href="https://gitbrush.thailandcodes.bond"><img src="https://github-readme-builder.zidane33.workers.dev/svg/footer?type=waves&color=0%3A0b0e14%2C55%3A14506e%2C100%3A22b8e6&angle=90&height=120&text=GitBrush&fontSize=28&fontColor=ffffff&textStyle=solid&desc=powered%20by%20ThailandCodes%20-%20Zidane&descSize=14&descColor=ffffff&fontAlign=50&animation=rise&fx=none&fxSpeed=12&v=5" alt="GitBrush" width="100%"></a>
