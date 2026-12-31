# 分支規範：本 repo 為【第 1 種：貢獻型 fork】

> 完整規範見團隊 skill `elf-team-rule`。本檔只記錄這個 repo 的設定，人與 AI 動手前請先讀完。

**本 repo 不回饋原作者**，只追蹤上游供自己使用。分支流程照第 1 種，但不開 `pr/` 分支，也不對原作者的 repo 開 PR、留言或推送。

## 本 repo 資訊

| 項目 | 值 |
| -- | -- |
| 原作者 repo（`upstream`） | `bilawalsidhu/gods-eye-view` |
| 我們的 fork（`origin`） | `TW199501/gods-eye-view` |

上游主線：`main`

> 上面這一行的格式固定，git-guard 依它檢查 `main` 是否等於 `upstream/<上游主線>`。

## 分支用途

| 分支 | 用途 | 可否提交 | 從哪裡更新 |
| -- | -- | -- | -- |
| `main` | 原作者 `main` 的鏡像，只用來同步 | 不提交，只快轉 | `upstream/main` |
| `dev` | 自己使用、整合測試 | 只經由開發分支的 PR，或 `main` 的同步合併 | `main`、開發分支 |
| `feat/`、`fix/`、`docs/`、`chore/`、`test/` | 開發 | 可以 | 從 `origin/dev` 開出 |

目前沒有 `release` 分支。要建立時依 `elf-team-rule` 辦理。

開發分支命名 `<類型>/e-<編號>-<英文短名>`；沒有 Linear 單時用 `<類型>/<英文短名>`。PR 用 merge commit 合進 `dev`，不用 squash 或 rebase。

## 同步上游

第一次使用時設定遠端與本機 `main`：

```
git remote add upstream https://github.com/bilawalsidhu/gods-eye-view.git
git fetch origin
git switch -c main --track origin/main
```

每次同步，任何一步失敗就停下，不要繼續執行後面的指令：

```
git fetch origin
git fetch --no-tags upstream
git log --oneline origin/main..upstream/main   # 先看會帶進來的提交
git switch main
git merge --ff-only upstream/main
git push origin main
git switch dev
git merge --ff-only origin/dev
git merge main
git push origin dev
```

## 禁止事項

- 不在 `main` 上提交，不直接在 `dev` 上開發，兩者都不 force push。
- `--ff-only` 失敗、合併有衝突或推送被擋時，停下來回報，不要自行處理。
