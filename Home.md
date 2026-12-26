# Armor Cosmetic

**Armor Cosmetic** lets a player wear two sets of armor: the real armor that gives protection, and a **cosmetic** set that is only drawn on the player model. It also lets you hide each armor piece so your skin shows through, and turn cosmetic rendering off on your own client (for example for PvP).

> Armor Cosmetic is a fork of **CosmeticArmorReworked** by **zlainsama** and **dmillerw**, distributed under the **Minecraft Mod Public License (MMPL) 1.0.1**. It is not affiliated with or endorsed by the original authors. See [Credits and license](Credits-and-License).

## Versions

One wiki covers every build. Each row is a published branch of [codex-skd/armor-cosmetic](https://github.com/codex-skd/armor-cosmetic).

| Minecraft | Loader | Armor Cosmetic | Java | Branch |
|---|---|---|---|---|
| 1.21.1 | NeoForge 21.1.259 | 1.0.7 | 21 | `minecraft/1.21.1/neoforge-21.1.259/main` |
| 1.21.1 | Fabric Loader 0.19.5 + Fabric API 0.116.17+1.21.1 | 1.0.5 | 21 | `minecraft/1.21.1/fabric-0.19.5/main` |
| 1.21.1 | MinecraftForge 52.1.16 | 1.0.1 | 21 | `minecraft/1.21.1/forge-52.1.16/main` |
| 1.20.1 | MinecraftForge 47.4.23 | 0.0.0-beta.2 | 17 | `minecraft/1.20.1/forge-47.4.23/main` |
| 1.20.1 | Fabric Loader 0.19.5 + Fabric API 0.92.6+1.20.1 | 0.0.0-beta.2 | 17 | `minecraft/1.20.1/fabric-0.19.5/main` |
| 26.1.2 | NeoForge 26.1.2.78 | 1.1.13 | 25 | `minecraft/26.1.2/neoforge-26.1.2.78/main` |
| 26.1.2 | Fabric Loader 0.19.5 + Fabric API 0.155.3+26.1.2 | 1.0.7 | 25 | `minecraft/26.1.2/fabric-0.19.5/main` |
| 26.1.2 | MinecraftForge 64.1.4 | 1.0.2 | 25 | `minecraft/26.1.2/forge-64.1.4/main` |
| 26.2 | NeoForge 26.2.0.95 | 1.2.11 | 25 | `minecraft/26.2/neoforge-26.2.0.95/main` |
| 26.2 | Fabric Loader 0.19.5 + Fabric API 0.161.0+26.2 | 1.0.7 | 25 | `minecraft/26.2/fabric-0.19.5/main` |
| 26.2 | MinecraftForge 65.1.4 | 1.0.2 | 25 | `minecraft/26.2/forge-65.1.4/main` |
| 26.3 | NeoForge 26.3.0.99 | 1.0.8 | 25 | `minecraft/26.3/neoforge-26.3.0.99/main` |
| 26.3 | Fabric Loader 0.19.5 + Fabric API 0.161.0+26.3 | 1.0.7 | 25 | `minecraft/26.3/fabric-0.19.5/main` |
| 26.3 | MinecraftForge 66.0.11 | 1.0.2 | 25 | `minecraft/26.3/forge-66.0.11/main` |
| 26.2 | NeoForge 26.2.0.45-beta *(legacy)* | 1.0.18 | 25 | `minecraft/26.2/neoforge-26.2.0.45-beta/main` |
| 26.2 | NeoForge 26.2.0.37-beta *(legacy)* | 1.0.17 | 25 | `minecraft/26.2/neoforge-26.2.0.37-beta/main` |
| 26.2 | NeoForge 26.2.0.32-beta *(legacy)* | 1.0.5 | 25 | `minecraft/26.2/neoforge-26.2.0.32-beta/main` |

### What is the same everywhere

- Four cosmetic slots (head, chest, legs, feet), the per-slot **skin toggle**, and the client-side **rendering toggle**.
- The `/clearcosarmor` and `/coshat` commands.
- Cosmetic items are saved on the server, one `<uuid>.cosarmor` file per player in the world's player data folder.
- The Java API: `CosArmorAPI`, `CAStacksBase` and the `CosArmorDeathDrops` hook.

### What changes between builds

- **Loader**: NeoForge and MinecraftForge builds use TOML configs (`config/armor_cosmetic/client.toml` and `common.toml`); Fabric builds use one JSON file (`config/armor_cosmetic.json`). The death-drop hook is a NeoForge event, a Forge event, or a Fabric callback. The Forge builds have no in-game config screen. These are **MinecraftForge** builds, not NeoForge: the two loaders are not interchangeable. See [API](API).
- **Key binding**: unbound by default on 1.21.1 and on NeoForge 26.1.2 (1.1.13 and later) and 26.2 (1.2.11 and later), **Left Alt** on the other 26.x builds.
- **Legacy NeoForge 26.2 betas** (26.2.0.32, 26.2.0.37 and 26.2.0.45): older interface and config layout, a different `/coshat`, and different death rules. Each page has a *Legacy 26.2 betas* note. The current NeoForge 26.2 build is 26.2.0.57.
- **Languages**: all current builds ship 13 languages: English, Spanish (Spain and Mexico), German, French, Italian, Polish, Japanese, Portuguese (Brazil), Russian, Chinese (Simplified and Traditional) and Korean.

## Pages

- [Getting started](Getting-Started): installation and requirements.
- [Cosmetic inventory](Cosmetic-Inventory): the buttons, the slots and the toggles.
- [Configuration](Configuration): every option, for NeoForge, Forge and Fabric.
- [Commands](Commands): `/clearcosarmor` and `/coshat`.
- [Death and storage](Death-and-Storage): what happens to cosmetic items when you die, and where they are saved.
- [API](API): using Armor Cosmetic from another mod.
- [Credits and license](Credits-and-License)

Bugs and suggestions: [issue tracker](https://github.com/codex-skd/armor-cosmetic/issues).

---

Armor Cosmetic is a fork of [CosmeticArmorReworked](https://www.curseforge.com/minecraft/mc-mods/cosmetic-armor-reworked) by zlainsama and dmillerw, distributed under the Minecraft Mod Public License (MMPL) 1.0.1. Not affiliated with or endorsed by the original authors.
