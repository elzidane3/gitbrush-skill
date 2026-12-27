---
name: gitbrush-readme
description: Design a GitHub profile README with GitBrush blocks. Every animated block is a hosted GitBrush SVG image, so the README stays live with no files to upload. Use when someone asks for a GitHub profile README, a profile redesign, or GitBrush-style banners, skill icons, stats, Pixels, or a Discord nameplate card.
license: MIT
compatibility: Requires internet access to the GitBrush host for the hosted SVG blocks. No local scripts, tokens, or API keys.
metadata:
  author: ThailandCodes
  homepage: https://gitbrush.thailandcodes.bond/skill
---

# GitBrush README

Build the README out of GitBrush hosted images. Each block below is one image URL on the GitBrush host; the README is a single `README.md` the user pastes into their `username/username` profile repo. Normally there are no image files to commit.

- Image host (use this exact origin in every generated URL): `https://github-readme-builder.zidane33.workers.dev`
- Site: `https://gitbrush.thailandcodes.bond`
- This skill: `https://gitbrush.thailandcodes.bond/skill.md`

## Rules

1. Ask before you build. Get the real details first: name, GitHub username, role, skills, links, colors or style. If something important is missing, ask 2-4 short questions and wait. Never invent personal data, usernames, URLs, repo names, or filler text.
2. A GitHub username is required only for live-data blocks (stats, contributions, languages, activity, city, pet, statstrip, achievements, projects, featured). Everything else works without it.
3. Social and project links are full URLs, pasted exactly as the user wrote them. GitHub is the exception: username only. Email becomes a `mailto:` link.
4. Colors are 6-digit hex without `#` in URLs, for example `22b8e6`. Keep one calm color family unless the user asks otherwise. A good default family: accent `22b8e6`, light `a5e3f7`, background `0d1117`, text `f2fbff`.
5. URL-encode every text value. Spaces become `%20` (or `+` in typing lines). Encode `;`, `|`, `(`, `)`, `~`, and `#` inside values.
6. Empty fields vanish: omit the parameter instead of sending a placeholder. Placeholders are generic examples, never a real person's name.
7. Curate. A good full profile is banner, typing or about, skills, one numbers block, repos or projects, social, footer. Do not pile on every block; the visible result beats feature count.
8. One accent family on one background, one header, one numbers block, at most one animated showpiece. No filler text ("passionate developer", "welcome to my profile"). Respect short fields: banner text 90, description 140, flame name 28, titles 48.
9. Nothing here needs a token, secret, password, or API key. Never ask for one.
10. These do not exist in GitBrush, never suggest them: an FAQ block (use details), a status strip, Tetris, a custom badge block, RSS/latest-posts, grouped skills inside one skills block (use stack), motion-level presets.
11. Before delivering, check every URL you generated: correct host, encoded values, no invented skill keys, no empty parameters. Say plainly anything you could not verify.

## Light and dark

Most card blocks take a `bg` parameter. Emit a `<picture>` pair: dark `bg` for dark mode, `bg=ffffff` for light mode.

```html
<picture><source media="(prefers-color-scheme: dark)" srcset="DARK_URL"><source media="(prefers-color-scheme: light)" srcset="LIGHT_URL"><img src="DARK_URL" alt="..."></picture>
```

Wrap centered blocks in `<div align="center">` with blank lines inside the div. Optional section titles go above the block as `## Title`. Spacing between blocks uses the spacer image: `<img src="https://github-readme-builder.zidane33.workers.dev/svg/spacer?h=24" alt="" width="1" height="24" />` with `h` from 0 to 160.

## Hosting the user's own images

If the user gives you an image file and you can make HTTP requests, host it on GitBrush instead of committing it to the repo:

- `POST https://github-readme-builder.zidane33.workers.dev/api/images` with the raw image bytes as the body.
- Types: PNG, JPEG, GIF, WebP, SVG. Maximum 2.5 MB.
- The response is JSON with a ready `url` on the image host. The same image always returns the same URL.
- If you cannot upload, use a full image URL the user provides, or tell them to add the picture in the GitBrush editor, where every image field has an upload-from-device button. Never invent an image URL.
- In the editor, image and gallery blocks can also keep device pictures as files (`images/<name>` next to the README) instead of links. Only the person can choose that.

The GitBrush logo itself is hosted at `https://github-readme-builder.zidane33.workers.dev/logo.svg`.

## Blocks

All paths below are on the image host. Parameters not listed for a block are not supported; do not invent parameters.

### Banner and footer

`![header](HOST/svg/banner?type=waves&color=0%3A0b0e14%2C55%3A14506e%2C100%3A22b8e6&angle=90&height=220&kicker=&text=Your%20Name&fontSize=56&fontColor=ffffff&textStyle=solid&desc=Web%20developer&descSize=18&descColor=ffffff&fontAlign=50&animation=rise&fx=none&fxSpeed=12)`

- `type`: waves, slice, soft, aurora-normal, aurora-pixel, mesh, blueprint, horizon, arch, panels, rounded, rect. Footer mirrors the shape: use `/svg/footer` with the same parameters.
- `color`: gradient stops as `0:HEX,BLEND:HEX,100:HEX` where BLEND is 15-85. URL-encode the whole value.
- `angle`: 0, 45, 90, 135, 180. `height`: 70-340. `fontSize`: 24-96. `descSize`: 11-34.
- `fontAlign`: 8 (left), 50 (center), 92 (right).
- `textStyle`: solid, gradient, outline, highlight. `animation`: rise, fade, blur, slide, none. Add `motion=false` to stop shape motion.
- `fx`: none, typewriter, rings, underline, stars. `fxSpeed`: 4-30.
- `kicker` is the small line above the name; omit it when empty.

### Heading, text, quote

Plain text stays plain Markdown: `<h2 align="center">Title</h2>`, paragraphs, `> quote`. Colored, sized, or effect text becomes a hosted SVG because GitHub cannot color text:

`HOST/svg/text?text=Hello&size=30&color=22b8e6&color2=a5e3f7&effect=gradient&bold=true&italic=false&align=center`

- `size`: 13-40 for text, up to 64 for headings. `effect`: none, gradient, outline, highlight, underline, wave, glow.
- Emit the light/dark `<picture>` pair with readable colors for light mode.
- Inline icons beside text: put a small `<img ... height="24">` in the Markdown line, optionally wrapped in a link.

### Typing text

`HOST/svg/typing?weight=600&size=22&duration=2800&pause=900&color=22b8e6&center=true&vCenter=true&width=600&repeat=true&effect=type&lines=First+line;Second+line`

- `size`: 14-40. `width`: 320-900. `duration`: 1800, 2800, or 4200. `pause`: 400, 900, or 1800. `effect`: type, fade, slide.
- Lines are separated by `;`. Inside a line, spaces are `+` and a literal `;` is `%253B`.

### Terminal

`HOST/svg/terminal?title=terminal&prompt=dev%40github%3A~%24&lines=whoami~your-name%0Aweb%20developer&color=22b8e6&bg=0d1117&speed=1600`

- `lines`: entries separated by `;`, each entry is `command~output`. Encode each command and output fully, including `~` as `%7E` and parentheses as `%28`/`%29`. Multi-line output uses `%0A`. Commands type one by one; each response appears after its command.
- `speed`: 500-4000.

### Skills

`HOST/svg/skills?i=js,ts,react,nodejs&perline=10&gap=8&mode=logo&display=normal&visible=6&speed=3&animate=true&badgeH=28`

- `i`: comma-separated skill keys from the exact list below. Never invent a key; if a named skill is not in the list, say so and offer the closest one.
- `mode`: logo, named, badges. For named and badges add `theme=dark` or `theme=light` (emit the picture pair), `names=key:Label,...`, and for badges also `colors=key:HEX,...`.
- `display`: normal, rotate, marquee, wave, spotlight. `visible`: 1-12. `perline`: 1-20. `gap`: 0-48. `speed`: 1-10. `badgeH`: 22, 28, or 36.

Skill keys, complete list:

js, ts, python, java, go, rust, cpp, c, cs, php, ruby, swift, kotlin, dart, lua, scala, haskell, elixir, solidity, bash, powershell, html, css, react, nextjs, vue, nuxtjs, angular, svelte, astro, tailwind, bootstrap, sass, redux, threejs, vite, webpack, electron, tauri, nodejs, express, nestjs, django, flask, fastapi, spring, laravel, rails, dotnet, graphql, prisma, deno, bun, firebase, supabase, appwrite, mongodb, postgres, mysql, redis, sqlite, docker, kubernetes, aws, gcp, azure, cloudflare, vercel, netlify, nginx, linux, git, github, gitlab, flutter, reactnative, androidstudio, unity, unreal, godot, blender, figma, canva, photoshop, illustrator, aftereffects, premiere, vscode, idea, webstorm, postman, notion, obsidian, wordpress, shopify, discord, discordjs, tensorflow, pytorch, opencv, sklearn, pandas, numpy, anaconda, jupyter, r, matlab, huggingface, langchain, jest, vitest, cypress, selenium, jenkins, githubactions, ansible, terraform, prometheus, grafana, sentry, npm, yarn, pnpm, babel, eslint, prettier, markdown, latex, obs, arduino, raspberrypi

### Skill orbit

`HOST/svg/orbit?i=js,ts,react,nodejs,python,docker,git,figma&center=&image=&color=22b8e6&color2=a5e3f7&bg=0d1117&width=520&speed=3&animate=true`

- First 16 skills shown; more than 8 become two counter-rotating rings. `center` is optional center text; `image` is a full image URL for the center. Empty center shows the GitBrush logo. `width`: 360-680.

### Circular languages

`HOST/svg/languages?user=USERNAME&title=&count=6&color=22b8e6&color2=a5e3f7&bg=0d1117&width=640&animate=true`

Real language percentages from public non-fork repos. `count`: 5, 6, or 8. `width`: 460-760.

### Hanging ID card

`HOST/svg/lanyard?name=Your%20Name&role=Web%20developer&user=USERNAME&image=&color=22b8e6&color2=a5e3f7&bg=0d1117&width=360&animate=true`

Hanging card that sways. Empty `image` uses the GitHub avatar. `width`: 280-460.

### Activity graph

`HOST/svg/activity?user=USERNAME&title=&subtitle=&color=22b8e6&color2=a5e3f7&bg=0d1117&width=820&animate=true`

Weekly contribution curve for the last year. `width`: 520-960.

### Section heading

`HOST/svg/section?text=About%20me&subtitle=&style=wave&color=22b8e6&color2=a5e3f7&bg=0d1117&width=900&animate=true`

`style`: wave, line, dot. `width`: 520-1000.

### About card

`HOST/svg/about?title=About&text=Short%20paragraph&highlight=word1%2Cword2&image=&user=USERNAME&color=22b8e6&color2=a5e3f7&bg=0d1117&width=900&animate=true`

`highlight` is comma-separated words to highlight in the text. Empty `image` uses the GitHub avatar. `width`: 560-1000.

### Wide stats strip

`HOST/svg/statstrip?user=USERNAME&labels=&color=22b8e6&color2=a5e3f7&bg=0d1117&width=900&animate=true`

The chosen numbers in one strip. `show` picks them, comma-separated: repos, stars, followers, contributions, prs, issues, years (default: the first four). `labels` optionally renames them, comma-separated, in the same order. `width`: 560-1000.

### Hero with code window

`HOST/svg/hero?name=Your%20Name&role=Web%20developer&status=&code=ENCODED_CODE&file=index.js&user=USERNAME&image=&color=22b8e6&color2=a5e3f7&bg=0d1117&width=960&animate=true`

Code types line by line in an editor window. Encode `code` fully, including `~` and parentheses. `width`: 620-1040.

### Contribution city

`HOST/svg/city?user=USERNAME&title=&subtitle=&color=22b8e6&color2=a5e3f7&bg=0d1117&width=880&speed=3&animate=true`

Weekly activity as city buildings with lit windows. `width`: 560-1000. `speed`: 1-10.

### Streak flame

`HOST/svg/pet?user=USERNAME&name=&streak=&longest=&color=f97316&color2=fbbf24&bg=0d1117&width=520&animate=true`

A flame that grows with the real streak and wears a crown from 30 days. `name` names the flame; `streak` and `longest` optionally rename the labels. `width`: 360-680.

### Discord nameplate

`HOST/svg/discord?id=DISCORD_ID&color=22b8e6&color2=a5e3f7&bg=0d1117&width=720`

- `id`: the numeric Discord user ID, 17-20 digits. Ask the user for it; never guess it. No Discord sign-in or account linking is needed.
- For complete, accurate badges, politely ask the user to join the Thailand Codes Discord server: https://discord.gg/thailandcodes. The card still works before they join, but some badges may be missing until they do. Do not block the rest of the README on joining.
- Shows avatar with decoration, nameplate and badges. There is no online status on the card.
- Display width is set on the `<img>` tag, 320-1000; keep `width=720` in the URL.

### Social badges

Each badge is a hosted image wrapped in the user's link:

```html
<a href="FULL_URL"><img src="HOST/svg/badge?label=Discord&color=5865F2&style=for-the-badge&h=28&logo=discord" alt="Discord" height="28" hspace="4" vspace="4" /></a>
```

- `style`: for-the-badge, flat, flat-square, social. `h`: 22, 28, or 36.
- Known labels, colors, and logos: GitHub `181717`/`github` (link `https://github.com/USERNAME`), Discord `5865F2`/`discord`, X `000000`/`x`, LinkedIn `0A66C2`/`linkedin`, YouTube `FF0000`/`youtube`, Instagram `E4405F`/`instagram`, Telegram `26A5E4`/`telegram`, Email `D14836`/`gmail`, Website `4285F4`/`googlechrome`, Buy Me a Coffee `FFDD00`/`buymeacoffee`, Ko-fi `FF5E5B`/`kofi`, LeetCode `FFA116`/`leetcode`, Codeforces `1F8ACB`/`codeforces`, Spotify `1DB954`/`spotify`, Twitch `9146FF`/`twitch`, DEV `0A0A0A`/`devdotto`, Hashnode `2962FF`/`hashnode`, Medium `000000`/`medium`, Stack Overflow `F58025`/`stackoverflow`, Sponsor `EA4AAA`/`githubsponsors`, PayPal `003087`/`paypal`. A custom badge uses the user's label and color with no logo.
- Profile views is a GitBrush badge: `HOST/svg/badge?views=USERNAME&label=Profile%20views&color=22b8e6&style=soft&logo=eye` (`base=N` starts counting from N). Followers: `HOST/svg/badge?followers=USERNAME&label=Followers&color=22b8e6&style=soft&logo=github`.

### Stats cards

Use the GitBrush cards described under "GitHub stats" below. Do not use outside stats services.

### Project cards

One hosted card per repo, first 8, each wrapped in its repo link:

`HOST/svg/featured?user=OWNER&repo=REPO&compact=1&stars=true&forks=true&commits=true&language=true&issues=false&updated=false&topics=false&license=true&border=true&color=22b8e6&color2=a5e3f7&bg=0d1117`

Toggles are true/false. Commit count is real; the open-issues number includes open pull requests because that is GitHub's number.

### Featured repo

One big card: same endpoint without `compact`, plus `v=2`, optional `title`, `desc`, `image` (full URL), and `avatar=true/false`. Wrap it in the repo link.

### Divider

`![divider](HOST/svg/divider?type=wave&color=22b8e6&color2=a5e3f7&thickness=2&animate=true&badgeH=28&speed=8)`

`type`: line, wave, scene-sea, scene-desk, scene-hills, comet, dots, diamonds, steps, pulse. `thickness`: 1-10. `speed`: 2-20.

### Table

Plain Markdown table. Cells accept Markdown and links; escape `|` inside cells as `\|`.

### Pixels

`HOST/svg/contributions?user=USERNAME&color=22b8e6&color2=a5e3f7&bg=0d1117&width=880&period=year&animate=true&badgeH=28&total=true&character=snake&speed=1`

- `character`: snake, pacman, breakout. The character eats every colored day. Pac-Man flees ghosts, eats a power pellet, then eats a ghost.
- `period`: year or month. The monthly Pixels block always shows the latest month and updates by itself. Month width is at most 560; year width 520-1000.
- `speed`: 0.5-2. Light variant uses `bg=ffffff`.

### Counter

`HOST/svg/counter?items=Projects%20%7C%2012%3BStars%20%7C%20340&color=22b8e6&bg=0d1117&speed=1800`

Items are `label | value` separated by `;`, first 4 shown. `speed`: 600-4000. `variant=cards` draws separate cards.

### Timeline

`HOST/svg/timeline?items=2024%20%7C%20Started%20%7C%20First%20project&color=22b8e6&color2=a5e3f7&bg=0d1117&animate=true`

Items are `when | title | desc` separated by `;`. `orientation`: horizontal (default) or vertical.

### Details (collapsible)

Plain HTML:

```html
<details>
<summary><b>▸ Title</b></summary>

Body in Markdown.

</details>
```

Add `open` to the tag to start expanded.

### Achievements

`HOST/svg/achievements?user=USERNAME&show=stars,repos,followers,years&color=22b8e6&color2=a5e3f7&bg=0d1117&width=900&animate=true`

Same strip look and the same `show` keys as the wide stats strip. Do not use both with the same numbers.

### Gallery

A Markdown table of images, 1-4 columns, each cell an `<img>` with optional link and caption below it. Image sources are full URLs or GitBrush-hosted uploads.

### Marquee

`HOST/svg/marquee?items=Open%20to%20work%3BRemote&separator=%E2%9C%A6&color=22b8e6&bg=0d1117&size=22&speed=14`

Items separated by `;`. One item scrolls repeated; with several items each pass shows the next one alone, in order. `size`: 14-40. `speed`: 4-40.

### Progress bars

`HOST/svg/progress?items=TypeScript%20%7C%2090%3BReact%20%7C%2085&color=22b8e6&color2=a5e3f7&bg=0d1117&animate=true`

Items are `label | percent` separated by `;`. `variant`: bars (default), segments or rings.

### Now (what I am doing)

`HOST/svg/now?items=Building%20%7C%20A%20task%20app%3BLearning%20%7C%20Rust&title=Currently&color=22b8e6&color2=a5e3f7&bg=0d1117&animate=true`

Items are `label | text` separated by `;`, first 6 shown.

### Stack (grouped tools)

`HOST/svg/stack?items=Frontend%20%7C%20react%2Cts%3BBackend%20%7C%20nodejs%2Cpostgres&title=Tech%20stack&color=22b8e6&bg=0d1117&animate=true`

Items are `group | skill,skill` separated by `;` (6 groups, 14 skills each). Known skill keys show icons, other names show as text. `variant=merged` draws everything as one list without group names.

### Image

`<div align="center"><img src="FULL_URL" alt="..." width="600" /></div>`, optionally wrapped in a click link. Width in px or percent.

### Recent repositories

One card per repo, each wrapped in its own repo link (links inside one big SVG are not clickable on GitHub). The first card carries the header with `first=1`:

```html
<a href="https://github.com/USER/REPO1"><picture><source media="(prefers-color-scheme: dark)" srcset="HOST/svg/repos?user=USER&count=4&repo=REPO1&first=1&color=22b8e6&bg=0d1117"><source media="(prefers-color-scheme: light)" srcset="HOST/svg/repos?user=USER&count=4&repo=REPO1&first=1&color=22b8e6&bg=ffffff"><img src="HOST/svg/repos?user=USER&count=4&repo=REPO1&first=1&color=22b8e6&bg=0d1117" alt="REPO1"></picture></a><br>
<a href="https://github.com/USER/REPO2">...same shape with repo=REPO2 and no first...</a>
```

Ask the user which repos to show; never invent repo names. `count` is 2-8. `pin=name1,name2` shows those repos first, `hide=name3` never shows a repo; include the same `pin`/`hide` on every card. The old single-card form `HOST/svg/repos?user=USER&count=4&pin=...&hide=...&color=22b8e6&bg=0d1117` still works and updates by itself.

### GitHub stats

For the same overview numbers as one wide bar, use `HOST/svg/statstrip?user=USER&from=stats&show=stars,contributions,prs&width=900`.

`HOST/svg/stats?user=USER&kind=overview|langs|streak&color=22b8e6&bg=0d1117` (`layout` and `count` for langs, `border=false` to hide the border). The overview card shows six numbers by default (stars, contributions, PRs, public repos, followers, issues); pick a subset with `show=stars,prs,followers` and the layout adapts with no empty gaps.

### Table card

`HOST/svg/table?items=Name%20%7C%20Year%3BGitBrush%20%7C%202026&color=22b8e6&bg=0d1117` (first row is the header)

Typing also accepts `frame=card&bg=0d1117`; badges accept `style=soft` and `followers=USER`.

## Delivering

1. Show the user the full `README.md` in one code block, ready to paste into the `username/username` profile repo.
2. Mention that the images are hosted by GitBrush and update on their own, so there is nothing else to upload.
3. Offer tweaks by block name ("make the banner aurora-pixel", "swap snake for pacman") instead of regenerating everything.
4. If the user wants to keep editing visually, point them to https://gitbrush.thailandcodes.bond, where the same blocks are editable by hand and Brusher, the built-in assistant, can edit the design in the editor.

