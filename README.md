# Nordisk themes

Scandinavian-inspired [Stylus](https://github.com/openstyles/stylus) themes for the sites I use every day: linen and birch by day, polar night and frost after dark, one fjord-blue accent.

I'm a little obsessed with Scandinavian-inspired web design: simple, calm interfaces with nothing on screen that doesn't need to be there. So I started restyling the sites I open every day to feel the same way. More sites are on the way.

Inspired by [Scandinavian Design](https://scandinavian-design.vercel.app/).

| Site | Theme | Notes |
| --- | --- | --- |
| GitHub | `github/github-nordisk.user.css` | Follows GitHub's light/dark/auto setting. Disable GitHub Dark if you have it. |
| X (Twitter) | `x/x-nordisk.user.css` | Default and Lights out modes (Dim untouched). Can hide the right-column widgets. |
| Reddit | `reddit/reddit-nordisk.user.css` | Can hide games, resources, related and promoted posts. |
| YouTube | `youtube/youtube-nordisk.user.css` | Can hide Shorts, Explore and other menu clutter. |

## Screenshots

The page content in these screenshots is dummy data. Click a site to expand it.

<details>
<summary><strong>GitHub</strong></summary>

**Day**

![GitHub Nordisk, day](screenshots/github-light.jpg)

**Night**

![GitHub Nordisk, night](screenshots/github-dark.jpg)

</details>

<details>
<summary><strong>X (Twitter)</strong></summary>

**Day**

![X Nordisk, day](screenshots/x-light.jpg)

</details>

<details>
<summary><strong>Reddit</strong></summary>

**Day**

![Reddit Nordisk, day](screenshots/reddit-light.jpg)

**Night**

![Reddit Nordisk, night](screenshots/reddit-dark.jpg)

</details>

<details>
<summary><strong>YouTube</strong></summary>

**Day**

![YouTube Nordisk, day](screenshots/youtube-light.jpg)

**Night**

![YouTube Nordisk, night](screenshots/youtube-dark.jpg)

</details>

## Install

First install the Stylus extension: [Chrome](https://chromewebstore.google.com/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne) (also Edge, Brave and other Chromium browsers) or [Firefox](https://addons.mozilla.org/firefox/addon/styl-us/).

- **One style:** open the `.user.css` file's *Raw* view with Stylus installed and click *Install style*.
- **Backup import:** Stylus → *Manage* → *Import* and pick the matching `.stylus.json`.

Each theme's options (accent colours, what to hide) are under the style's ⚙ in Stylus.

## Layout

Every site has its own folder holding the UserCSS source (`*.user.css`) and a Stylus backup file (`*.stylus.json`) built from it. Edit the `.user.css`, then regenerate the `.stylus.json` so the two stay in sync.

The `scandinavian-design` agent skill (`.agents/skills`) holds the design guidance the themes follow.

## License

BSD-2-Clause. See [LICENSE](LICENSE).
