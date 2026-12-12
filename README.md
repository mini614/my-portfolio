# 個人簡歷網站 (Single Page Portfolio)

🌐 **個人簡歷網站線上預覽**：https://mini614.github.io/my-portfolio/

---

### 版本控制練習說明（Git Revert）
我在這次作業中使用 `git revert` 回復某個 commit（`chore: temporary title test`），原因是為了模擬在開發過程中誤將測試文字提交到主分支的情境；透過 `git revert` 可以在不破壞既有歷史紀錄（commit history）的前提下安全還原變更，確保團隊協作時歷史紀錄完整可追蹤。

### A/B 版本實驗說明（Skills 區塊）
本次針對 Skills 區塊設計了兩種呈現方式並分別建立 Pull Request：
- **版本 A（`feature/skills-bars` - 進度條版）**：未採用。因為技能熟練度用百分比量化較為主觀，且在手機版窄螢幕下多條進度條容易佔用過多垂直空間。
- **版本 B（`feature/skills-tags` - 標籤雲版）**：最終採用並合併至 `main`。標籤雲搭配 Flexbox 自動換行，視覺上更簡潔現代，且在桌機與手機版都能維持良好的閱讀比例。