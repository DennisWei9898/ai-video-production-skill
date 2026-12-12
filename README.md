<h1 align="center">ai_video_production</h1>

<p align="center">
  <b>AI 影片製作 skill：需求分流 → 分鏡規格 → prompt 編譯 → 生成 → 交付前驗證，裝進你正在用的 AI agent。</b><br>
  <b>這套 skill 主要是給 Muse 用的</b>：本頁所有範例影片，都是用 <b>Muse</b> 實際跑出來的效果，
  prompt 方言與 quota 規則也以 Muse 為準。其他能生成影片的工具也可以試試看，方言依工具自行調整。
</p>

<p align="center">
  <a href="https://muse.ai/s/ai-ying-pian-skill-jie-shao-lxo6xl0xdgxg6xtxb/FMl97WEpBFCF3sGJvC6iv2RsUrZTNyHvufFTK1LrEnA"><b>線上介紹頁（看範例影片）</b></a>
  &nbsp;·&nbsp;
  <a href="#快速開始"><b>快速開始</b></a>
  &nbsp;·&nbsp;
  <a href="#出處與致謝重要"><b>出處與致謝</b></a>
  &nbsp;·&nbsp;
  <a href="#常見問題"><b>常見問題</b></a>
</p>

<p align="center">
  <a href="https://github.com/DennisWei9898/ai-video-production-skill/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/DennisWei9898/ai-video-production-skill?style=flat-square&color=0e7c6b&logo=github&logoColor=white&label=Stars"></a>
  <img alt="Skills 1 + references 4" src="https://img.shields.io/badge/Skill-1%20%2B%20references%204-0e7c6b?style=flat-square">
  <img alt="Techniques indexed 87" src="https://img.shields.io/badge/%E6%8A%80%E5%B7%A7%E7%B4%A2%E5%BC%95-87%20%E6%8B%9B-0e7c6b?style=flat-square">
</p>

<p align="center">
  <a href="https://muse.ai/s/ai-ying-pian-skill-jie-shao-lxo6xl0xdgxg6xtxb/FMl97WEpBFCF3sGJvC6iv2RsUrZTNyHvufFTK1LrEnA">
    <img src="assets/demo-babies.gif" alt="示範：兩隻 Muse 寶寶復刻小鬼當家陷阱場景（點圖到介紹頁看五支完整範例影片）" width="480">
  </a>
</p>

<p align="center">
  <i>▲ 用這個 skill 的「搞笑短片」分流產的範例。點圖到<a href="https://muse.ai/s/ai-ying-pian-skill-jie-shao-lxo6xl0xdgxg6xtxb/FMl97WEpBFCF3sGJvC6iv2RsUrZTNyHvufFTK1LrEnA">介紹頁</a>看五支聖誕經典場景完整版。</i>
</p>

## 這是什麼

收藏了一堆 AI 影片教學，真正要用的時候找不到、也整理不完？

這個 skill 把我們海巡 Threads／Facebook／Instagram 整理出的 **87 招創作者技巧**
（每招標出處，見 [`references/sources.md`](references/sources.md)），
加上實作一支 3 分鐘 AI 商戰短劇（18 鏡、逐鏡驗證）踩過的坑，
整合成分流系統：**需求進來先分流，再選對的招**，而不是一招打天下。

先講清楚定位：**這套 skill 主要是給 Muse 用的。**這裡看到的範例——五支寶寶短片、
40 秒介紹影片、3 分鐘商戰短劇——全部是用 Muse 實際生成、逐支驗證過的效果，不是示意圖；
prompt 方言、quota 治理（6 支／批、滾動 24 小時）也都是以 Muse 為準實測的。
其他能生成影片的工具也可以試試看：方法的骨架（需求分流／分鏡規格／prompt 編譯／交付前驗證）
可以搬，差別在 prompt 方言與額度規則需要依工具自行調整，方法與驗證紀律不用重學。

- **L0 需求分流＋quota 治理** — 對白短劇／hero 特寫／搞笑短片／宣傳先分流；6 支一批、抽卡預算、批次確認寫死，避免額度燒完才發現方向錯。
- **L1 敘事 → L2 分鏡** — 鏡頭規格欄位化、plan-as-data、備註迴圈（觀念致謝 [chenisan/13soul-storyboard-studio](https://github.com/chenisan/13soul-storyboard-studio)，見下方出處）。
- **L3 prompt 編譯** — 對白短劇模板：固定角色描述逐字復用、exact 台詞寫進 prompt、BEAT 時間軸、對白語言段、字幕後燒。
- **L4 生成 → L5 驗證後製** — 核心鐵則：**交付前自己先聽過、查過**。轉錄對台詞、抽幀看口型、音量削波檢查、lock word 程式驗證，不把未驗證的成品丟給使用者。

## 看看實際效果

| 範例 | 用了哪條分流 | 在哪看 |
|---|---|---|
| 五支 Muse 寶寶聖誕短片（小鬼當家／鬼靈精／雪球大戰／愛是您愛是我／紅鼻子馴鹿，各 10 秒） | 搞笑短片：角色鎖定、無對白肢體喜劇 | [介紹頁](https://muse.ai/s/ai-ying-pian-skill-jie-shao-lxo6xl0xdgxg6xtxb/FMl97WEpBFCF3sGJvC6iv2RsUrZTNyHvufFTK1LrEnA) |
| 40 秒 Agent Team 介紹影片（英文旁白＋中文字幕） | 宣傳：旁白段＋字幕承載正確文字 | [指令包頁](https://muse.ai/s/agent-tuan-dui-zhi-ling-bao-qxc6xl0xaxs17xbxc/2mMJD3Nbrwj2Sz2-b4OtgQlYqDzTXjhR5Mvlzb9lVxk) |
| 3 分鐘 AI 商戰短劇（18 鏡中文對白、口型同步、字幕、BGM ducking） | 對白短劇：完整六層流程 | 方法全記錄在 `references/dialogue-drama.md` |

<p align="center">
  <a href="https://muse.ai/s/agent-tuan-dui-zhi-ling-bao-qxc6xl0xaxs17xbxc/2mMJD3Nbrwj2Sz2-b4OtgQlYqDzTXjhR5Mvlzb9lVxk">
    <img src="assets/demo-intro-poster.jpg" alt="40 秒 Agent Team 介紹影片封面：我重生變成 Muse，在代理 AI Team 當打雜的（點圖看影片）" width="640">
  </a>
</p>

> GitHub README 不能直接播放 repo 裡的 mp4，所以這裡用 GIF 預覽＋封面圖連到介紹頁看完整影片。
> 若要在 README 內嵌播放器：把 mp4（免費方案 ≤10MB）拖進任一 issue／PR 留言框，
> GitHub 會產生 `user-attachments` 連結，單獨一行貼回 README 即成播放器。

## 快速開始

```bash
git clone https://github.com/DennisWei9898/ai-video-production-skill.git
```

把 `SKILL.md` 與 `references/` 放進你的 agent skill 目錄；
或不裝也可以——直接把 `SKILL.md` 內容貼給你的 AI，告訴它你的影片需求。

**安裝後的第一句話可以這樣說：**

> 用 ai_video_production skill 幫我做一支 30 秒搞笑短片：
> 兩隻可愛寶寶復刻經典電影場景，無對白。先分流、給我分鏡規格，確認後再生成。

## 檔案

- `SKILL.md` — 入口：需求分流、quota 治理、六層 harness、交付鐵則
- `references/dialogue-drama.md` — 中文對白短劇模板（角色鎖定、BEAT 時間軸、對白語言段、字幕後燒）
- `references/storyboard.md` — 分鏡規格欄位與 plan 範本
- `references/verification.md` — 交付前驗證清單與組裝教訓
- `references/sources.md` — 87 招技巧出處索引（平台／作者／原連結）
- `assets/` — README 示範 GIF 與封面圖

## 出處與致謝（重要）

這個 skill 是**原創整合**：六層架構、需求分流、quota 治理、驗證清單與對白短劇模板，
來自作者與 Muse 實作一支 3 分鐘 AI 商戰短劇（18 鏡、逐鏡驗證）的經驗。

技巧層面，我們在 2026-12-12 海巡了 Threads／Facebook／Instagram 上創作者公開分享的
AI 影片技巧，整理成 87 招索引（見 `references/sources.md`）。遵守以下原則：

- **每招都標出處**：平台、作者、原帖連結，流量請回原帖支持原作者。
- **不抄原文**：索引是我們用自己的話寫的方法要點；許多創作者的 prompt 原文是私訊制，
  我們沒有取得、也沒有收錄，請循連結向原作者索取。
- **架構致謝**：分鏡層觀念（鏡頭規格欄位化、plan-as-data、備註迴圈）受
  [chenisan/13soul-storyboard-studio](https://github.com/chenisan/13soul-storyboard-studio) 啟發，
  僅學習架構觀念，未使用其程式碼；攝影語言來自 Chris．AI探索家 的公開教學。
  GitHub 上相關 skill（如 masonmosen/muse-video-prompt-skill，MIT）以觀念引用並附連結。
- **移除請求**：若你是被引用的作者、希望調整或移除你的條目，請開 issue，我們會立即處理。

寧願不發布，也不拼湊抄襲——這是這個 repo 的底線。

## 常見問題

### 只能用 Muse 嗎？
這套 skill 主要是給 Muse 用的：範例影片都是 Muse 跑出來的，prompt 方言與
quota 規則（Muse Video：6 支／批、滾動 24 小時）也以 Muse 為準，這是實測最完整的路徑。
其他 AI 影片工具也可以試試看——skill 本體是純文字流程，方法層（分流／分鏡／prompt 編譯／驗證）
可以搬，生成端換模型時改 L4 參數與 prompt 方言即可。

### 中文對白為什麼聽起來含糊？
模型系統性弱項（人名、專有名詞尤其明顯）。本 skill 的對策：台詞寫進 prompt 讓口型同步、
字幕後燒承載正確文字、旁白改英文＋中文字幕，並在交付前轉錄驗證、誠實揭露。

### 我想貢獻新技巧？
開 issue 附上出處（平台／作者／原連結）與你實測的結果；沒有出處的技巧不收錄，這是規矩。

## 一起來聊

**12/19（六）19:00–22:00，公館・人性空間總店**（台北市中正區羅斯福路三段286巷4弄1-1號）
Claude x Codex 讀書會：上半場 AI Agent Team 管理，下半場自由交流
Muse／Grok Bot／Claude Duet／GPT Dots 的用法。
報名：https://docs.google.com/forms/d/e/1FAIpQLSf0HSX_eWsfNDo7ZEX7g0HRA_0BK_TVKf-o-zYWcxCb4tiUgQ/viewform?usp=header
（填完請留意 Email 名額確認通知）

如果這個 skill 幫你省了一個下午，給顆 ⭐ 讓更多人看到；
也別忘了點進 `references/sources.md`，給原作者們一個追蹤——技巧是他們的，我們只是整理的人。
