# WeddingWitchMod

Archipelago randomizer mod for Wedding Witch. Downloads: https://github.com/chickentuna/WeddingWitchMod/releases

## Setup guide

### Required software

- Wedding Witch on Steam
- BepInEx 6 (Unity.Mono, x64), linked below
- The Wedding Witch Archipelago mod, from
  [its releases page](https://github.com/chickentuna/WeddingWitchMod/releases/latest),
  which also carries the `.apworld` and a template YAML

### 1. Install BepInEx

Download the file for your platform:

- **Windows**: [BepInEx-Unity.Mono-win-x64-6.0.0-be.785](https://builds.bepinex.dev/projects/bepinex_be/785/BepInEx-Unity.Mono-win-x64-6.0.0-be.785%2B6abdba4.zip)
- **Linux**: [BepInEx-Unity.Mono-linux-x64-6.0.0-be.785](https://builds.bepinex.dev/projects/bepinex_be/785/BepInEx-Unity.Mono-linux-x64-6.0.0-be.785%2B6abdba4.zip)

BepInEx 5 (the "stable" release on GitHub) and the IL2CPP builds do not work with this mod.

Unzip it into the game folder, the one holding `Wedding Witch.exe` on Windows or
`Wedding Witch.x86_64` on Linux. Steam's *Manage → Browse local files* opens it.

**Linux only**: run `chmod +x run_bepinex.sh` in the game folder, then set the game's Steam
launch options to `./run_bepinex.sh %command%`.

Launch the game once and quit. That first run creates `BepInEx/plugins`.

### 2. Install the mod

Unzip `WeddingWitchArchipelago-<version>.zip` into the same game folder, not into
`BepInEx/plugins`: the zip already contains that path. You should end up with:

```
Wedding Witch/BepInEx/plugins/WeddingWitchArchipelago/WeddingWitchArchipelago.dll
```

### 3. Install the apworld

Put `wedding_witch.apworld` in `custom_worlds/` in your Archipelago install, then edit
`WeddingWitch.yaml` and put it in `Players/`. Both the host generating the seed and anyone
tracking it need the apworld.

### 4. Connect

Launch the game. The Archipelago panel opens by itself on the main menu; <kbd>F1</kbd>
toggles it. Fill in the server address, port, your slot name and the room password if there
is one, then press Connect or <kbd>Enter</kbd>. The arrow keys and <kbd>Tab</kbd> move between
the fields and buttons.

The details are remembered for next launch. You can also set them in the `[Connection]`
section of `BepInEx/config/com.jpn.weddingwitch.archipelago.cfg`, where `ConnectOnStart = true`
connects on launch without the panel.

## AI disclosure

I used AI tools.

I assumed the role of Orchestrator, in which I directed a multi agentic workflow to create the mod step by step with frequent human QA sessions.

I provided sources and manually wrote examples of what I wanted the code to look like, I designed the architecture and deployment processes.

As a long time software engineer transitioning into the AI era, I am encouraged to develop such AI workflows professionally, and ap world dev is a great way for me to practice this.
