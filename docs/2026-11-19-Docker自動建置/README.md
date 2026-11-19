# PoropsK Docker 自動建置

日期：2026-11-19

狀態：自動建置流程已設定；實際建置結果以 GitHub Actions 執行紀錄為準。

## 目標與決策

在 `PoropsK/aistudio-api` 使用 GitHub Actions 定期建置公開上游 `DeconstructedCube/aistudio-api` 的 `master`，發佈至 `ghcr.io/poropsk/aistudio-api`。不需要同步 fork 的程式檔，也不需要 Docker Hub secrets 或 Google Cookie。

原本的 `.github/workflows/docker.yml` 已替換，保留 schedule 與 workflow_dispatch；每六小時檢查 upstream SHA，相同 SHA 已成功發佈時略過。上游來源固定完整 commit 後才建置，預設只支援 `linux/amd64`。

CI 在無網路、無正式資料的容器內檢查應用 `/health`、signer 的 stdio NDJSON IPC `health` 回應，以及應用 `/config` 中的 signer 子程序狀態；新版不使用 `8081/health`。只有通過後才推送 build tag、latest 與 SHA 成功標記。映像的 HEALTHCHECK 改為 `/health`，保留 API 認證。

建置正式映像前，另使用相同 Linux `signer-builder` stage 執行 `build.sh --test`；只有 Linux 原生單元測試通過才會繼續。這個測試 stage 可下載建置依賴，但不使用正式帳號憑證。

## 啟用方式

1. workflow 必須位於自己的預設分支 `master`；工作分支的變更需先合併至 `master`，才會執行發佈。
2. 在 GitHub 啟用此 fork 的 Actions，選擇 **Build aistudio image → Run workflow**，分支選預設分支。首次不用勾選 `force_rebuild`。
3. 第一次成功後，到 **Packages → aistudio-api → Package settings** 將成品 visibility 設為 public，才可從 Unraid 匿名 pull。公開 repo 不會自動讓 package 公開；package 轉 public 後無法再改回 private。
4. 保存 run Summary 的來源 SHA 與 `ghcr.io/poropsk/aistudio-api@sha256:...`，先拉取固定 digest，依既有維運手冊備份、切換及驗收，再改用 `:latest` 自動更新。

`docker-compose.deploy.yml` 已指向自己的 GHCR；這只是全新部署的設定範例，不應拿新的 named volume 直接取代 Unraid 現場資料掛載。

## 維護與回滾

- 修改 build 設定或需要更新相同 SHA 的基底／依賴時，手動勾選 `force_rebuild=true`。
- 自己 fork 的程式修改不會被建進映像，因建置來源刻意指定公開 upstream；要部署自己的程式修改，需先調整來源策略。
- 不使用 `Sync fork → Discard commits`，避免丟失自訂 workflow。
- 公開 repo 在 60 天無 repository 活動後，schedule 可能停用；定期檢查最近 run，若超過 24 小時無 run 就檢查 Actions 狀態。單靠失敗通知無法發現沒有啟動的排程。
- 保留固定 digest、原管理設定與一致性資料備份。故障先停用 Unraid 自動更新，再還原相配資料和舊映像；移動 tag 不能取代固定 digest。
- 不將 `.env`、Cookie、API key 或主機設定備份提交到公開 repository。

## 驗證結果與後續事項

本機 actionlint（未啟用 ShellCheck）、五段 workflow Bash 語法、Compose config 與映像名稱驗證通過。映像由 GitHub runner 建置、測試及推送；Google 帳號與真實推論仍須在部署環境驗收。

Python Lint、型別檢查與 424 個單元測試通過；Windows 執行測試需使用 UTF-8 模式。前端 lint、type-check 與 production build 通過，產物不納入這次提交。為符合格式檢查，另統一 `test_model_defaults.py` 的排版，未改測試邏輯。

Windows 原生測試曾因 Zig／MinGW 的 `CacheCheckFailed` 及 `_vsnwprintf` 連結錯誤失敗，沒有宣稱通過；Linux 部署使用 workflow 內的原生測試、完整建置與 smoke test 作為發佈前條件，未為 Windows 工具鏈問題修改原生程式。

本機檢查與實際執行限制記錄於 Unraid 維運專案 `docs/2026-11-08-aistudio-api自動更新規劃/本機設定結果.md`。本次修改 workflow、部署映像參照、說明與上述測試格式，沒有更動應用程式或原生 signer 原始碼。

- [ ] 確認第一次 GitHub runner build 成功。
- [ ] 將 GHCR package 設為 public，從 Unraid 驗證匿名 pull。
- [ ] 備份、首次切換與真實推論驗收後，啟用單一自動更新機制。
