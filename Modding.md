# SHATTERED Mod Guide

SHATTERED loads mods from ZIP files in the `Mods` folder next to `SHATTERED.exe`. A mod can replace existing resources, add playable characters to Tyrant Battle, supply HD backgrounds and foreground masks, or combine these features. Original game files remain unchanged.

## Installing and enabling mods

1. Copy the mod ZIP into `Mods`. Do not extract it there.
2. Start or restart SHATTERED and open **MODS**.
3. Select a mod to read its description, author, version, and requirements.
4. Enable the mods you want and arrange their priority.
5. Select **Apply**. While the game checks the selected mods, it shows **Please wait**. You can cancel without changing your active mods. When the confirmation appears, start a new session.

The highest enabled entry wins when two mods replace the same resource. The screen reports conflicts and their winning mod. Required mods must also be installed and enabled; installing a dependency does not automatically change priority.

Restart after adding or updating a ZIP. Cancel or Back discards changes you have not applied. Disabling a mod restores the original resources, or the next enabled replacement below it.

### Controls

| Input | Select and enable | Reorder | Apply |
| --- | --- | --- | --- |
| Mouse | Select a row; click its checkbox | Drag a row | Click Apply |
| Keyboard | Up/Down; Space or Enter | Shift+Up/Down or PageUp/PageDown | F5 or Ctrl+Enter |
| Controller | Up/Down; Confirm | L1/R1 | Start |

Clear filters before reordering. Left/Right changes the category filter; Ctrl+F opens search. Scroll over the description to read it, or use Tab/Shift+Tab on the keyboard and Select/Back on a controller. Esc or Cancel goes back.

Your enabled mods and order are saved in `mods.json`. Leave `Mods/.cache` alone: it contains files managed by the game. If necessary, you can delete the cache while the game is closed; it will be rebuilt.

## Creating a ZIP

Every ZIP needs `manifest.json` at its root. For example:

    CharacterCollection.zip
    ├── manifest.json
    ├── preview.png
    ├── models/
    │   ├── chris-costume.emd
    │   ├── rebecca-costume.emd
    │   └── scout.emd
    ├── characters/
    │   └── scout.json
    ├── portraits/
    │   └── scout.png
    └── voices/
        ├── damage-1.wav
        ├── damage-2.wav
        ├── grab-front.wav
        ├── grab-rear.wav
        └── death.wav

Compress the **contents** of your working folder. An extra enclosing folder inside the ZIP would hide the manifest from the game. The filenames in these examples are placeholders for your own compatible assets.

Use relative paths inside the manifest and character files. Keep filenames consistent, and do not use absolute paths or `..` to reach outside the package. Mods contain assets and definitions; they do not execute scripts, DLLs, or ASI plugins.

## Example 1: replace Chris and Rebecca models

Put your compatible replacement models in `models/`, add a presentation image, and create this manifest:

    {
      "formatVersion": 1,
      "id": "author.character-costumes",
      "name": "Character Costumes",
      "author": "Author",
      "version": "1.0.0",
      "description": "New playable costumes for Chris and Rebecca.",
      "categories": ["Models", "Characters"],
      "preview": "preview.png",
      "dependencies": [],
      "overrides": [
        { "target": "enemy/char10.emd", "source": "models/chris-costume.emd", "mode": "all" },
        { "target": "enemy/char13.emd", "source": "models/rebecca-costume.emd", "mode": "all" }
      ],
      "characters": []
    }

`target` identifies the original resource relative to the game asset root. `source` identifies its replacement inside your ZIP. Their filenames do not need to match. `mode` is `all`, or `tyrant-battle` to limit an override to that mode.

These are the main playable model targets:

| Character | Target |
| --- | --- |
| Chris | `enemy/char10.emd` |
| Jill | `enemy/char11.emd` |
| Barry | `enemy/char12.emd` |
| Rebecca | `enemy/char13.emd` |
| Wesker | `enemy/em1024.emd` |

Characters may also have different costume or story models. Replacing a playable model does not replace every appearance. Add a separate override for each resource you intend to change, using a model compatible with that resource's animations. NPC-only models are not automatically suitable as playable replacements.

The same override structure can replace other compatible game resources, such as textures or audio. A replacement must still use the format expected by its target, except for the supported native PLD player models described below. Use the HD background feature below for PNG/WebP room backgrounds.

### Manifest fields

* `id`: a unique, stable ID using lowercase letters, numbers, `.`, `_`, or `-`. Keep it unchanged in future updates.
* `name`, `author`, `description`, and `categories`: information shown in the mod screen.
* `version`: your mod version, such as `1.0.0`.
* `preview`: optional presentation image inside the ZIP.
* `dependencies`: IDs of other mods that must be installed and enabled.
* `overrides`: existing resources to replace. Use an empty array when there are none.
* `characters`: character definition files inside the ZIP. Use an empty array when there are none.
* `formatVersion`: `1` for existing model/character packages, or `2` when using `roomVisuals`. Version 1 packages remain supported.
* `gameVersion`: optional exact game version requirement. Omit it unless your mod needs a specific version.

Missing dependencies, dependency cycles, duplicate IDs, invalid definitions, and missing referenced files prevent the selection from being applied. Read the error in the mod screen before continuing.

## Example 2: add a Tyrant Battle character

Create `characters/scout.json`:

    {
      "id": "author.scout.character",
      "name": "Scout",
      "modes": ["tyrant-battle"],
      "profile": "Rebecca",
      "animationBank": "Female",
      "model": "models/scout.emd",
      "portrait": "portraits/scout.png",
      "loadout": {
        "equippedSlot": 0,
        "slots": [
          { "itemId": 5, "amount": 6 },
          { "itemId": 14, "amount": 24 },
          { "itemId": 68, "amount": 1 }
        ]
      },
      "voices": {
        "inheritMissing": true,
        "damage": ["voices/damage-1.wav", "voices/damage-2.wav"],
        "grabFront": ["voices/grab-front.wav"],
        "grabRear": ["voices/grab-rear.wav"],
        "death": ["voices/death.wav"]
      }
    }

Then create `manifest.json`:

    {
      "formatVersion": 1,
      "id": "author.scout",
      "name": "Scout for Tyrant Battle",
      "author": "Author",
      "version": "1.0.0",
      "description": "Adds Scout with a custom model, portrait, loadout, and action voices.",
      "categories": ["Characters", "Tyrant Battle"],
      "preview": "preview.png",
      "dependencies": [],
      "overrides": [],
      "characters": ["characters/scout.json"]
    }

The character ID must begin with the mod ID followed by `.`. This example adds a separate **Scout** entry to the Tyrant Battle wheel. It does not replace Rebecca.

`profile` chooses the existing gameplay rules and default voices. Accepted values are `Chris`, `Jill`, `Barry`, `Rebecca`, and `Wesker`. Your model can be a compatible playable RE1 EMD or a supported original PLD player model.

### Choosing male or female animations

Set `animationBank` separately for each added character:

| Value | Result |
| --- | --- |
| `"Female"` | Uses the existing female movement, dodge, weapon, and selector standby animations. |
| `"Male"` | Uses the existing male movement, dodge, weapon, and selector standby animations. |
| `"Profile"` or omitted | Uses the profile's normal animation selection. |

For example, `"profile": "Chris", "animationBank": "Female"` keeps Chris's gameplay rules and inherited voices while selecting female animations. `"profile": "Rebecca", "animationBank": "Male"` keeps Rebecca's gameplay rules with male animations. Each split-screen character keeps its own selection.

This setting does not repair an incompatible skeleton or add missing animations to an EMD. The model's own body animations and special interaction animations must still be suitable.

### Original PLD player models

You can package supported original RE3 and RE1.5 player models directly. Keep the `.PLD` file inside the ZIP and reference it from `source` or `model`; the game identifies the format and prepares the model when loading it. No separate conversion tool or generated EMD is needed. The model uses the existing gameplay animations selected by its profile and `animationBank`.

Examples include RE3 Jill's `PL00.PLD`, her S.T.A.R.S. costume `PL03.PLD`, and Elza's RE1.5 `PL04.PLD`. Keep each file in a separate folder if another model has the same filename.

Elza's original ponytail is included automatically and follows her head during gameplay animations. Keep the original PLD intact; you do not need to export the hair separately or add an attachment entry to the manifest.

For a playable replacement, use an ordinary override. For example, place the original RE3 S.T.A.R.S. model in `models/re3-stars/PL03.PLD` and add this entry to your manifest's `overrides`:

    {
      "target": "enemy/char11.emd",
      "source": "models/re3-stars/PL03.PLD",
      "mode": "all"
    }

The target remains the original game resource; only the replacement source changes. Use `models/re3-jill/PL00.PLD` instead to choose RE3 Jill's other costume.

For an added Tyrant Battle character, place Elza's original model in `models/elza/PL04.PLD`, list `characters/elza.json` in the manifest's `characters`, and create this character definition:

    {
      "id": "author.native-characters.elza",
      "name": "Elza Walker",
      "modes": ["tyrant-battle"],
      "profile": "Jill",
      "animationBank": "Female",
      "model": "models/elza/PL04.PLD",
      "loadout": {
        "equippedSlot": 0,
        "slots": [
          { "itemId": 5, "amount": 6 },
          { "itemId": 14, "amount": 24 }
        ]
      },
      "voices": { "inheritMissing": true }
    }

Use `author.native-characters` as this package's manifest ID, or change both IDs consistently. The same ZIP can contain the replacement override and the added character. Previews, descriptions, author, version, portraits, action voices, dependencies, and priority work exactly as in the other examples. Unsupported or damaged PLD models produce an error in the mod screen.

### Loadouts and portraits

Jill's profile allows up to 8 inventory slots; the other profiles allow up to 6. `equippedSlot` counts from zero, or is `-1` for no equipped weapon. Use valid item IDs and quantities from 1 to 255. In this example, item 5 is a magnum, 14 is magnum ammunition, and 68 is a green herb. See the complete [item ID reference](#item-id-reference) below when choosing a loadout.

`portrait` is optional; omitting it keeps the profile's normal portrait. Portraits and presentation previews use non-interlaced, 8-bit PNG files up to 2048×2048.

### Action voices

Use PCM WAV files for damage, front grabs, rear grabs, and death. You can list several alternatives in a bank; each character cycles through its own variants.

With `inheritMissing: true`, empty banks use the profile's original sounds. With `false`, empty banks are silent. Changing `animationBank` does not change inherited voices. In split-screen, sounds belong to the character experiencing the action.

These banks add gameplay reactions. They do not add cutscene dialogue.

## Example 3: combine replacements and a new character

One ZIP can contain both. Start with Example 1, include the Scout model, portrait, sounds, and character file from Example 2, then:

1. Keep the two `overrides` entries for Chris and Rebecca.
2. Set `characters` to `["characters/scout.json"]`.
3. Change the character ID to `author.character-costumes.scout`, matching the combined mod's ID prefix.
4. Update the manifest description and categories to explain both features.

Enabling this ZIP replaces the two playable costumes and adds Scout to Tyrant Battle. Disabling it removes the extra entry and restores the normal models.

## Example 4: HD backgrounds and foreground masks

HD room visuals use `formatVersion: 2`. They load directly from the ZIP; no additional import or conversion tool is needed.

Keep the original pack's image filenames and folder structure. For example:

    MansionHD.zip
    ├── manifest.json
    ├── preview.png
    └── hires/
        ├── bgd/
        │   └── DD17F52F.webp
        └── mask/
            └── BE528391.webp

Create this manifest:

    {
      "formatVersion": 2,
      "id": "author.mansion-hd",
      "name": "Mansion HD",
      "author": "Author",
      "version": "1.0.0",
      "description": "HD room backgrounds and matching foreground masks.",
      "categories": ["Backgrounds", "HD"],
      "preview": "preview.png",
      "dependencies": [],
      "overrides": [],
      "characters": [],
      "roomVisuals": [
        {
          "game": "re1",
          "layout": "teamx",
          "cameraSet": "original",
          "backgrounds": "hires/bgd",
          "masks": "hires/mask"
        }
      ]
    }

`backgrounds` and `masks` identify folders inside your ZIP. Place the images directly inside those folders, without additional subfolders or unrelated files. The `teamx` layout recognizes supported TeamX-compatible filenames, including `bkg_...`/`msk_...` names and original hash-based names. Do not rename images to character or room nicknames: their names identify which original resource they replace.

Room images support PNG and WebP, including mask transparency. Keep the matching masks alongside the backgrounds. Masks are the foreground parts of the picture that hide characters behind furniture, walls, and other objects. A sharp background alone cannot provide correct HD foreground coverage.

Backgrounds must be an equal integer enlargement of 320×240, such as 640×480 or 1280×960. Mask images can use a square, padded 256×256 atlas enlarged to 512×512, 1024×1024, or another integer scale. They can also preserve the exact original atlas proportions with an equal integer enlargement. Keep the existing mask layout and image sizes when repackaging a compatible pack. Images must be static and no larger than 4096 pixels on either side.

This feature supports the original camera set. Director's Cut camera additions are not included. The mod changes room images, while the game's original camera positions, collisions, and gameplay remain in place. Only rooms and cameras covered by the pack change; the others retain their normal visuals. Optionally add `"mode": "tyrant-battle"` to a `roomVisuals` entry to limit that set to Tyrant Battle; omitting it applies the set to all supported modes.

Version 2 ZIPs allow up to 8 GiB of uncompressed files; version 1 ZIPs allow 512 MiB. Both allow up to 10,000 entries and 128 MiB per file. Check the extracted size when preparing a large HD pack.

The game also limits decoded HD images to 512 MiB per room. Keep normal pack sizes when repackaging; extremely large images may need a smaller resolution.

TeamX HD, Seamless HD, and RE:Enhance assets must be packaged with their own manifest and presentation image. Preserve their image names. ASI plugins and installation files for other executables are not needed in the ZIP. Check the pack's permissions and credit its authors before distributing a repack.

The filenames above are a real background/mask pair from TeamX. For a full pack, include all of its supported background and mask images. For an existing update or patch, check whether its original instructions require a base pack and declare that dependency as described below.

If the source pack lacks a required mask, leave that camera's background outside the declared `backgrounds` folder. You can keep the unused image in a separate `preserved` folder inside the ZIP. This leaves the complete camera presentation on the game's original visuals instead of combining an HD background with an unmatched foreground.

### HD packs that build on another pack

A partial pack may explicitly inherit missing masks from a compatible base. For example, a visual update based on Seamless HD would declare the installed base mod's ID in both places:

    {
      "formatVersion": 2,
      "id": "author.hd-update",
      "name": "HD Background Update",
      "author": "Author",
      "version": "1.0.0",
      "description": "Updates selected backgrounds from the installed base pack.",
      "categories": ["Backgrounds"],
      "preview": "preview.png",
      "dependencies": ["author.seamless-hd"],
      "overrides": [],
      "characters": [],
      "roomVisuals": [
        {
          "game": "re1",
          "layout": "teamx",
          "cameraSet": "original",
          "backgrounds": "hires/bgd",
          "masks": "hires/mask",
          "inheritMissingFrom": "author.seamless-hd"
        }
      ]
    }

Use the **actual ID** from your base pack's manifest. Enable both mods and place the update above its base. The game validates inherited resources; declaring a dependency does not make unrelated backgrounds and masks compatible.

Include complete, matching camera visuals whenever possible. Without explicit inheritance, the game does not borrow a missing mask arbitrarily from another HD pack. A replacement background missing a required mask produces an error. Cameras not replaced by the update remain available from the enabled base below it, or use their original visuals when no enabled pack covers them.

You can also include `roomVisuals`, `overrides`, and `characters` in a single version 2 package.

## Item ID reference

These are all item IDs currently accepted by character mod loadouts. IDs below are **decimal**: copy the number directly into `itemId` in your JSON. The list includes weapons, ammunition, healing items, puzzle items, keys, and gunpowder.

Leave unused inventory slots out of the `slots` array. ID `0` means an empty slot in the game and is not accepted as a mod loadout item. IDs missing from this list are not available for character loadouts.

### Weapons

| ID  | Item name |
| --- | --- |
| 1   | COMBAT KNIFE |
| 2   | BERETTA |
| 3   | SHOTGUN |
| 4   | MAGNUM (DUMDUM ROUNDS) |
| 5   | MAGNUM (MAGNUM ROUNDS) |
| 6   | FLAMETHROWER |
| 7   | BAZOOKA |
| 8   | BAZOOKA (ACID) |
| 9   | BAZOOKA (FLAME) |
| 10  | ROCKET LAUNCHER |
| 113 | SIGPRO |
| 114 | NAMBU TYPE 14 CUSTOM |
| 115 | M4 ASSAULT RIFLE |
| 116 | G. LAUNCHER (EXP) |
| 119 | G. LAUNCHER (ACID) |
| 120 | G. LAUNCHER (FLAME) |
| 121 | G. LAUNCHER (FREEZE) |
| 122 | BENELLI M3 |
| 123 | STI EAGLE 6.0 |
| 124 | WESTERN CUSTOM M37 |

### Ammunition and fuel

| ID  | Item name |
| --- | --- |
| 11  | HANDGUN BULLETS |
| 12  | SHOTGUN SHELLS |
| 13  | DUMDUM ROUNDS |
| 14  | MAGNUM ROUNDS |
| 15  | FUEL |
| 16  | GRENADE ROUNDS |
| 17  | ACID ROUNDS |
| 18  | FLAME ROUNDS |
| 117 | M4 MAGAZINE |
| 118 | FREEZE ROUNDS |
| 139 | ENHANCED HANDGUN AMMO |
| 140 | ENHANCED SHOTGUN SHELLS |

### Other items

| ID  | Item name |
| --- | --- |
| 19  | EMPTY BOTTLE |
| 20  | WATER |
| 21  | UMB NO. 2 |
| 22  | UMB NO. 4 |
| 23  | UMB NO. 7 |
| 24  | UMB NO. 13 |
| 25  | YELLOW-6 |
| 26  | NP-003 |
| 27  | V-JOLT |
| 28  | BROKEN SHOTGUN |
| 29  | SQUARE CRANK |
| 30  | HEX CRANK |
| 31  | EMBLEM |
| 32  | GOLD EMBLEM |
| 33  | BLUE JEWEL |
| 34  | RED JEWEL |
| 35  | MUSIC NOTES |
| 36  | WOLF MEDAL |
| 37  | EAGLE MEDAL |
| 38  | HERBICIDE |
| 39  | BATTERY |
| 40  | MO DISK |
| 41  | WIND CREST |
| 42  | FLARE |
| 43  | SLIDES |
| 44  | MOON CREST |
| 45  | STAR CREST |
| 46  | SUN CREST |
| 47  | INK RIBBON |
| 48  | LIGHTER |
| 49  | LOCKPICK |
| 51  | SWORD KEY |
| 52  | ARMOR KEY |
| 53  | SHIELD KEY |
| 54  | HELMET KEY |
| 55  | MASTER KEY |
| 56  | CLOSET KEY |
| 57  | 002 KEY |
| 58  | 003 KEY |
| 59  | CONTROL ROOM KEY |
| 60  | POWER ROOM KEY |
| 61  | DESK KEY |
| 62  | BLANK BOOK |
| 63  | DOOM BOOK 2 |
| 64  | DOOM BOOK 1 |
| 65  | FIRST AID SPRAY |
| 66  | SERUM |
| 67  | RED HERB |
| 68  | GREEN HERB |
| 69  | BLUE HERB |
| 70  | MIXED HERBS (G+G) |
| 71  | MIXED HERBS (G+R) |
| 72  | MIXED HERBS (G+B) |
| 73  | MIXED HERBS (G+G+G) |
| 74  | MIXED HERBS (G+G+B) |
| 75  | MIXED HERBS (G+R+B) |
| 77  | COMMUNICATION RADIO |
| 125 | RELOADING MACHINE |
| 126 | GUN POWDER A |
| 127 | GUN POWDER B |
| 128 | GUN POWDER C |
| 129 | GUN POWDER AA |
| 130 | GUN POWDER BB |
| 131 | GUN POWDER AC |
| 132 | GUN POWDER BC |
| 133 | GUN POWDER CC |
| 134 | GUN POWDER AAA |
| 135 | GUN POWDER AAB |
| 136 | GUN POWDER ABB |
| 137 | GUN POWDER BBB |
| 138 | GUN POWDER CCC |

For example, this loadout equips a Benelli M3 and adds shotgun ammunition and a first aid spray:

    {
      "equippedSlot": 0,
      "slots": [
        { "itemId": 122, "amount": 7 },
        { "itemId": 12, "amount": 24 },
        { "itemId": 65, "amount": 1 }
      ]
    }

## Saves and troubleshooting

Modded saves require the content and priority they were created with. Missing packages, changed ZIP contents, or a different order can prevent a save from loading. Keep copies of the ZIP versions you use for a continuing playthrough, and start a new session when testing an updated mod.

| Problem | What to check |
| --- | --- |
| Mod does not appear | Confirm it is a ZIP in `Mods`, with `manifest.json` at the root. Restart the game. |
| Apply reports an error | Check the listed dependency, ID, definition, or missing file. |
| Another mod wins | Move your mod above the conflicting entry and apply. |
| Character is missing from the wheel | Enable the mod, apply, and start Tyrant Battle. Check the `characters` path and ID prefix. |
| A model fails or animates incorrectly | Check that the EMD or PLD is supported and suitable for that target, animation selection, and loadout. |
| A voice is silent | Check the WAV path, PCM format, and `inheritMissing` setting. |
| A background remains unchanged | Check its original filename, supported camera set, matching masks, and priority. |
| Background or foreground is misaligned | Restore matching images from the same compatible pack; do not mix arbitrary mask atlases. |

## Checking your finished mod

1. Install the ZIP, restart, and check the mod screen for errors.
2. Enable it, apply, and start a new session.
3. For characters, check the wheel, portrait, inventory, movement, aiming, firing, reloading, dodge, damage, and death sounds.
4. For backgrounds, visit several covered rooms, switch cameras, and walk behind foreground objects. Check foreground changes during room events.
5. Check split-screen with characters in the same room and in different rooms when applicable.
6. Disable the mod and verify that the normal content returns.

Only distribute models, images, and audio you have permission to distribute. Keep original authors' credits and any required notices with your package.