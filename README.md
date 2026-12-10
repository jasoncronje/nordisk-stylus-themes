# Nordisk themes

Scandinavian-inspired [Stylus](https://github.com/openstyles/stylus) themes for the sites I use every day: linen and birch by day, polar night and frost after dark, one fjord-blue accent.

| Site | Theme | Notes |
| --- | --- | --- |
| GitHub | `github/github-nordisk.user.css` | Follows GitHub's light/dark/auto setting. Disable GitHub Dark if you have it. |
| X (Twitter) | `x/x-nordisk.user.css` | Default and Lights out modes (Dim untouched). Can hide the right-column widgets. |
| Reddit | `reddit/reddit-nordisk.user.css` | Can hide games, resources, related and promoted posts. |
| YouTube | `youtube/youtube-nordisk.user.css` | Can hide Shorts, Explore and other menu clutter. |

## Screenshots

The page content in these screenshots is dummy data.

### GitHub

| Day | Night |
| --- | --- |
| ![GitHub Nordisk, day](screenshots/github-light.jpg) | ![GitHub Nordisk, night](screenshots/github-dark.jpg) |

### X (Twitter)

![X Nordisk, Default mode](screenshots/x-light.jpg)

### Reddit

| Day | Night |
| --- | --- |
| ![Reddit Nordisk, day](screenshots/reddit-light.jpg) | ![Reddit Nordisk, night](screenshots/reddit-dark.jpg) |

### YouTube

| Day | Night |
| --- | --- |
| ![YouTube Nordisk, day](screenshots/youtube-light.jpg) | ![YouTube Nordisk, night](screenshots/youtube-dark.jpg) |

## Install

- **One style:** open the `.user.css` file's *Raw* view with Stylus installed and click *Install style*.
- **Backup import:** Stylus → *Manage* → *Import* and pick the matching `.stylus.json`.

Each theme's options (accent colours, what to hide) are under the style's ⚙ in Stylus.

## Layout

Every site has its own folder holding the UserCSS source (`*.user.css`) and a Stylus backup file (`*.stylus.json`) built from it. Edit the `.user.css`, then regenerate the `.stylus.json` so the two stay in sync.

The `scandinavian-design` agent skill (`.agents/skills`) holds the design guidance the themes follow.

## License

BSD-2-Clause. See [LICENSE](LICENSE).
