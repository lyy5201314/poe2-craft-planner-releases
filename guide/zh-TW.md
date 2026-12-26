# PoE2 Craft Planner · 裝備製作規劃器

[简体中文](../README.md) · [English](en.md) · **繁體中文** · [日本語](ja.md) · [한국어](ko.md) · [Deutsch](de.md) · [Français](fr.md) · [Español](es.md) · [Português](pt-BR.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md)

[從 GitHub 下載](https://github.com/lyy5201314/poe2-craft-planner-releases/releases/latest) · [從 Gitee 下載](https://gitee.com/lyy5201314/poe2-craft-planner-releases/releases) · [回報問題](https://github.com/lyy5201314/poe2-craft-planner-releases/issues)

比較從不同基底開始製作和直接購買成品的費用。手上已有半成品時，也能估算接下來要花多少。規劃與模擬在本機執行，遊戲中的每一步由你操作。

## 安裝

從最新版附件下載檔名以 `-x64-setup.exe` 結尾的安裝程式。需要 Windows 10 或 11 x64 和 Microsoft Edge WebView2，若缺少執行階段，請依提示連線安裝。安裝程式尚無 Windows 發行者簽章，可核對同版的 `SHA256SUMS.txt`。程式會驗證更新簽章。

## 規劃第一件裝備

1. 繁體中文介面使用 GGG 國際服行情，沒有獨立的台服行情。中國大陸服請選騰訊。選「僅價格」並按「更新資料」，確認資料來源與時間。交易站可能要求登入，也能手動填入神聖石（D）價格。
2. 在遊戲中將滑鼠移到想要的裝備上，按 `Ctrl+C`，用 `Ctrl+V` 貼到「目標裝備」。也可選「載入範例」。核對基底、物品等級與詞綴階級。
3. 想比較不同起點就將「目前裝備」留空。若要接著做，請貼上手上的裝備並確認已鑲嵌的符文。
4. 想保留目標詞綴可先看「穩妥」。「最低成本」可能移除目標詞綴。按「開始計算」，核對缺少的費用與成品報價。單次花費可能高於平均值。
5. 按「製作工作台」的提示準備符文，先看失敗後果。連續使用通貨時，達到畫面列出的停止條件就停手，選擇實際結果或重新貼上裝備。

例如戒指已有五條滿意的詞綴，想補 T2 以上最大魔力，可將六條都放進目標，再將五詞綴戒指貼到「目前裝備」。先比較兩種方案失敗時怎麼補救。

## 更新與回報

「更新資料」只更新行情與詞綴。程式升級請點上方版本號，先儲存裝備文字再重新啟動。這是玩家製作的非官方工具。[回報問題](https://github.com/lyy5201314/poe2-craft-planner-releases/issues)時請附版本、區服、裝備文字和操作步驟，移除帳號與登入資訊。
