# Animation Skills

An original Indonesian-language skill pack for AI agents that help animation
and short-form video creators. Each skill is a folder containing a `SKILL.md`
file with `name` and `description` frontmatter, following the Claude Code and
Codex skill convention. Other agents that read the same format can use it too.

The pack covers short-form production practice for Reels, TikTok, and Shorts:
storyboards, hooks, captions, sound effects, and Three.js scenes. Skill
bodies are written in Indonesian, with concrete examples throughout.

## Skills

| Skill | Purpose |
| --- | --- |
| [storyboard-animasi-pendek](skills/storyboard-animasi-pendek/SKILL.md) | Storyboards for 3D animation and vertical 9:16 video, 8 to 60 seconds, 3-second hook, one event per shot, asset list, full 5-shot example. |
| [hook-video-pendek](skills/hook-video-pendek/SKILL.md) | First-3-seconds hooks for Reels, TikTok, and Shorts, story and fact patterns, no deceptive clickbait, hook testing. |
| [caption-animasi](skills/caption-animasi/SKILL.md) | Captions and on-screen text for vertical video, platform safe zones, size, contrast, timing, accessibility. |
| [sfx-reaksi](skills/sfx-reaksi/SKILL.md) | Reaction sound effects and background music placement, restraint rules, volume, audio licensing, and Content ID. |
| [threejs-adegan-pendek](skills/threejs-adegan-pendek/SKILL.md) | Short Three.js scenes for animation and the web, camera, lighting, materials, easing, performance, reduced motion, export. |

## Install

### Claude Code

```bash
git clone https://github.com/Firzadf/skill-animasi.git
mkdir -p ~/.claude/skills
cp -r skill-animasi/skills/* ~/.claude/skills/
```

For a single project, copy into `.claude/skills/` inside the project instead.

### Codex

```bash
mkdir -p ~/.codex/skills
cp -r skill-animasi/skills/* ~/.codex/skills/
```

### Other agents

Any agent that reads `SKILL.md` files with `name` and `description`
frontmatter can use this pack. Copy the skill folders into that agent's skill
location, or point the agent at the relevant `SKILL.md` before animation and
short-form video work.

## Usage

Ask the agent as usual. Each skill description tells the agent when the skill
is relevant. Example requests, in Indonesian or English:

- `Make a 30-second 3D animation storyboard about a cat being adopted.`
- `Fix the hook of this fact video about the smell of rain.`
- `My captions are hidden behind the comment button, reposition them.`
- `Make an SFX map for a touching 30-second story video.`
- `Build a Three.js scene with a floating sphere and a ring for a web hero.`

Skills combine well in one job. A common flow is hook, storyboard, captions,
then sound effects, before production starts.

## Contributing

New skills and improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md)
first. Content must be original, written in clean Indonesian, and grounded in
concrete examples rather than empty theory.

## License

MIT, see [LICENSE](LICENSE). Free to use, modify, and distribute, including
commercially, with the license notice included.
