# Chalk

Hand Claude Code a link to a dense paper, blog post, or product announcement, and Chalk turns it into a narrated 1080p animated video. You review the script before anything renders, watch the finished cut, and give revision notes the same way you talk to a film editor.

Chalk is a Claude Code plugin for macOS and Linux. It reads your primary sources, writes a script, builds clean Manim animations with no LaTeX required, records narration with ElevenLabs or a free local voice, mixes in music and captions, and renders an MP4 along with an optional web page to host it.

## Install

**1. Add the plugin** in Claude Code:

```
/plugin marketplace add irfanalimd/chalk
/plugin install chalk@chalk
```

**2. Install the required tools.** Chalk needs ffmpeg with libass support, cairo, pango, and `uv`, plus `yt-dlp` if you plan to include real video clips. You do not need LaTeX.

On macOS:

```
brew install ffmpeg-full uv yt-dlp pkg-config cairo pango
```

On Ubuntu or Debian:

```
sudo apt install ffmpeg build-essential pkg-config libcairo2-dev libpango1.0-dev
curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool install yt-dlp
```

**3. Add an ElevenLabs key, if you have one.** Without a key, Chalk narrates with Kokoro, a free local voice that downloads about 350 MB on its first run. Kokoro sounds clear, though ElevenLabs voices sound more natural. To use ElevenLabs, add this line to your `~/.zshrc` or `~/.bashrc` file:

```
export ELEVENLABS_API_KEY=your-key
```

The key needs text-to-speech access. If your key also has music generation permission, Chalk can compose an original score. Otherwise, and whenever no key is set, it crossfades licensed library tracks instead.

That covers the machine setup. Whenever you ask for a new video, Claude sets up a dedicated folder for that project with its own Python 3.12 virtual environment and local CMU Serif fonts.

## Make a video

Ask Claude for a video in plain English:

```
Make a chalk video about this paper: <link>. Two minutes, for people with a STEM degree
but no background in the field.
```

```
Make a long chalk video explaining the whole "Attention Is All You Need" paper.
Use the paper's figures where they help.
```

Claude reads the link and its underlying material, asks one short round of clarifying questions, and shows you the complete script before generating audio or rendering scenes.

Chalk has two length modes:

- **Short.** The default mode runs 2 to 3 minutes and explains why a result matters.
- **Long.** Ask for a "long" video, a "deep dive", or an 8 to 10 minute runtime to walk through an entire paper chapter by chapter with title cards and a progress rail.

## Revisions

Ask for edits the way you give notes to an editor:

```
Make the photo credit smaller and put it under the picture.
Add half a second of pause between topics.
The audio cuts off before the title card. Fix that.
Use a male voice. Save this as v2 and keep v1.
```

Chalk copies delivered files and sources into `versions/vN/` before building a revision, so earlier versions stay intact. When you ask for a pacing change, Chalk inserts silence into the existing voice track via `script/narration.json` instead of regenerating an approved take, and Manim animations stay synchronized because they cue to spoken words rather than hardcoded seconds.

## How the pipeline works

Claude runs each stage for you, and you can also inspect or run individual scripts from `skills/chalk/scripts/`:

1. **Script and storyboard.** Claude reads the source material, writes `script/script.md`, and waits for your approval.
2. **Voice and timing.** `tts.py` synthesizes narration with ElevenLabs or Kokoro, trims stray breaths or fragments at section tails, inserts configured pauses, and saves word-level timestamps to `build/timing.json`.
3. **Manim scenes.** Each beat gets a Python scene file cued to spoken phrases with `self.cues.at(...)` and `self.cues.after(...)`. Long videos can run multiple `scene-builder` agents in parallel.
4. **Footage and music.** `clips.py` crops, grades, and sizes real video inserts for on-screen picture-in-picture windows. `music.py` generates an ElevenLabs score or crossfades library tracks at story turns.
5. **Assembly.** `assemble.py` writes an OpenTimelineIO timeline to `build/edit.otio`, composites video inserts, ducks music under narration, adds subtle vignette and grain, and renders `build/master.mp4` at 1080p60 normalized to -14 LUFS.
6. **Captions and quality check.** `captions.py` aligns `faster-whisper` timestamps to the script, places single-line word-highlighted captions where they cover the least content, and writes `build/final.mp4` and `build/captions.srt`. `critic.py` checks format, loudness, black frames, freezes, word error rate, and voice sync, and outputs contact sheets to `build/critic/`.
7. **Optional web page.** `web.py` encodes a 1080p30 video sized under 100 MB, captures a poster frame, and writes a self-contained HTML page with chapter links.

## Examples

The `examples/` directory contains the full scripts, narration settings, project configs, and Manim scenes for two finished videos:

- [examples/needle-problem/](examples/needle-problem/) is a short video on a 2026 result about the Kakeya needle problem.
- [examples/attention-paper/](examples/attention-paper/) is a long walkthrough of "Attention Is All You Need".

## Limits and troubleshooting

A few practical boundaries apply to every Chalk project:

- Output is 16:9 widescreen only, and narration and captions support English.
- Scene code is written fresh for each video. Chalk supplies the visual style, timing helpers, and automated checks rather than a catalog of pre-built scenes.
- Deciding whether a third-party clip is cleared for use is up to you. Chalk tracks source URLs in `project.json` and credits each clip on screen.

Common setup fixes:

- **Missing libass in ffmpeg.** Captions require an ffmpeg build with `subtitles`, `xfade`, and `loudnorm` filters. Homebrew's `ffmpeg-full` and Ubuntu's `ffmpeg` include them, or you can point Chalk at another binary with `CHALK_FFMPEG=/path/to/ffmpeg`.
- **Wrong caption font on Linux.** The default caption font is Avenir Next, which ships with macOS. Put a font file in your project's `assets/fonts/` folder and set `"captions"` in `project.json` to match it.
- **Out-of-memory scene renders.** Rendering several 1080p scenes at once can exhaust RAM on an 8 GB machine. Add swap or ask Claude to render one scene at a time.
- **Music generation returns 401.** Your ElevenLabs key lacks music generation access. Ask for library music instead, or run `music.py --library`.
- **Per-project keys and voice selection.** Put `ELEVENLABS_API_KEY` in a project's `.env` file instead of your shell profile, or set `"engine": "local"` and `"local_voice": "am_michael"` in `script/narration.json` for a male local voice.

## Contributing

Clone the repository to inspect the plugin, modify pipeline scripts, or add documentation:

```bash
git clone https://github.com/irfanalimd/chalk.git
cd chalk
```

Repository layout:

- `.claude-plugin/` holds `plugin.json` and `marketplace.json` for Claude Code plugin registration.
- `agents/` defines the `scene-builder` subagent instructions and constraints.
- `skills/chalk/` contains `SKILL.md`, stage guides in `references/`, pipeline scripts in `scripts/`, and starter files for new projects in `template/`.
- `docs/` holds the pipeline manual and reusable prompt brief.
- `examples/` stores the complete `needle-problem/` and `attention-paper/` projects.

Before opening a pull request, verify Python syntax, shell script syntax, and JSON manifests locally without leaving `__pycache__` directories in the working tree:

```bash
python3 -c "import ast, glob; [ast.parse(open(p).read(), p) for p in glob.glob('skills/chalk/scripts/*.py') + glob.glob('examples/*/scenes/*.py')]"
bash -n skills/chalk/scripts/setup.sh
python3 -c "import glob, json; [json.load(open(p)) for p in glob.glob('.claude-plugin/*.json') + glob.glob('skills/chalk/template/*.json') + glob.glob('examples/*/*.json') + glob.glob('examples/*/script/*.json')]"
```

If you change `skills/chalk/template/` or `skills/chalk/scripts/new_project.py`, test creating both short and long project folders in `/tmp`:

```bash
python3 skills/chalk/scripts/new_project.py /tmp/chalk-short-test
python3 skills/chalk/scripts/new_project.py /tmp/chalk-long-test --long
```

Tips for smooth pull requests:

- Keep each PR focused on one stage, script, or reference document.
- Pipeline scripts run inside per-project environments pinned to `pillow<11.3` for Manim compatibility, so verify image or font changes against a real project render with `render_scenes.py --preview`.
- Update the matching guide in `skills/chalk/references/` or `docs/how-it-works.md` whenever CLI flags or config fields change.

## More

- [How it works](docs/how-it-works.md) explains running steps by hand, the generated project layout, limits, and troubleshooting.
- [A reusable brief](docs/brief.md) gives you a prompt you can paste into a project's `CLAUDE.md`.
