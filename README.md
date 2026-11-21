# ToA Pathwatch

![ToA Pathwatch](icon.png)

**Author: Corndwell**

ToA Pathwatch is a movable reference panel for Tombs of Amascut. It shows the
current boss's selected invocations, active path-levelling invocations, and the
effects of the current path level. Hover over an invocation to read what it does.

## Contents

- [Install and enable](#install-and-enable)
- [Before each raid](#before-each-raid)
- [Using the panel](#using-the-panel)
- [Understanding path levels](#understanding-path-levels)
- [Settings](#settings)
- [Troubleshooting](#troubleshooting)
- [Help and feedback](#help-and-feedback)

## Install and enable

1. Open RuneLite's **Configuration** panel and choose **Plugin Hub**.
2. Search for **ToA Pathwatch** and install it.
3. Enable **ToA Pathwatch** in your plugin list.
4. Open its settings using the cog beside the plugin's name.

## Before each raid

The plugin needs to see **your current party's Invocations tab in the raid lobby**
before you enter. This applies to solo players, party leaders, and party members.

1. Join or create your party and choose your invocations or load your preset.
2. Open your party's **Invocations** tab.
3. Check the Pathwatch panel says **Captured … invocations. Raid level: …** and
   that the count and raid level match your party screen.
4. If you change invocations or load a different preset, wait for that confirmation
   to update before entering. Reopen the tab if you made changes while it was closed.
5. Enter the raid. The captured selection is used for that raid.

Repeat these steps for each new raid or after changing parties. Presets are read
from the party's selected invocations; there is no separate preset file to import.
If you enable Pathwatch while the tab is already open, close and reopen it.

## Using the panel

The reference appears in the rooms for **Kephri, Zebak, Akkha, Ba-Ba, and the
Wardens**. Puzzle-room display is optional. The lobby capture confirmation appears
while your party screen is open.

### Move and size the panel

Hold **Alt** and drag the panel to your preferred position, such as below the boss
health display. It does not attach automatically to a health bar. Change **Panel
width** in the plugin settings to adjust its width; its height fits the contents.

### Read the invocation list

By default, **Active invocations** lists the current boss's selected invocations
and any selected path-levelling invocations. Enable **Other raid invocations** to
include general raid-wide selections as well.

Hover over a displayed invocation to read its effect description. Enable
**Invocation raid points** to show its contribution to raid level beside its name.

- **None relevant enabled.** means a selection was captured, but no enabled
  invocations match the current display filters. A raid with no invocations is supported.
- **Not captured.** means the plugin does not have a confirmed selection for this
  raid. It does not mean that the raid has no invocations.

Turn off **Show invocations** if you only want the boss/path heading and path
effects. This does not stop capture or hide the lobby capture confirmation.

### Read path effects

The heading shows the boss and its current path level, for example **Akkha - Path
2**. Below it, **Path effects** explains the additional mechanics for that level.
The optional HP/damage line shows the increase from path level only.

The path level is read independently of invocation capture and continues to work
when the native ToA HUD is hidden. During room transitions, **Path ?** and
**Waiting for path level.** can appear until the current path is available.

Wardens display their selected invocations and **No separate Warden path level.**
They do not have an independent path level in this panel. Inherited phantom effects
are not listed.

## Understanding path levels

Path level and overall raid level are different. The following values are the
**path-only HP/damage increases** shown by this plugin, not the total scaling from
raid level, team size, or other effects.

| Path level | Path HP/damage increase | Mechanic reference |
| --- | --- | --- |
| 0 | 0% | No level-2/4 upgrades |
| 1 | 8% | No level-2/4 upgrades |
| 2 | 13% | First mechanic upgrades |
| 3 | 18% | Same mechanic tier as level 2 |
| 4 | 23% | Second mechanic upgrades |
| 5 | 28% | Same mechanic tier as level 4 |
| 6 | 33% | Same mechanic tier as level 4 |

The panel is a reference for the selected invocations and path-level effects.
It does not count attacks, time upcoming mechanics, or provide prayer or tile
instructions.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Show invocations** | On | Shows the active invocation section. The boss/path heading and path effects remain when it is off. |
| **Invocation hover descriptions** | On | Shows effect descriptions when hovering over a displayed invocation. |
| **Other raid invocations** | Off | Includes general raid-wide invocations alongside current-boss and path selections. |
| **Show in puzzle rooms** | Off | Also displays the path reference in each path's puzzle room. |
| **Show path stat increase** | On | Displays the additional HP/damage percentage from path level. |
| **Invocation raid points** | Off | Adds each invocation's raid-level contribution beside its name. |
| **Panel width** | 260 | Sets the panel width, from 180 to 450 pixels. |
| **Main panel opacity (%)** | -1 | Uses RuneLite's existing background opacity at -1. Choose 0–100 to override it for this panel. |
| **Hover popup opacity (%)** | 100 | Sets the invocation tooltip background opacity, from 0 to 100. |

For opacity, **0 is transparent** and **100 is solid**. The main panel and hover
popup can be adjusted independently, and changes take effect immediately. Both
use RuneLite's overlay background colour; text remains fully visible.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| **Not captured** in a boss room | Open your own party's Invocations tab and confirm the capture before entering your next raid. Enabling the plugin mid-raid cannot recover a missed lobby capture. |
| Capture does not update after loading a preset | Reopen your current party's Invocations tab and wait for **Captured …** with the correct count and raid level before entering. |
| **Waiting for the party's updated selection** | Allow the party screen to finish updating. If the message remains, close and reopen the Invocations tab. |
| **Party changed** | Reopen the new party's Invocations tab to capture its selection. |
| Invocations disappear after logging out, hopping, or toggling the plugin | These actions clear the capture. Capture the selection again in the lobby before the next raid. |
| No panel is visible | Check that the plugin is enabled and you are in a supported boss room. For puzzle rooms, enable **Show in puzzle rooms**. In the lobby, open your party screen. |
| Some invocations are missing from the list | Only the current boss and path invocations are shown by default. Enable **Other raid invocations** for general selections. Other bosses' invocations are not listed in the current room. |
| Hover descriptions do not appear | Enable both **Show invocations** and **Invocation hover descriptions**, then hover over a displayed invocation row. Close any open right-click menu. |
| Hover descriptions are hard to read | Set **Hover popup opacity (%)** to **100** for a solid background. |
| **Path ?** remains visible | Wait for the room transition to finish. If it persists, include the boss, displayed game path level, and a screenshot in a bug report. |

## Help and feedback

Report a problem or request a feature in the
[ToA Pathwatch issue tracker](https://github.com/Cornwall92/toa-pathwatch/issues).
For capture problems, include whether you were the leader or a party member, the
lobby capture message, and whether you had changed presets or re-enabled the plugin.
For display problems, include the room, relevant settings, and a screenshot.
