# Alice's Paper Wonderland

Walk Alice through a world of folded paper that rises around her as she goes. Follow the roads, collect tokens, open 25 doors, each with a picture and a line from the book, and fill your album.

![Alice walks a papercut path while paper trees and a river stand up around her](docs/demo.webp)

**[▶ Play it at agentclassroom.dev/art/paper-wonderland](https://agentclassroom.dev/art/paper-wonderland)**: free, no sign-in, nothing to install.

## See it

<table>
<tr><td width="50%" align="center" valign="top"><img src="docs/door.webp" alt="Alice stands at a keyhole door, it opens, and its picture and line from the book come up"><br><b>Open a door</b>: a picture and a line from the book behind each</td><td width="50%" align="center" valign="top"><img src="docs/lands.webp" alt="A moment in each of the five lands"><br><b>Five lands</b>, five doors in each</td></tr>
<tr><td width="50%" align="center" valign="top"><img src="docs/map.webp" alt="The Map shows where she has been, then the Album of scenes found"><br><b>Map and Album</b>: where you've been, what you've found</td><td width="50%" align="center" valign="top"><img src="docs/phone.webp" alt="On a phone, the thumb stick walks Alice up the path" width="180"><br><b>On a phone</b>: a thumb stick, or tap where to go</td></tr>
</table>

## What you can do

- **Walk**: W A S D or the arrow keys, click or tap where to go, or use the thumb stick on a phone.
- **Find the doors**: 25 keyhole doors, five in each land. Each opens a new picture with a line from *Alice's Adventures in Wonderland*, and the **Album** keeps the ones you've found. Save a scene's picture to keep it.
- **Find your way**: the **Map** shows where you've been and names each land by its doors, and a chip points to the next door.
- **Listen**: pick a track from the **Music** list.
- Your progress stays in your browser, and nothing is sent anywhere.

## How it works

The game is one built file, `wonderland/wonderland.js`: a React overlay (the buttons, Album, Map and Music) on a three.js paper engine, a fork of Papertrails. The parts inside it:

```mermaid
flowchart TD
    page["index.html"] --> bundle["wonderland/wonderland.js<br/>one built file"]
    bundle --> ui["React overlay<br/>Album, Map, Music,<br/>doors, thumb stick"]
    bundle --> engine["paper engine<br/>(three.js)"]
    engine --> world["world<br/>an endless page,<br/>built by wave function collapse"]
    world --> fold["fold<br/>each paper flap springs<br/>up as Alice comes near"]
    world --> doors["doors<br/>25 doors on the roads"]
    doors --> scenes[("wonderland/scenes/<br/>25 pictures")]
    engine --> player["player<br/>keys, tap, stick"]
    engine --> render["render<br/>lights, day and night,<br/>water, paper colors"]
    engine --> audio["audio<br/>music and paper sounds"]
    ui --> save[("your browser's<br/>localStorage")]
```

- **An endless page.** The world is cut into 8 × 8 chunks, and each chunk is solved by wave function collapse from the world's seed and its place alone. So the same seed always gives the same world, in whatever order you walk it, and a chunk can be dropped and rebuilt exactly.
- **Roads and rivers that join.** Before a chunk is solved, its borders are settled by stateless hash fields: rivers cross wherever two corners differ, so every river runs on into the next chunk. The doors are planned from the seed first, and each is pinned to a branch of the road network.
- **Paper that rises.** Every flap of paper (a tree, a fence, a house) has one hinge and one spring. As Alice comes near, it springs upright and overshoots a little, and it folds flat again behind her.
- **A sprite on the page.** Alice is drawn from a sprite sheet (`wonderland/atlas/`) on paper textures (`wonderland/textures/`), lit by the engine's day, night and land colors.

## Run it yourself

It's a static page. Serve this folder with any static file server, then open the address it prints:

```bash
python -m http.server 8000      # then open http://localhost:8000
```

Opening `index.html` straight from disk won't work, because browsers block JavaScript modules there. It draws with WebGL, so it wants a real graphics card.

## Files

| File | What it is |
|---|---|
| `index.html` | The page, as agentclassroom.dev serves it |
| `wonderland/wonderland.js`, `wonderland.css` | The game: one built, minified file |
| `wonderland/atlas/` | Alice's sprite sheet |
| `wonderland/scenes/` | The 25 scene pictures, each with a small thumbnail |
| `wonderland/textures/` | The paper |
| `wonderland/music/` | The music list |
| `site/` | The icons the page shares with the rest of the site |
| `docs/` | The clips in this README, recorded from the page as it plays |

## Credits and license

- Code (`*.js`, `*.css`, `index.html`): MIT, in [LICENSE](LICENSE). The engine is a fork of Papertrails by Shikhar (MIT, [wonderland/LICENSE-PAPERTRAILS.txt](wonderland/LICENSE-PAPERTRAILS.txt)), and the bundle includes React and three.js (both MIT).
- Pictures, music and words: CC BY-NC-SA 4.0, in [LICENSE-ART.md](LICENSE-ART.md). *Alice's Adventures in Wonderland* (Lewis Carroll, 1865) is in the public domain.

## Part of Agent Classroom

Alice's Paper Wonderland is one of the art pieces at [agentclassroom.dev/art](https://agentclassroom.dev/art), next to a free hands-on course on building AI agents ([agent-classroom](https://github.com/leofuxiaohui/agent-classroom)). This repo is copied from the site's source each time the piece changes, so a pull request is applied there by hand. Issues are welcome.
