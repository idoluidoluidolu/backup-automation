# backup-automation

TWConcertView + 留己看的雲端備份。每天在 GitHub 的機器上跑，把 Cloudflare R2 和
Neon 資料庫同步到 Backblaze B2。**不需要我的電腦開著。**

## 這裡備份什麼

| 來源 | 目的地 |
|---|---|
| R2 所有 bucket（自動列出） | `b2:<bucket>/r2/<bucket名>/` |
| Neon `twcv`（TWConcertView） | `b2:<bucket>/neon/twcv-<日期>.dump` |
| Neon `save`（留己看） | `b2:<bucket>/neon/save-<日期>.dump` |

dump 保留 30 天後自動輪替。

## 這裡**沒有**備份什麼

`MMM\` 底下的檔案只存在本機（Cloudflare Worker 原始碼、`collection-app.html`、
**Android 簽章金鑰 `save-upload.jks`**）——GitHub 的機器讀不到，所以那部分由本機的
`backup.ps1 -MirrorTo` 推到 `b2:<bucket>/local/`。

Render 和 Cloudflare 的環境變數（`JWT_SECRET`、`BREVO_API_KEY`、Django `SECRET_KEY` 等）
**完全沒有備份**，只存在各家 dashboard。要另外抄到密碼管理器。

## 需要的 Secrets

Settings → Secrets and variables → Actions

| Secret | 內容 |
|---|---|
| `R2_ACCESS_KEY_ID` | Cloudflare R2 token 的 Access Key ID |
| `R2_SECRET_ACCESS_KEY` | 同上的 Secret Access Key |
| `R2_ENDPOINT` | `https://<account_id>.r2.cloudflarestorage.com` |
| `B2_KEY_ID` | Backblaze Application Key 的 keyID |
| `B2_APP_KEY` | 同上的 applicationKey |
| `B2_BUCKET` | B2 bucket 名稱 |
| `NEON_TWCV_URL` | TWConcertView 的 Neon 連線字串 |
| `NEON_SAVE_URL` | 留己看的 Neon 連線字串 |

### ⚠️ 兩條 Neon 字串必須是 direct，不能含 `-pooler`

pooled 連線走 PgBouncer 的 transaction pooling，不支援 `pg_dump` 需要的一致性快照。
去 Neon Console → Connect → 把 **Connection pooling** 的勾拿掉再複製。

## 執行

- 自動：每天 UTC 19:00（台灣 03:00）
- 手動：Actions → Cloud Backup → Run workflow

第一次約 60～120 分鐘（11 GB、5.7 萬個物件），之後增量只要幾分鐘。

## 設計上刻意的決定

- **上傳前先驗證 dump**：用 `pg_restore --list` 確認檔案解析得開且 `TABLE DATA` 不是 0，
  是 0 就讓 job 失敗、拒絕上傳。上傳壞掉的 dump 比沒有 dump 更危險，因為你會以為有備份。
- **裝 PostgreSQL 18 client**：`ubuntu-latest` 內建版本不夠新，其中一個 Neon project
  跑 18.4，`pg_dump` 主版本必須 ≥ server 否則直接拒絕執行。
- **自動列出 R2 bucket**：以後在 Cloudflare 新增 bucket 不用改這個檔案。
- **rclone 用環境變數設定 remote**：憑證不落地成設定檔。

完整設定步驟見 [SETUP.md](SETUP.md)。
