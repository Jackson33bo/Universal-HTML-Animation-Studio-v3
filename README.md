# Universal HTML Animation Studio

**An OpenCode skill for creating complete, cinematic 2D animated films and interactive stories in the browser.**

Universal HTML Animation Studio helps AI coding agents produce structured animated projects—not just a character sliding across a static background. It enforces individual character spritesheets, expressive animation, distinct character voices, layered environments, cinematic lighting, sound design, and real-browser quality checks.

## Features

- **Individual character assets:** every named character, including supporting roles, gets a unique design, spritesheet/rig, expressions, animation metadata, and movement style.
- **Natural animation:** anticipation, follow-through, foot planting, easing, secondary motion, expressive gestures, and varied timing.
- **Complete storytelling:** story scripts, storyboards, scene timelines, camera plans, transitions, and meaningful supporting characters.
- **Detailed environments:** layered backgrounds, props, lighting, shadows, atmosphere, and enterable interiors with room-to-room navigation when requested.
- **Distinct voices:** individual voice profiles and dialogue for every speaking character; narration is optional.
- **Sound design:** dialogue, music, ambience, Foley, subtitles, and synchronized mouth poses.
- **Browser-first runtime:** PixiJS, GSAP, Howler.js, and Vite.
- **Mandatory QA:** Playwright-based browser checks, screenshots, responsive testing, and honest PASS / FAIL / NOT TESTED reports.
- **Lightweight by design:** optional tools are only installed when needed. No Unity, Godot, or Blender requirement.

## Recommended toolchain

| Tool | Purpose | Status |
|---|---|---|
| [PixiJS](https://pixijs.com/) | 2D renderer, sprites, scenes, filters | Core |
| [GSAP](https://gsap.com/) | Natural motion, camera, timelines | Core |
| [Howler.js](https://howlerjs.com/) | Dialogue, music, SFX, ambience | Core |
| [Vite](https://vite.dev/) | Development server and production build | Core |
| [Playwright](https://playwright.dev/) | Real-browser tests and screenshots | Core QA |
| [Piskel](https://www.piskel.net/) | Manual sprite editing | Optional |
| [LibreSprite](https://github.com/LibreSprite/LibreSprite) | Desktop sprite editor | Optional |
| [Piper](https://github.com/OHF-Voice/piper1-gpl) | Local speech generation | Optional |
| [Sharp](https://sharp.pixelplumbing.com/) | Image processing and validation | Optional |
| [FFmpeg](https://ffmpeg.org/) | Optional video/audio export | Optional |
| [free-tex-packer-cli](https://www.npmjs.com/package/free-tex-packer-cli) | Sprite atlas packing | Optional |

The skill checks what is already installed and avoids downloading large models or desktop tools without need.

## Installation

Copy the `.opencode` directory from this repository into the root of your OpenCode project. If `.opencode` already exists, merge the folders instead of deleting existing configuration.

The skill is located at:

```text
.opencode/skills/universal-html-animation-studio/SKILL.md
```

The specialized agents are located in:

```text
.opencode/agents/
```

## Usage

Give OpenCode a request such as:

```text
Use Universal HTML Animation Studio to create a complete 2D animated short film.
Create unique spritesheets and animation states for every character, including
secondary characters. Give every speaking character a different voice.
Use cinematic lighting, multiple scenes, enterable interiors, natural animation,
music and sound effects. Build the browser project and do not finish until
you have tested it in a real browser and saved screenshots.
```

## Default project stack

For a new project, the skill recommends:

```bash
npm install pixi.js gsap howler
npm install -D vite playwright @playwright/test
```

Optional dependencies are added only when a specific project needs them. See the skill's `TOOLS.md` for selection and installation guidance.

## Quality standard

A project is not considered complete merely because the JavaScript parses or the build succeeds. The agent must open the actual project in a browser, inspect the scenes at normal playback speed, verify that every character and sprite appears, test dialogue and audio controls, inspect requested interiors, and save screenshots. Any untested item must be marked **NOT TESTED**.

## Project structure

```text
.opencode/
  agents/
  skills/
    universal-html-animation-studio/
      SKILL.md
      TOOLS.md
      CHARACTER_PIPELINE.md
      AUDIO_AND_VOICES.md
      QA_AND_RELEASE.md
```

## License

The skill and agent instruction files in this repository are released under the MIT License. Third-party tools and generated/downloaded assets retain their own licenses. See [LICENSE](LICENSE) and each project's license before redistribution.
