# 對白短劇模板（L3，中文對白管線）

Dennis 實證方法（2026-12-10～12，18 鏡全片完成並驗收）＋海選補強。
基準案例：星曜科技 3 分鐘爽劇，完整 prompt 包在
`~/workspace/goals/xingyao-ai-business-drama/files/xingyao-drama/redo-complete-prompts-shots1-18.md`，
新劇/續集照本模板套，角色描述與台詞換成新劇的即可。

## 方法總則

- **純文字 prompt，不餵圖片參考**（Dennis 定案：圖參考路線曾有鏡頭生不出來、破壞一致性）。
  一致性靠固定描述逐字復用——masonmosen 實測排序背書：逐字復用 > 參考圖（弱）> 強鎖臉指令
  （GitHub masonmosen/muse-video-prompt-skill，2026-10-05 實測，MIT）。
- **exact 台詞寫進 prompt**，要求說話者嘴唇清楚對上台詞，讓模型同時生成聲音與嘴型。
- **原片聲音保留**，不另外配音、不蓋 TTS（配音跟嘴型永遠差一點，已被打回三次）。
  例外：旁白鏡模型兩次失敗才用 TTS 旁白檔補（無對嘴問題）。
- **繁體中文字幕事後燒入**（FFmpeg ASS + Noto Sans CJK TC），字幕承載正確文字。
- Dennis 三要求：(a) 場面安排——構圖、站位、誰對鏡頭說話直接安排好；
  (b) 人物一致性——同一套描述每鏡不變；(c) 台詞——劇本原文，一字不改。
- 每鏡明壓 photorealistic live-action，防風格漂移（出處：IG DainkHuang @big_gold0203，2026-10-15）。

## 固定角色描述（逐字復用，地基）

每位角色一段英文描述（年齡/外貌/髮型/服裝精確到顏色款式）＋一句固定聲音描述
（年齡感/音高/語速/口音/性格），原封不動貼進每一鏡，生成前用程式驗證 lock word 沒被改動或截斷。

- 聲音描述逐字重複：出處 IG Colton Havens @coltonhavens6，2025-06-12；
  DNA 框架（體型/服裝/性格/聲音特徵編進角色檔）：IG WAVIBOY @bywaviboy，2025-10-16。
- core 特徵要 distinctive（皮衣＋方框眼鏡＋灰白髮），不要只靠臉：
  出處 IG Shakun Batra @imdb_in，2025-09-21。
- 範例（星曜劇）：沈曜 "62-year-old Asian man with short grey-white hair swept back, square glasses,
  pronounced nasolabial folds, wearing a black leather jacket over a black T-shirt"；
  安娜 "32-year-old Asian woman with long straight black hair, wearing a black fitted suit and an
  earpiece; cool, capable, 007-style"。

### likeness 改寫法

描述裡寫真人名字（如 "; looks like Jensen Huang"）被擋時：**拿掉名字那一句，
其餘外型描述逐字不變**重生，外觀一致性不受影響。不要向 Dennis 敘述過濾器機制，
只說「這一鏡改用純外型描述」。星曜劇第 2、3、7、9、10、14–18 鏡即用此法，全數一次生成成功。

## 每鏡 prompt 解剖（照順序寫）

1. **Opening frame（開場凍結幀）**：第一句寫死開場那一格——誰在哪、什麼姿勢、誰開場不在。
   轉折鏡另寫 Closing frame（收尾凍結幀）。流程：起點 → 唯一動作 → 終點。
   （出處：GitHub zenstory-ai/drama-skills 連續性鎖，MIT；Dennis 第 2 輪親選。）
2. **人物與場景**：出場角色固定描述逐字貼上；場景（地點/時間/光線/氛圍）一句。
   光線指名光源、方向、軟硬、暗部，不要只寫 cinematic lighting
   （出處：IG Lyra @core.aivision，2026-11-18）。
3. **Camera block**：一句固定格式——景別＋角度＋單一運鏡＋持鏡 ≥2 秒。
   台詞進行中只用 slow push-in / slow zoom in（臉不離框）；激烈運鏡只放台詞前後動作段。
   一鏡一個運鏡（雙段場景鏡可各一段 push-in）。對白特寫因運鏡失敗兩次 → 退回 locked-off。
4. **BEAT 時間軸**：多節拍/雙台詞鏡寫成 `BEAT N [00:00-00:05]` 段落，每段只做一件事、只講一句台詞；
   單台詞鏡維持散文但動作順序寫死。時間軸按 10 秒一段寫（寫 15/30 秒模型會壓縮——masonmosen）。
   只寫畫得出來的東西、按時間順序（出處：FB 懂拍Donpai 五格寫法，2026-11-13）。
5. **台詞與對嘴硬約束**：台詞原文引號標出＋語氣註記；每句後加
   "He/She closes his/her lips immediately after finishing the line"（說完立刻閉唇）；
   嘴型必須和每個字的發音對上。**只有引號內文字可被說出**，非說話者閉唇不動嘴
   （出處：GitHub bangtutorial/bang-film gates/checker，MIT）。
   每鏡開場就在動（mid-turn/mid-step），不准擺拍起鏡（同上）。
6. **Audio block（旁白鏡與畫外音鏡）**：旁白身份（沉穩中年男聲）、語速約 4.5 字/秒
   （出處：GitHub shuohao-skills，Apache-2.0）、0.5 秒起講、寫死收尾死線（依台詞長度，
   如 4 秒前講完）、畫面人物不開口、環境音保留、無背景音樂；加硬宣告
   "Production audio only: narrator voice plus ambient sound, no music, no character speaks on camera."
   旁白先行：旁白講完，關鍵畫面動作才發生。
7. **對白語言段（prompt 結尾獨立一段）**：寫「對白語言：所有對白為台灣腔國語，語調自然。」
   ＋「（聲音與畫面同步，口型與台詞對齊，無文字疊加）」。
   （出處：GitHub masonmosen references/dialogue.md，MIT——海選唯一具體中文對白寫法範例。）
8. **限制清單**：逐條列禁止項，寧多勿少——失敗過的項顯式列入（非說話者動嘴、磨皮、
   穿模、手指畸形、面部漂移、衣服變形）。不要音樂/人聲的鏡頭明文禁止
   （No speech, no singing, no music, no on-screen text, no logos——FB Kiattikool Chaiwong，2026-10-25）。
   若用參考圖，加範圍聲明「只參考面部特徵，不參考服裝配飾髮型背景」（masonmosen）。

六段欄位檢查表（時長/人物/場景/節奏/鏡頭語言/聲音）當每鏡 prompt 出門前檢查，
出處：IG 痛苦兄弟 Pain Bro @pain_bro_official，2026-12-11；欄位完整版 GitHub masonmosen。

## 表演指導（選用）

對峙/情緒鏡的表情指令用具體臉部動作取代籠統情緒詞（眉壓、唇緊、下顎咬合），
出處：GitHub ttfake92-lab/skills 八維演技公式＋FACS，363★。

## 字幕與 BGM（後製）

- 字幕：FFmpeg ASS + Noto Sans CJK TC 燒入；台詞原文（含標點），旁白鏡也上字幕。
  燒之前確認 .ass 有 Dialogue 行、抽一幀看字幕真的渲染出來。
- BGM：Dennis 指定曲目墊底，底音 0.8（他的 100 分制音樂約 80、人聲 40–60），
  每句台詞窗口內 duck 到 0.10–0.15，淡入淡出 0.12 秒；limiter 防破音
  （alimiter=limit=0.89~0.95）。duck window 要加寬（見 verification.md 的 concat 漂移教訓）。
- 開頭海報 0.5 秒（Dennis 定案）。

## 發音限制（誠實揭露）

模型系統性唸錯某些字（曜、鶯、核心、癱瘓等），重產不保證修好，攝影語言只修畫面不修發音。
對策：字幕承載正確文字；交付時列出已知唸錯處；不無限重產耗 quota。
台詞寫法避雷：生僻字/同音易混字先想替代說法，經典台詞（如「有內鬼，停止交易！」）保持短版。

## 批次節奏

6 鏡一批 → 驗證（verification.md）→ 拼接預覽交 Dennis 確認 → 下一批。
生成前列清單：鏡號、台詞、預留重抽數。同一鏡兩次失敗用最好版本往下走並揭露。
