# Richard Pickleball 2026｜個人互動訓練系統與 2 小時 Drill 訓練單

基於 YouTube 頻道 `@richard_pickleball` 近一年（`2026-01-02` 至 `2026-12-26`）全部 44 條長片教學影片之英文字幕蒸餾而成，針對 **Continental 握拍 × 單雙反併用 × Open Play 無固定拍檔 × Transition & NVZ** 設計。

## 線上網址（GitHub Pages）

- **2 小時球場邊 Drill 訓練單（v2）**：https://hcl-fcms.github.io/richard-pickleball-2026-hub/drills.html
- **完整技術知識庫與 6 週過關系統**：https://hcl-fcms.github.io/richard-pickleball-2026-hub/

> 個人復盤、勾選清單、堂次歷史、計數與備份狀態全部只儲存於各自瀏覽器 `localStorage`（不會上傳至伺服器），支援經格式校驗的「匯出／匯入 JSON 備份」。

## 5 套訓練單架構（`drills.html` v2）
每套課表統一為 **110 分鐘實打（首節皆含 3 分鐘動態身體熱身與護膝啟動）＋ 10 分鐘換位執波緩衝＝總訂場 120 分鐘**：
1. **Plan 1（主攻）｜Reset & Drop 專項突破**：T1/T2 區域紀律、2H Shovel Push 兩步法、線性 Drop 唯三落點、半場 4–7、選項 B（Short Hop 優先，次選左邊反手 Cross Dink）、全場 7–11。
2. **Plan 2｜NVZ 軟球控制與 Dinking**：`#08`/`#19` 骨幹，中段插入 12 分鐘站立快手減輕連續屈膝負荷，含 Bump、退線鬆腕 Slice、Short Hop 與 6 吋 Pivot。
3. **Plan 3｜反擊 Bangers、擋球與 Continental 快手**：Two-to-One 輕觸滑開、正手 Set-Move-Hit、1H 肘伸插後場、離網一步 2H Tip-Down、高快球放界與身後球急救。
4. **Plan 4｜單一主武器進攻專場（4 選 1 深練）**：嚴守「一堂只裝 1 件武器」，可切換 2H Roll/Drop、少吃球起速、第 4 拍壓制（Chariot/BH Slap）或純腕 Flick＋1H Roll 三點，主武器獨佔 40 分鐘。
5. **Plan 5｜Open Play 無固定拍檔實戰整合**：Firefight 無球塞中、右邊反針對＋同側 Lob、Poach 紀律、Modern PB 切換與輪換拍檔 7–11。

## 主要互動功能（v2 升級）
- **4 種獨立模式**：`4 人包場` / `2 人對練` / `1 人練牆` / `Open Play`。
- **4 類對應門檻**：比率計數（含 `+1 / -1` 修正鍵）、逐局／逐組勾選、單項檢核、錄影自檢三態。
- **鎖屏抗漂移計時器＋Screen Wake Lock**：改用結束時間戳（`endAt`）重算，支援 `visibilitychange` 返回同步。
- **iOS 單例音訊解鎖＋測試提示音按鈕**。
- **堂次分帳與歷史趨勢**：「開始新一堂（歸檔本堂）」避免數據疊加失真，可查閱過往最多 50 堂紀錄。
- **嚴格 JSON 備份結構校驗**、**完整無障礙分頁鍵盤操作（`ArrowLeft`/`ArrowRight`/`Home`/`End`）**、**戶外亮色／大字體模式**與**點擊後才載入之 `youtube-nocookie.com` 示範抽屜**。

## 聲明與限制
- 所有影片版權歸 `@richard_pickleball`（Richard Livornese Jr.）及客席講者所有；本頁僅作個人學習與訓練索引。
- 課表內之時間分配、組數、球數及計分規則為依原片原則編排之實戰建議，非原片逐字指定。
- 時間碼對照自動產生英文字幕（ASR）核對；部分動作角度與兩處原片截斷（`#03 [02:46]`、`#42 [09:06]`）請回看原片畫面。
- Serve & Return、Lob 防守／Overhead、Stacking／Switching 及完整熱身流程未涵蓋於 2026 年長片內。
