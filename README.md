# akzios Dalamud plugins

Plugins for Final Fantasy XIV via [Dalamud](https://github.com/goatcorp/Dalamud) / XIVLauncher.

| Plugin | What it does |
|---|---|
| **Horizon** | Your adventure, remembered: character progress, collections, a weekly planner and a Chronicle of your adventure, with goals and guides for what's next. Reads and records; never plays for you. |
| **Foresight** | Raid intelligence and learning companion: an arena radar, callouts, upcoming mechanics, death recap, and pull review. A learning tool with no gameplay automation. |
| **Prospect** | Know what you own and what it's worth: every item across your characters and retainers, priced on your data center, with retainers, market, finances, voyages and opportunities. Optional automation for the summoning bell, market buys and flips, each off until you switch it on. |
| **Relay** | Your chat, in one place: the in-game chat window in the Prism look (based on Chat 2), with tell suggestions, notifications, tabs you can split into their own windows, and a Discord tab for your messages. Imports your Chat 2 settings on first start. The Discord tab signs in with your own account's token, which Discord's terms do not allow; use it at your own risk. |

## Install

1. In game, type `/xlsettings` and open the **Experimental** tab.
2. Under **Custom Plugin Repositories**, paste this URL, tick **Enabled**, then click **+** and **Save and Close**:

   ```
   https://raw.githubusercontent.com/akzios/ffxiv-plugins/main/pluginmaster.json
   ```

3. Type `/xlplugins`, search for the plugin, and click **Install**. Updates arrive through the normal plugin installer.

## How this repository works

This repository only holds the plugin list (`pluginmaster.json`), release downloads, and images. Each plugin is built and published here automatically when a new version is released.
