# 蹦蹦小兔 Sky Bunny

一款適合全年齡的一指操作跑酷小遊戲原型（Flappy Bird 風格）。
A family-friendly, one-tap endless runner prototype.

## 第 2 版更新 Round 2
- **角色選擇**：開始畫面可以選 4 個角色：小白兔（平衡穩定）、小黃雞（輕飄飄）、小企鵝（跳得高、下墜快）、小貓咪（敏捷有力）。選擇會存起來，遊戲結束畫面有「更換角色」按鈕。
- **更刺激**：前 5 分維持簡單；之後速度上升得比較快。8 分以後會出現上下移動的柱子（柱子上有上下箭頭提示）。
- **星星**：空隙中偶爾會出現星星，吃到 +3 分。
- **好險！**：貼著柱子邊緣驚險通過會顯示「好險！ +1」。
- **通過與吃星星**時會有彩色粒子爆發。
- **撞到時**：畫面震動 + 白色閃光，撞擊音效更有力。
- **天空變化**：分數越高，天空從白天 → 夕陽 → 夜晚（月亮、星星）。

## 玩法 How to play
- 點擊 / 觸控 / 滑鼠左鍵 / 空白鍵：讓小兔往上跳一下。
- 穿過綠色花草柱之間的空隙就得 1 分；分數越高，速度越快、空隙越小。
- 撞到柱子或掉到地面就「遊戲結束」，點擊「再玩一次」重新開始。
- 最高分會存在瀏覽器的 localStorage（`skybunny_best`）。
- 右上角的喇叭按鈕（或按 M 鍵）可以開關音效。

## 檔案 Files
- `index.html`：完整遊戲，單一檔案，內嵌 JS/CSS、HTML5 Canvas，沒有外部資源或 CDN。
- `screenshots-preview/`：開始畫面、遊戲中、遊戲結束的截圖。

直接用瀏覽器打開 `index.html` 就能玩（手機或電腦都可以）。
畫面以直式 9:16 遊戲區為基準，置中並貼齊頂端；比較長的手機或橫向桌機視窗，多出來的空間會用相同的天空與地面補滿。

## 之後包成 iOS / Android App（Capacitor）— 只是筆記，尚未安裝
1. 在專案資料夾執行 `npm init -y`，再 `npm i @capacitor/core @capacitor/cli`。
2. `npx cap init "Sky Bunny" com.example.skybunny --web-dir .`
   （或把 `index.html` 放到 `www/`，並設定 `web-dir: "www"`）。
3. Android：`npm i @capacitor/android` → `npx cap add android` → `npx cap sync` → `npx cap open android`（需要 Android Studio）。
4. iOS：`npm i @capacitor/ios` → `npx cap add ios` → `npx cap sync` → `npx cap open ios`（需要 Mac 與 Xcode）。
5. 建議事項：
   - 加入 App 圖示與啟動畫面（`@capacitor/assets`）。
   - 音效用的是 WebAudio，要在使用者第一次點擊後才會啟動，目前已經這樣處理。
   - localStorage 在 WebView 裡也能用；如果要跨裝置保存紀錄，再考慮雲端存檔。
   - 上架：Google Play 開發者帳號一次性 25 美元；Apple Developer Program 每年 99 美元。
     Google Play 新的個人帳號正式上架前，需要至少 12 位測試者連續測試 14 天。
   - 內容全年齡，可以申報為適合所有年齡；如果不收集資料，隱私權政策的說明也比較簡單。

## 測試用除錯接口 Debug hook
`window.__skyBunny()` 會回傳目前狀態（state / score / best / 小兔位置 / 柱子位置），只給自動化測試用，遊戲本身不會用到。

## Round 3（技能、造型小屋、雙人模式）
全部都是選配功能，主選單可以開關，關掉就是原本的經典玩法。所有圖形用 canvas 程式碼繪製、音效用 WebAudio 合成，沒有使用任何外部素材。
- **技能模式**（選單按鈕，預設開）：過柱子、吃星星、「好險」會充能，滿了點右下角圓形技能鈕（電腦：↓ / S / Shift）。
  小白兔＝無敵 3 秒；小黃雞＝慢動作 4 秒；小企鵝＝衝刺並粉碎下一根柱子；小貓咪＝充滿後自動復活一次（每局一次，需要的能量較少）。
- **造型小屋**：吃到的星星會累積（`skybunny_wallet`），可買 8 種造型（帽子／眼鏡／頸飾），每隻角色各自穿戴。購買與穿戴存在 `skybunny_owned`、`skybunny_equip`。
- **雙人模式**：同一個螢幕。點左半邊＝玩家1、右半邊＝玩家2（電腦：A / L；技能 S / K，手機點各自角落的技能鈕）。先撞到的人出局，另一人繼續；結算畫面顯示冠軍與雙方分數。
- 新增的儲存鍵：`skybunny_char2`、`skybunny_skill`、`skybunny_mode`、`skybunny_wallet`、`skybunny_owned`、`skybunny_equip`；原本的 `skybunny_best`／`skybunny_char`／`skybunny_sound` 沒動。
- 備份：`../sky-runner-src/index.round2.html`；建置用碎片：`../r3-build/`。

## Round 4（玩家名字、線上排行榜）— 尚未發布
- **名字**：第一次開啟會跳出「歡迎！取個名字吧」，最多 12 個字，留空就是「匿名」。之後可在主選單下方的「名字：xxx ✎」修改。輸入框是疊在 canvas 上的 HTML `<input>`，手機才叫得出鍵盤。
  名字會先整理：去頭尾空白、拿掉控制字元和網址、表情符號超過 2 個就全部拿掉，再檢查不雅字詞清單（繁中／簡中／英文，不分大小寫的部分比對）。被擋下時顯示「這個名字不能使用，換一個吧」。存在 `skybunny_name`。
- **線上排行榜（Supabase）**：設定在 `index.html` 第 26 行的 `LB_URL` 和 `LB_KEY`。還是預留字、或連線失敗時，排行榜會顯示「排行榜暫時無法連線」，遊戲其他部分照常運作。資料表結構在 `../sky-runner-src/leaderboard.sql`。
  - 讀取前 20 名：`GET /rest/v1/scores?...order=score.desc,created_at.asc&limit=20`
  - 上傳：`POST /rest/v1/rpc/submit_score`，內容 `{p_name, p_score, p_character}`（character 為 rabbit / chick / penguin / cat）
- **上傳規則**：只上傳單人模式、分數 ≥ 1、而且比這台裝置之前上傳過的最高分（`skybunny_lb_best`）還高的成績，每局最多一次。成功顯示「已上傳到排行榜！」，失敗顯示「排行榜暫時無法連線」，下一局可以再試。雙人模式不上傳。
- **排行榜畫面「🏆 排行榜」**：可以從主選單和結算畫面（單人、雙人都可以）進入。列出名次、角色小圖示、名字、分數，和自己同名的列會用黃色標示。另有載入中、重新整理、返回（Esc 也可以）。名字是用 canvas 畫出來的，不會被當成 HTML 執行。
- **結算畫面**：如果自己的名字在前 20 名內，會顯示「目前第 N 名」。
- 備份：`../sky-runner-src/index.round3.html`；測試用的模擬伺服器和腳本：`../r4-build/`。
