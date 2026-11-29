# PS1《陸行鳥不可思議迷宮2》繁體／簡體中文漢化補丁 (v1.0)

> **⚠️ 免費分享與版權聲明 (Disclaimer)**
> * 本漢化補丁由 **kaqhahk** 基於個人興趣免費製作與公開分享，**嚴禁任何形式的商業販售、轉賣、捆綁盈利或上傳至付費下載站**。
> * 遊戲原始程式、美術與音樂版權均歸原開發商 **Square（現 Square Enix）** 所有。
> * 本儲存庫（Repository）**僅提供 `.xdelta` 差異補丁檔與說明文件，絕不包含任何受版權保護的遊戲本體 ROM／ISO 檔案**。

---

## 📖 專案簡介

《チョコボの不思議なダンジョン2》（Chocobo's Mysterious Dungeon 2，台灣舊譯《陸行鳥大冒險2》）是 Square 於 1998 年在 PlayStation 1 平台推出的經典不可思議迷宮 RPG。

本專案實現了遊戲全文本 100% 繁體／簡體中文化，並針對 PS1 原始字庫容量與主程式動態組句進行底層修改，提供穩定流暢的中文遊玩體驗。

### ✨ 漢化規格總覽

| 項目 | 說明 |
| :--- | :--- |
| **對應版本** | 日版 `SLPS-01771` (`Chocobo no Fushigi na Dungeon 2 (Japan, Asia)`) |
| **提供版本** | 繁體中文版（`繁體化：kaqhahk`）／ 簡體中文版（`简体化：kaqhahk`） |
| **文本完成度** | **100%**（主線劇情、村莊事件、同伴與召喚獸對話、道具／技能說明、怪物圖鑑、系統介面） |
| **字庫與美術** | 動態字格快取（12×12 點陣字體）＋ 繁／簡雙版本大標題 Logo 重繪 |
| **系統語序優化** | 修正主程式寫死日文助詞與接尾片語（未識別道具鑑定、拾取入包、戰鬥受擊與狀態異常） |
| **補丁格式** | `.xdelta`（由 `xdelta3` 產出並通過雙向位元還原驗證） |

---

## 🛠️ 使用方式（Patching Guide）

### 第一步：準備並驗證原版日文映像
請自行從原版光碟轉儲映像檔，並確認 `.bin` 檔案的雜湊值（Hash）與下表完全一致：

| 檔案項目 | 預期數值 |
| :--- | :--- |
| **原版 `.bin` 大小** | `445,203,024` Bytes |
| **原版 `.bin` SHA-1** | `ed8015e74d800ded9ce9115eb56c42f2509d322f` |

### 第二步：套用 `.xdelta` 差異補丁
1. 至右側 **[Releases](../../releases)** 頁面免費下載你需要的補丁壓縮包（繁體中文版或簡體中文版）。
2. 開啟 [Delta Patcher](https://github.com) 或 `xdelta UI`：
   * **Original file（原始檔）：** 選擇原版日文 `.bin` 檔。
   * **XDelta patch（補丁檔）：** 選擇下載的 `.xdelta` 檔案。
   * **Output file（輸出檔）：** 儲存為新的 `.bin` 檔，並搭配壓縮包內附的 `.cue` 檔使用。

### 第三步：模擬器設定與遊玩提醒
* **推薦模擬器：** [DuckStation](https://duckstation.org)（載入生成的 `.cue` 檔）。
* **⚠️ 嚴格冷開機（Cold Boot）：** 首次啟動漢化版時，**請務必從頭開機進入標題畫面，切勿直接載入舊日文版留下的「即時存檔（Save State）」**，否則舊版 RAM 字庫快取會導致文字亂碼。
* **記憶卡相容性：** 遊戲內的正常記憶卡存檔（`.mcd`）可與原版完全互通，直接從中文標題畫面選擇「繼續冒險 / 继续冒险」即可。

---

## 📸 實機畫面預覽 (Screenshots)

<img width="800" height="609" alt="チョコボの不思議なダンジョン２ (Disc 1) 2026-11-29-10-52-26" src="https://github.com/user-attachments/assets/6d1865bf-6d61-4e49-b02c-f31fca7a7a0a" />
<img width="800" height="609" alt="チョコボの不思議なダンジョン２ (Disc 1) 2026-11-29-11-04-01" src="https://github.com/user-attachments/assets/c39bcfdb-61bb-47fc-aaae-87ce6c701d73" />
<img width="800" height="609" alt="チョコボの不思議なダンジョン２ (Disc 1) 2026-11-29-10-52-35" src="https://github.com/user-attachments/assets/4c3d26dc-c279-44ec-84bc-0d4bf405e4ac" />
<img width="800" height="609" alt="チョコボの不思議なダンジョン２ (Disc 1) 2026-11-29-10-53-31" src="https://github.com/user-attachments/assets/60271a5b-c9cf-4f0b-8280-af61152c0b04" />
<img width="800" height="609" alt="チョコボの不思議なダンジョン２ (Disc 1) 2026-11-29-10-53-16" src="https://github.com/user-attachments/assets/9f9a8d6b-c54b-46b5-bcb0-861445644bfd" />
<img width="800" height="609" alt="チョコボの不思議なダンジョン２ (Disc 1) 2026-11-29-10-53-08" src="https://github.com/user-attachments/assets/a097a739-9061-4716-9f57-b1b5fa039dd4" />


---

## 📋 已知事項與問題回報 (Known Issues & Feedback)

* **已知事項：**
  * 目前為 v1.0 全文本初版，全篇主線與系統均已通過自動化完整性與位元重現驗證，但部分中後期支線與召喚獸台詞尚未逐句人工潤飾。
  * 極少數寫死在系統圖層的標記字（如商店買賣價格旁的「売」字）暫時保留原樣，不影響理解與遊玩。
* **回報錯誤：**
  * 若在遊玩途中發現錯別字、對話破框或語意不順之處，歡迎至 **[Issues](../../issues)** 開單並附上**遊戲畫面截圖**，將於後續版本統一修正。

---

## 🙏 致謝與製作資訊

* **漢化製作與美術調整：** kaqhahk
* **特別感謝：** 感謝所有支持《陸行鳥不可思議迷宮2》與懷舊遊戲玩家。
