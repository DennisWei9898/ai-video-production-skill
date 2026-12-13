# Motion Replication（動作復刻）— 用 Muse 逼近 motion control

目標：參考影片動作復刻到新角色。誠實邊界：Muse Video 無真尾幀/motion 鎖定
（Kling Motion Control、Wan Animate 才有），本模組用 harness 紀律把漂移壓到最低，
對齊是逼近不是保證。2026-12-13 海巡定版，技巧標出處。

## 八項 harness 升級
1. 量測先行：每段先 ffprobe（時長/幀率）＋volumedetect 找節拍＋10% 網格讀構圖座標，
   寫進分鏡規格才准寫 prompt（Threads @aioffice_cn 2026-12-11）
2. 證據合約：生成前先寫 frame 合約＋時間軸 STORYBOARD（逐鏡切點、構圖、動作），
   不准憑感覺（Pluviobyte/rnskill rn-motion-replica）
3. beats 物理動作鏈：眼先動→頭跟上→頭髮最後；只寫物理事實不寫形容詞
   （@Kainative 3500 字 prompt 拆解，X）
4. 首幀優先＋snapshot 接龍：上一段尾幀當下一段首幀（masonmosen/muse-video-prompt-skill 785★ MIT）
5. 參考圖逐張指派分工（首幀/構圖/角色特寫/尾幀），上限 4 張（HiAPI @指派語法）
6. 路由與不處理清單寫死、缺輸入先追問（meitu video-motion-transfer）
7. QC 閘門：抽幀對照原片同秒數（眼神/嘴型/角度/構圖），過關才接下一段
8. 誠實邊界寫明：無真鎖定，快速表情段必須加密取樣

## 取樣密度鐵則（Dennis 2026-12-13 實測教訓）
- 2 秒取樣寫 beats 會漏掉中間動作（轉頭、嘴型變化），模型在空白處自由發揮，
  產出與原片落差大。例：54–64s v2 把「轉頭看女主一邊唱」簡化成「露齒笑」，
  結果全程一直笑。
- 動作/表情變化段：每 0.5–1 秒拆一幀，逐幀寫眼神方向、嘴型開合、頭部角度、
  手勢位置，beats 以 0.5–1 秒為單位寫物理動作鏈。
- 靜態/慢動作段（外景、定格反應）：2 秒取樣可接受。
- 生成前先產 contact sheet 證據（原片逐幀截圖），拆解對照截圖寫，不准憑記憶。

## 流程
量測 → 逐幀拆解（0.5–1s）→ STORYBOARD 合約 → 角色鎖定描述逐字復用 →
錨點圖（已通過 QC 的生成幀）指派分工 → 生成（一段一鏡頭組、≤10s）→
抽幀 QC 對照原片同秒 → 不過重產該段 → 組裝疊原音軌。

## 歌詞驅動＋速度校準（2026-12-13 實測三輪）
- 唱歌/說話段必須把逐字歌詞＋時間點寫進 prompt 讓模型真的唱，禁止 no singing；
  嘴型由歌詞驅動，不給歌詞模型只會笑（Dennis 提出，實測成立）。
- 唱速與轉頭速度要按逐幀量測寫：原片轉頭約 0.5 秒完成、歌詞快節奏；
  prompt 明寫 fast tempo/BPM、head snap 0.25–0.5 秒，慢寫會整段變慢動作。
- 三輪驗證：慢速版轉頭晚 1 秒；快速版（120 BPM＋snap）轉頭時間對齊，
  但「轉回來」仍常缺失、背景易漂霓虹。對策：微片段接龍釘角度，或接受逼近。

## 嚴格 QC 協定（2026-12-13，Dennis 要求 0.1s 級）
來源：pluviobyte reference-video-replica-qc、rn-motion-replica、0xpratzyy/dissect 61★。
1. 鎖 timebase：時間戳映射幀號，稽核以原片秒數為準。
2. 0.5s contact sheet 全段對照；快速動作段（轉頭/嘴型）加密 0.1s 窗口。
3. 三道證據閘門：生成前拆解證據、生成後抽幀對照、組裝後成品逐幀比對看最差幀。
4. 一次修一個 mismatch：不過的鏡頭 re-roll 或換裁切窗，不整段重來。
5. 量測輔助：YuNet 臉框＋嘴部像素變化＋optical flow 量級曲線（MediaPipe 對吉祥物臉不可靠）。
6. 角色鎖定負面詞必列：eyebrows, ears, eye whites, pupils, human face, face morphing。
   Grok 眼睛 SOLID BLACK 橢圓無眼白；Muse 無眉毛無耳朵。
7. 歌詞每段只寫一句短句，多句觸發產出失敗；假音節嘴型指令無效（實測）。
- QC 鐵則（Dennis 2026-12-13）：檢查至少 0.1 秒逐幀，禁止抽樣寬鬆驗收；
  交付前全段 0.1s contact sheet 稽核角色一致性（臉型/耳朵/眉毛/眼白）與動作對齊。

## 人物定型實測修正（2026-12-13 下午，54–64s 車內復刻十餘版）
- QC 標準更正：Dennis 先要求 0.1s 逐幀，後放寬為「0.5s 稽核過關」交付；
  快速轉頭/嘴型段仍加密抽查。禁止只抽 0/2/4s 就宣稱過關（曾漏中段熊耳朵漂移）。
- 參考圖張數：2 張最穩（構圖錨點＋一張定型圖）；餵 4 張反而混淆
  （實測長綠色尖耳朵、構圖變近）。定型圖規格（Dennis 定）：全身正/左/右/背
  四面＋喜怒哀樂表情表，表情表必須餵參考圖產（否則變臉）；長髮角色背面
  頭髮全覆蓋（不可禿頭）。選最好一張永久用，永遠錨回原始定型圖，
  不用生成幀接龍當身份錨。
- 鎖定文字要具體到輪廓與飾品：頭部是完整平滑圓球、輪廓無任何凸起、
  明列 no bear ears；髮色固定、髮飾（粉紅髮夾）位置/顏色/形狀固定不變；
  眼睛 SOLID BLACK 無眼白。鎖定段逐字複製、每 beat 重申，負面詞同步明列。
  誠實邊界：文字鎖定只能減少漂移不能根治，模型在表情變化時仍往
  「毛茸茸動物/金髮女生」原型靠（熊耳朵、髮色跳色），靠短段落＋
  re-roll 挑乾淨版＋QC 擋下漂移版；保留對齊好的、只換漂移的鏡頭。
- 熱門優先學（2026-12-13 查證讚數/星數）：Chris．AI探索家 Threads
  1118 讚 re-roll 挑一致性（threads.com/@chris_ai_explorer/post/Dgze3DalEad）；
  OSideMedia/higgsfield-ai-prompt-skill 972★ Identity/Motion 分塊（已停維護）；
  masonmosen 788★ beats＋snapshot 接龍；MS. Patty Threads 281 讚
  character sheet（threads.com/@p______patty/post/DgFJr-9ko_p）。
  低星/低讚來源不優先，海巡結論要附熱度證據、不憑篇數。
- 一段一鏡頭、切點剪接釘死同秒；鏡頭自己推近壓不住時縮短段落
  （推鏡發生前切掉）或換裁切窗。

## 2026-12-13 最新定版流程（人物定型→生成→QC）
1. **定型圖先確認**：全身四面（正/左/右/背）＋喜怒哀樂表情表產出後先給 Dennis
   確認，他 OK 才往下生成（Dennis 2026-12-13 定）。表情表必須餵定型圖產，否則變臉；
   長髮角色背面頭髮全覆蓋、不可禿頭（Dennis 抓到的錯誤）。
2. **同光線定型**：定型圖在目標場景同光線下產（夜間車內暖光），黑底棚拍與場景
   光線不一致是漂移因素（FB Anh Tuan，Muse AI Vietnam，2026-12-09，
   facebook.com/groups/museaivietnam/permalink/1168672946088367/）。
3. **參考圖張數**：2 張最穩（構圖錨點＋一張定型），4 張混淆長尖耳朵；
   單張主參考原則（Threads @leonblack48 阿修 24 讚，
   threads.com/@leonblack48/post/Dg00FG4EkTi）。
4. **Identity/Motion 分塊 prompt**（OSideMedia/higgsfield-ai-prompt-skill 972★，
   已停維護，學架構）：IDENTITY 段寫死鎖定（Muse 圓球輪廓無凸起 no bear ears；
   Grok SOLID BLACK 眼、金髮固定、粉紅髮夾固定），MOTION 段只寫動作 beats
   （masonmosen 788★）；鎖定段逐字複製不改寫，永遠錨回原始定型圖、
   不用生成幀當身份錨；do-not-inherit 明列耳朵/髮色/髮飾變化。
5. **re-roll 挑片**：同 prompt 產 2–3 版挑最穩（Chris．AI探索家 Threads 1118 讚；
   Patty 281 讚 character sheet），保留對齊好的、只換漂移鏡頭。
6. **QC**：0.5s 抽幀稽核過關才交付，快速段加密 0.1s；交付附原片對照。
7. **quota 排程**：滾動 24h 額度滿時，設每小時試產排程（如 15–20 點各一次），
   額度未恢復自動跳過不吵 Dennis，成功才報告（2026-12-13 實作）。
