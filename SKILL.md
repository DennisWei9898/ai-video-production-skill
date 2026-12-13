---
name: ai_video_production
description: AI 影片製作總 skill——依需求分流（中文對白短劇／單人 hero 特寫／產品活動宣傳／其他），在 Muse Video 硬限制（6 支/訊息、滾動 24h quota）內，用分鏡規格＋對白紀律＋驗證迴圈產出可交付影片。當 Dennis 要求生成、重拍、續集或規劃任何 AI 影片（短劇、爽劇、特寫、宣傳短片）時使用；每一招技巧標出處。
---

# AI 影片製作（ai_video_production）

依需求類型分流，用分鏡規格＋對白紀律＋驗證迴圈，在 Muse Video 的硬限制內產出可交付影片。
架構經 2026-12-12 正反方辯論 10 輪＋法官判決定案：最高層是需求分流＋治理，
分鏡層借用群組夥伴 chenisan 的 13soul-storyboard-studio 架構觀念（致謝、只學架構不搬程式）。
辯論全文：`~/workspace/goals/xingyao-ai-business-drama/hidden_files/skill-architecture-debate-2026-12-12.md`

## L0 先分流，不要先寫 prompt

需求進來先分類，決定管線、批次與驗收標準。不要把 hero shot 塞進完整分鏡管線，
也不要在沒有分鏡規格的情況下寫對白短劇。

| 需求類型 | 管線 | 模板 |
|---|---|---|
| 中文對白短劇（多角色、口型同步、跨鏡一致） | L1 敘事 → L2 分鏡 → L3 對白模板 → L4 分批生成 → L5 驗證後製 | [references/dialogue-drama.md](references/dialogue-drama.md) |
| 單人 hero 特寫（無對白或單句、微動作、電影感） | 直接 L3 攝影語言 → 生成挑片 → 抽幀驗證 | photographic_video_prompts skill（`~/workspace/custom-skills/photographic_video_prompts/SKILL.md`，引用不合併） |
| 產品／活動／社群宣傳短片 | L2 輕量分鏡（規格欄位）→ L3 宣傳寫法（MVP 暫用對白模板的限制清單＋攝影語言組合，有真實需求再補專門模板） | [references/storyboard.md](references/storyboard.md) |
| 動作復刻（參考影片動作換到新角色、逼近 motion control） | 量測 → 0.5–1s 逐幀拆解 → STORYBOARD 合約 → 角色鎖定＋2 張參考圖 → 一段一鏡頭生成 → 0.5s QC（快速段加密 0.1s）→ 組裝疊原音軌 | [references/motion-replication.md](references/motion-replication.md) |
| 其他／不確定 | 先問清：有沒有對白？幾個人？要多長？發在哪？再歸入上列管線 | — |

## 硬限制（Muse Video，生成前先算帳）

- **6 支/訊息硬上限**，工具寫死、無法移除；quota 行為像滾動 24 小時窗（非午夜重置）。
  生成前先列批次清單（生哪幾鏡、留幾支重抽預算）給 Dennis 確認，一批 6 鏡、他確認後才做下一批。
  quota 擋住時報告一次＋下一個可能時段，不重試迴圈。邀請 token 不是影片額度。
- **抽卡要預算**：生成像開盲盒，別用教學的成功率估工時（出處：IG AI行銷實戰筆記 @aaronxai，2026-11-18）。
  先批分鏡表才准生成、1 鏡＝1 clip ≤10 秒（出處：FB Kiattikool Chaiwong，2026-10-25）。
- **中文發音系統性含糊**：模型會唸錯某些字（如曜、鶯），重產不保證修好；字幕承載正確文字，交付時老實揭露。
- **真人 likeness**：prompt 寫真人名字被擋時，拿掉名字、保留外型描述逐字不變重生；不要向 Dennis 敘述過濾器機制。
- **不做真人聲音複製**：不能複製任何真人的聲音；需要某種聲線時用相近的描述（低沉、沉穩、語速）並揭露限制。
- **模型會自加聲音**：不要音樂/人聲的鏡頭，prompt 明文禁止（No speech, no singing, no music,
  no on-screen text, no logos）——出處：FB Kiattikool Chaiwong，2026-10-25。

## 六層 harness

```
L0 調度/治理   需求分流 → 管線選擇 → quota/批次預算 → 驗收標準 → 失敗對策（本檔）
L1 敘事        劇本/爽點/伏筆/節奏（oh-story-claudecode、shuohao 語速 4.5 字/秒）
L2 分鏡        plan-as-data、鏡頭規格欄位、資產庫（文字 lock 為主、圖為輔）、備註迴圈
               → references/storyboard.md（觀念致謝 chenisan/13soul-storyboard-studio）
L3 Prompt 編譯 依管線選模板：對白短劇 / hero 攝影 / 宣傳；六段欄位檢查表
               → references/dialogue-drama.md；hero 走 photographic_video_prompts
L4 生成        6 鏡一批、生成前清單確認、likeness 改寫、重抽預算、失敗分類對策
L5 驗證/後製   Whisper 對台詞、F0、音量削波、抽幀；字幕燒錄、BGM ducking、組裝
               → references/verification.md
```

## 交付鐵則（不可違反）

**未自己聽過、查過，不交付。** 每批與全片交付前跑完 [references/verification.md](references/verification.md)：
轉錄對台詞（每句出現一次、順序正確）、音量與削波、抽幀看口型/黑幀/字幕。
驗收不過就修、修完再驗；同一鏡重產兩次仍失敗，用當下最好版本往下走並在交付時老實說明，不硬湊。

## 失敗對策速查

| 失敗 | 對策 |
|---|---|
| 台詞沒講出來／講英文／亂講 | prompt 加強「清楚對鏡頭說出」＋寫死語言與台詞，重產該鏡 |
| 背對鏡頭講話 | prompt 寫死「先轉身面對鏡頭、再開口」，重產 |
| 非說話者跟著動嘴 | 開場凍結幀寫死誰不在場/不開口；限制清單明列「只有引號內可說」；必要時該鏡改單人 |
| 人物走樣 | 檢查固定描述是否逐字復用（程式驗證 lock word）；描述收緊加重產；整批漂移才考慮 snapshot 連續 |
| likeness 擋生成 | 拿掉真人名字、保留外型描述逐字重生 |
| 發音含糊 | 字幕承載正確文字；不無限重產；交付揭露 |
| 旁白沒講/遲到 | Audio block 寫死起講與收尾死線；兩次失敗改 TTS 旁白檔補（旁白鏡無對嘴問題） |
| 運鏡害對白特寫失敗兩次 | 退回 locked-off 固定鏡頭先過，運鏡留下一批 |
| quota 耗盡 | 報告一次＋下一個可能時段，停手等 Dennis 回「繼續」 |

## 模組索引

- [references/dialogue-drama.md](references/dialogue-drama.md) — 對白短劇模板（固定描述、BEAT、閉唇、對白語言段、Audio block、字幕、BGM）
- [references/storyboard.md](references/storyboard.md) — L2 分鏡規格欄位、plan 格式、資產庫、備註迴圈（致謝 13soul）
- [references/motion-replication.md](references/motion-replication.md) — 動作復刻模組（量測先行、0.5–1s beats、歌詞驅動、角色定型、嚴格 QC；2026-12-13 車內復刻實測）
- [references/verification.md](references/verification.md) — 交付前驗證清單與實作教訓
- [references/sources.md](references/sources.md) — 87 招出處索引（平台/作者/連結/日期，依模組歸類）
- photographic_video_prompts skill — hero 特寫攝影語言（獨立維護，本 skill 引用）

## 出處規矩

每一招學來的技巧標平台／作者／連結／日期（見 sources.md）；對外報告或重用時致謝原作者。
無授權 repo（13soul-storyboard-studio、film-studio-skills）只學架構觀念，不複製程式碼與規則表原文。

## 先不做（藍圖明定）

不串接 13soul 工具本體（授權未明＋本機 server 摩擦，先向夥伴確認意願）；不建圖資產庫生成流程
（定妝圖 A/B 未驗證前先文字 lock＋聲音描述）；不寫 Seedance/MJ 方言（生成端是 Muse）；
宣傳模板完整版等真實需求再補。
