# 車內唱歌復刻對照（2026-12-13）

White Chicks 車內唱歌片段（54–64s）換角復刻：Muse 吉祥物開車、Grok Bot 吉祥物副駕。原片與復刻影片在介紹網頁對照區播放，本目錄放逐幀稽核與定型圖。

## 對照

- `qc-v14.jpg` — 目前最好版 0.5s 逐幀稽核（56–60.5s）：無熊耳朵、Grok 全黑眼粉紅髮夾、構圖穩。
- `qc-v12-fail.jpg` — 失敗版：4 張參考圖混餵，57s 後 Grok 長出綠色尖耳朵。結論參考圖 2 張最穩。
- `cast-muse-full.webp` / `cast-grok-full.webp` — 全身四面定型圖（正左右背，長髮背面全覆蓋）。
- `cast-expressions.webp` — 喜怒哀樂表情表（餵參考圖產，臉型一致）。
- `cast-carlight.webp` — 車內同光線定型圖（FB Anh Tuan：參考圖光線要跟場景一致）。

## 方法

定型圖先確認 → 同光線 → 參考圖 ≤2 張 → Identity/Motion 分塊（OSideMedia 972★）→ 鎖定段逐字複製錨回原始定型圖 → re-roll 挑片（Chris 1118 讚）→ 0.5s QC + 原片對照。詳見 `references/motion-replication.md`。

## 前後差距（誠實）

切點時機靠剪輯釘死、身份大致穩；嘴型時機仍領先約 1s、轉頭幅度弱於原片、構圖較近。Muse Video 無真 motion locking，靠 harness 逼近。
