# Scenova

An AI director plugin for Claude Code and Codex that turns stories, screenplays, and scene outlines into continuity-safe, editable Three.js and Remotion film projects — with no external generation services or API keys required.

## Key Capabilities

- **Continuity-first story contracts**: Establishes immutable kebab-case IDs for characters, locations, wardrobe, props, voices, and timeline events in `story/story-bible.json` before generating `story/screenplay.md`, `story/shot-list.json`, and `story/asset-manifest.json`.
- **Schema & continuity validation**: Ships a dependency-free Python validator (`validate_story.py`) that verifies required contract fields, frame-accurate shot sequencing, unique shot IDs, and character/location references across shots and dialogue.
- **Procedural 3D & deterministic rendering**: Scaffolds a TypeScript React Three Fiber (`@react-three/fiber`, `@react-three/drei`, `@remotion/three`) and Remotion project driven by `useCurrentFrame()` and `interpolate()` so frames and revisions render deterministically.
- **Synced captions & procedural WAV audio**: Displays shot-relative dialogue via a shared `Captions` component (`src/components/Captions.tsx`) and includes a dependency-free Node.js WAV synthesizer (`synthesize_audio.mjs`) for `sine`, `triangle`, `sawtooth`, and filtered `noise` cues.
- **Targeted revisions**: Keeps story contracts and shared registries decoupled so individual scenes can be modified and re-rendered without breaking established identities.

## Repository Structure

```text
.
├── .claude-plugin/                  # Claude Code plugin & marketplace manifests
│   ├── marketplace.json
│   └── plugin.json
├── .codex-plugin/                   # Codex plugin manifest
│   └── plugin.json
├── assets/
│   └── project-template/            # Starter Three.js + Remotion film project
│       ├── package.json
│       ├── scripts/                 # Copied validator & WAV synthesizer
│       ├── src/                     # Remotion Root, Film, Captions, and Shot components
│       └── story/                   # Starter story-bible, screenplay, shot-list, asset-manifest
└── skills/
    └── create-film-project/         # Core AI director skill
        ├── SKILL.md                 # End-to-end production workflow & continuity rules
        ├── agents/                  # Claude and OpenAI/Codex skill interface metadata
        ├── references/              # Data contracts, procedural asset, and rendering guides
        └── scripts/                 # init_film_project.py, validate_story.py, synthesize_audio.mjs
```

## Usage

### As a Plugin / Skill

This repository packages the `create-film-project` skill with manifests for both Claude Code (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`) and Codex (`.codex-plugin/plugin.json`). Load the plugin from this repository and prompt your agent, for example:

- *"Turn my story into a 60-second animated film."*
- *"Continue this film with the same characters."*
- *"Revise scene 3 and render the final video."*

### Scaffolding & Working with a Film Project Directly

**Prerequisites:** Python 3, Node.js, and npm.

1. **Initialize a new film project** from the starter template:

   ```bash
   python3 skills/create-film-project/scripts/init_film_project.py <destination>
   ```

   Pass `--force` to initialize into a non-empty directory.

2. **Install dependencies and run project scripts** inside `<destination>`:

   ```bash
   cd <destination>
   npm install
   npm run validate       # Validate story-bible.json and shot-list.json (python3 scripts/validate_story.py .)
   npm run typecheck      # Type-check with tsc --noEmit
   npm run preview        # Open Remotion Studio (remotion studio src/index.ts)
   npm run render         # Render MP4 to out/film.mp4 (remotion render src/index.ts Film out/film.mp4)
   ```

3. **Synthesize procedural WAV audio cues** (optional build step before rendering):

   ```bash
   node scripts/synthesize_audio.mjs public/assets/audio/theme.wav \
     --duration 4 --freq 220 --wave triangle --gain 0.6 --fade 0.3
   ```

   Supported options: `--duration`, `--freq`, `--wave sine|triangle|sawtooth|noise`, `--gain`, `--fade`, `--lowpass` (`0`–`1`), and `--seed`.

## License

MIT — see [LICENSE](LICENSE).
