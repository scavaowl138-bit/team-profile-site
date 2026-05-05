# Team Profile Site

這是一個 Git/GitHub 團隊協作教學用 repository。

本專案的目的不是訓練學生寫複雜程式，而是讓學生透過一個簡單的團隊介紹網站，練習 Git/GitHub 在團隊開發中的核心流程：

1. 從 Issue 選擇任務
2. 建立 Branch
3. 修改檔案
4. Commit 修改
5. Push 到 GitHub
6. 建立 Pull Request
7. 請隊友 Review
8. 修正後 Merge 回 main

## 專案結構

```text
team-profile-site/
├── README.md
├── members/
│   ├── vincent.md
│   ├── jack.md
│   ├── issac.md
│   ├── amber.md
│   └── andrea.md
├── pages/
│   └── index.html
└── docs/
    └── project-plan.md
```

## 團隊成員

- [Vincent](members/vincent.md)
- [Jack](members/jack.md)
- [Issac](members/issac.md)
- [Amber](members/amber.md)
- [Andrea](members/andrea.md)

## 建議工作流程

```text
Issue → Branch → 修改 → Commit → Push → Pull Request → Review → Merge
```

## Branch 命名範例

| 任務 | Branch 名稱 |
|---|---|
| 新增 Vincent 介紹 | `docs/add-vincent-profile` |
| 修改首頁 | `feature/update-homepage` |
| 修正 README 錯字 | `fix/readme-typo` |
| 更新專案計畫 | `docs/update-project-plan` |

## Commit Message 範例

好的 commit message：

```text
Add Vincent profile page
Update team member list
Fix typo in README
Revise project plan
```

不建議的 commit message：

```text
update
fix
123
改一下
```

## Pull Request 說明模板

```markdown
## 這次修改了什麼？

- 

## 為什麼需要這個修改？

- 

## 請 reviewer 特別注意

- 

## 是否使用 AI Agent 協助？

- 是 / 否

## 若有使用 AI，請說明 AI 做了什麼

- 
```

## AI Coding Agent 使用規則

可以使用 OpenCode 或其他 AI Coding Agent 協助：

- 解釋專案結構
- 建議 branch name
- 建議 commit message
- 草擬 Pull Request 說明
- 檢查修改內容
- 整理 merge conflict

但請遵守：

1. 不要直接修改 main branch
2. 不要讓 AI 一次修改太多檔案
3. AI 產出的內容需要人工 review
4. 每個 PR 都需要人類檢查後才能 merge
