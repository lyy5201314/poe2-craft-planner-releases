# PoE2 Craft Planner · Windows quick start

[简体中文](../README.md) · **English** · [繁體中文](zh-TW.md) · [日本語](ja.md) · [한국어](ko.md) · [Deutsch](de.md) · [Français](fr.md) · [Español](es.md) · [Português](pt-BR.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md)

[Download on GitHub](https://github.com/lyy5201314/poe2-craft-planner-releases/releases/latest) · [Download on Gitee](https://gitee.com/lyy5201314/poe2-craft-planner-releases/releases) · [Report a problem](https://github.com/lyy5201314/poe2-craft-planner-releases/issues)

Compare the cost of crafting an item with the price of buying it. If you already own a work in progress, the planner can estimate what it will cost to finish. Calculations run locally. You perform each craft in the game.

## Install

Under **Assets**, download the file ending in `-x64-setup.exe`. Skip the source archives. Windows 10 or 11 x64 and Microsoft Edge WebView2 are required. If prompted, install WebView2 online. The installer has no Windows publisher signature. Check it against `SHA256SUMS.txt` from the same release. The app verifies update signatures.

## Plan a craft

1. Choose **GGG** for the global market or **Tencent** for mainland China. Select **Prices only** and **Update data**. Check the price source and timestamp. Trade searches may require a login on the trade site. You can also enter prices manually in Divine Orbs (D).
2. Hover over the desired item in game and press `Ctrl+C`. Paste with `Ctrl+V` into **Target item** or choose **Load example**. Check the base, item level, tiers and special modifiers.
3. Leave **Current item** empty to compare starting bases. To continue an existing craft, paste the item you own here and check its socketed runes.
4. Choose **Safe** to prioritize keeping target modifiers. **Lowest cost** can risk losing them. Select **Calculate**. Compare the estimated remaining cost with verified listings and check for missing costs. The average is not a spending limit.
5. Check the rune list and failure outcomes in **Workbench**. Repeat an action only until a listed stop condition occurs. Select the actual outcome or paste the item again before proceeding.

**Try it with a ring.** Set five modifiers you want to keep plus T2 or better maximum Mana as the target. Paste your five-mod ring as the current item. Compare how the two strategies recover from a miss before spending currency.

## Updates and feedback

**Update data** refreshes prices and item data. For an app update, click the version number, save your item text and restart after installation. Before upgrading from V2 to 1.0.1-V3, also copy any manual currency prices. V3 saves new overrides separately for China and Global. This is an unofficial community tool. If an estimate or a step looks wrong, [open an issue](https://github.com/lyy5201314/poe2-craft-planner-releases/issues) with the app version, realm, item text and steps. Remove account details and never include login credentials.
