# Contributing to Talmud

感謝你對 **巴比倫塔木德 繁體中文版** 的關注！本專案歡迎各種形式的貢獻。

## 🤝 如何貢獻

### 1. 回報問題 (Issues)

發現問題或有建議？請建立 Issue：

- **Bug 回報**：頁面顯示錯誤、連結失效、響應式問題
- **翻譯修正**：翻譯錯誤、語意不清、用詞不一致
- **內容建議**：遺漏的章節、需要補充的註解
- **功能建議**：新的互動功能、設計改進

### 2. 提交程式碼 (Pull Requests)

#### 開發流程

```bash
# 1. Fork 本專案
# 2. 建立開發分支
git checkout -b feature/your-feature-name

# 3. 進行修改
# 4. 測試你的修改
# 5. 提交變更
git add .
git commit -m "feat: add your feature description"

# 6. 推送到分支
git push origin feature/your-feature-name

# 7. 建立 Pull Request
```

#### Commit Message 規範

我們遵循 [Conventional Commits](https://www.conventionalcommits.org/) 規範：

```
feat: 新增功能
fix: 修正錯誤
docs: 文件更新
style: 程式碼格式（不影響功能）
refactor: 重構程式碼
test: 新增或修正測試
chore: 建構流程或輔助工具變動
```

---

## 📋 程式碼規範

### HTML/CSS

- **HTML**：語義化標籤、適當的 alt 屬性
- **CSS**：使用 CSS Variables、保持一致的命名慣例
- **字體**：使用 Noto Serif TC（思源宋體）

### 翻譯規範

- **語氣**：保持莊重、學術性的語氣
- **專有名詞**：附上英文/希伯來文原文（如 Halakha、Aggadah）
- **人名地名**：保留英文或希伯來文原文
- **繁體中文**：使用台灣用語

### 章節檔案命名

```
chapters/[tractate]-ch[XX].html

✅ 正確：chapters/sabbath-ch01.html
❌ 錯誤：chapters/Sabbath_Ch1.html
```

---

## 🧪 測試

在提交 PR 之前，請確保：

- [ ] 頁面在所有主要瀏覽器正常顯示（Chrome、Firefox、Safari、Edge）
- [ ] 響應式設計正常（手機、平板、桌面）
- [ ] 所有連結正常運作
- [ ] 沒有 Console 錯誤
- [ ] 載入速度正常

### 瀏覽器測試清單

- [ ] Chrome (最新)
- [ ] Firefox (最新)
- [ ] Safari (最新)
- [ ] Edge (最新)
- [ ] iOS Safari
- [ ] Chrome Mobile

---

## 📞 聯絡方式

- **GitHub Issues**: [專案 Issues 頁面](https://github.com/bounce12340/talmud-zh/issues)

---

## 📜 授權

本專案採用 MIT 授權條款。貢獻即表示你同意將你的貢獻以 MIT 授權條款發布。

**原著說明：**
- 英譯本：Michael L. Rodkinson (1903 年)
- 版權狀態：公眾領域 (Public Domain)

---

感謝你的貢獻！🎉

> 「誰是智者？向所有人學習的人。」
> — 《先賢》4:1
