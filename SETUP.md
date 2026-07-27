# 雲端備份設定步驟

目標架構：

```
R2 ─────(GitHub Actions 每天)─────> B2       不需要你的電腦
Neon ───(GitHub Actions 每天)─────> B2       不需要你的電腦
MMM 檔案樹 + git bundle ─(本機開機時)─> B2    只有這 43 MB 需要電腦
```

**為什麼 MMM 仍需要本機**：`keys\save-upload.jks`、`collection-app.html`、`wrangler.toml`
這些檔案只存在你的電腦（和 OneDrive），GitHub Actions 拿不到。它們總共約 43 MB，
本機那一步只花幾秒鐘。

---

## 1. Backblaze B2

### 1-1. 註冊並建 bucket

1. 註冊 [backblaze.com](https://www.backblaze.com/)（B2 前 10 GB 永久免費）
2. **Buckets** → **Create a Bucket**
   - Bucket 名稱：全球唯一，取個沒人用過的，例如 `twcv-save-backup-2026`
   - Files in Bucket are：**Private**
   - Default Encryption：**Enable**（免費）
   - Object Lock：**Disable**（開了之後檔案在保留期內無法刪除，包含你自己要刪的時候）

> **Versioning 的取捨**：B2 預設會保留檔案的舊版本。這能防「檔案被覆寫成壞檔」，
> 但舊版本一樣佔儲存空間。建議去 **Lifecycle Settings** 設成
> 「Keep prior versions for 30 days」——有防護，又不會無限累積。

### 1-2. 建 Application Key

**Application Keys** → **Add a New Application Key**

- Name：`github-actions-backup`
- Allow access to Bucket：選你剛建的那個（限制範圍，不要給全帳號）
- Type of Access：**Read and Write**（要上傳，所以需要寫入）
- 其他留空

按下建立後會顯示 **keyID** 和 **applicationKey**。
⚠️ **applicationKey 只會顯示這一次**，關掉就再也看不到。

> 不要用 Master Application Key。那把權限太大，而且無法限制到單一 bucket。

---

## 2. Cloudflare R2 的 token

**建一把新的**，不要重用本機那把：

1. Cloudflare → R2 → **Manage R2 API Tokens** → **Create API token**
2. Name：`github-actions-readonly`
3. Permissions：**Admin Read only**（要能列 bucket 清單）
4. 記下 **Access Key ID**、**Secret Access Key**、**S3 API endpoint**

為什麼建新的：用途分開，將來要撤銷其中一把不會影響另一邊。
而且本機 `rclone.conf` 裡的 secret 是混淆過的，沒辦法直接複製出來用。

---

## 3. GitHub repo

建議開一個**新的 private repo**（例如 `backup-automation`），只放這個 workflow。

放進 **private** 而不是 public 的理由：workflow 內容本身不含機密（都走 Secrets），
但它會揭露你的備份架構、bucket 命名方式、有哪些資料庫。沒必要公開。

把 `cloud-backup.yml` 放到：

```
.github/workflows/cloud-backup.yml
```

> Private repo 的 Actions 免費額度是 2000 分鐘/月。首次同步約 60～120 分鐘，
> 之後每天增量幾分鐘 → 每月大約 150～300 分鐘，在額度內。

---

## 4. 設定 Secrets

repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret 名稱 | 值 |
|---|---|
| `R2_ACCESS_KEY_ID` | Cloudflare 給的 Access Key ID |
| `R2_SECRET_ACCESS_KEY` | Cloudflare 給的 Secret Access Key |
| `R2_ENDPOINT` | `https://<account_id>.r2.cloudflarestorage.com` |
| `B2_KEY_ID` | Backblaze 的 keyID |
| `B2_APP_KEY` | Backblaze 的 applicationKey |
| `B2_BUCKET` | 你的 B2 bucket 名稱 |
| `NEON_TWCV_URL` | TWConcertView 的 Neon 連線字串 |
| `NEON_SAVE_URL` | 留己看的 Neon 連線字串 |

### ⚠️ 兩條 Neon 字串都必須是 direct，不能有 `-pooler`

pooled 連線走 PgBouncer 的 transaction pooling，不支援 `pg_dump` 需要的一致性快照。

去 Neon Console → 你的 project → **Connect** → 把 **Connection pooling** 的勾**拿掉**
→ 勾 **Show password** → 複製整串。host 長得像 `ep-xxxx-xxxx.ap-southeast-1.aws.neon.tech`
（**沒有** `-pooler`）才對。

本機腳本會自動幫你把 pooled 改成 direct，但 GitHub Actions 這邊不會——
因為在 workflow 裡改寫 secret 的內容會讓它失去遮罩保護，反而更危險。

---

## 5. 第一次執行

repo → **Actions** → 左邊選 **Cloud Backup** → **Run workflow**（手動觸發）

第一次會跑 60～120 分鐘（11 GB、5.7 萬個物件）。看 job log 確認：

1. `Verify both remotes are reachable` — 兩邊都連得上、bucket 列得出來
2. `Verify dumps before uploading` — 每個 dump 都有 table 數字（不是 0）
3. `Sync every R2 bucket to B2` — 四個 bucket 都跑過
4. 最後的 **Summary** 會顯示 B2 上的總物件數和 GB 數

跑完之後，去 B2 的 Browse Files 確認結構長這樣：

```
你的bucket/
  neon/twcv-2026-xx-xx_xxxx.dump
  neon/save-2026-xx-xx_xxxx.dump
  r2/save-images/...
  r2/view-images/...
  r2/twconcertview-videos/...
  r2/atlas-photos/...
  local/neon/...      ← 本機那一步推上來的
  local/files/MMM/...
  local/repos/...
```

---

## 6. 本機那 43 MB

雲端跑通之後，本機改成只做雲端拿不到的部分，並直接推上 B2。

先在本機設一個 B2 remote（用同一把 application key）：

```bash
rclone config create b2 b2 account=你的keyID key=你的applicationKey
```

然後排程改成這樣（`-SkipR2` 是關鍵：那 11 GB 交給雲端）：

```powershell
$ps = "$env:SystemRoot\System32\WindowsPowerShell\v1.0\powershell.exe"
$set = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -MultipleInstances IgnoreNew -ExecutionTimeLimit (New-TimeSpan -Minutes 30)
$act = New-ScheduledTaskAction -Execute $ps -Argument '-NoProfile -ExecutionPolicy Bypass -File "D:\twcv-backup\backup.ps1" -SkipR2 -OncePerDay -Tag local -MirrorTo "b2:你的bucket/local"'
$trg = New-ScheduledTaskTrigger -AtLogOn -RandomDelay (New-TimeSpan -Minutes 5)
Register-ScheduledTask -TaskName 'TWCV-Backup-Local' -Action $act -Trigger $trg -Settings $set -Description 'MMM 檔案樹 + git bundle + Neon，推到 B2'
```

這一步只處理 43 MB，跑完不到一分鐘。

---

## 7. 確認雲端沒問題之後，才刪本機那 11 GB

**順序很重要**：不要在新備份驗證成功之前銷毀舊備份。

等到 workflow 至少成功跑過一次、而且你在 B2 上親眼看到 `r2/` 底下四個 bucket
都有檔案，再執行：

```powershell
Remove-Item 'D:\twcv-backup\data\r2' -Recurse -Force
```

這會釋放 11 GB。`neon\`、`files\`、`repos\` 要留著——那些是本機那一步的來源。

---

## 這個架構的剩餘風險

- **沒有離線副本**。B2 和 R2 都是線上的。如果你的 B2 application key 洩漏且對方有寫入權限，
  備份可能被刪。B2 的 versioning + lifecycle（步驟 1-1）是主要防線。
  真要完整，偶爾把 `D:\twcv-backup\data`（扣掉 r2\ 之後只有幾十 MB）複製到外接硬碟。
- **依賴三個帳號**：Cloudflare、Backblaze、GitHub。任兩個同時出問題才會真的失去資料。
- **機密仍然沒有備份**：`JWT_SECRET`、`BREVO_API_KEY`、Django `SECRET_KEY` 等只存在
  Render dashboard。抄一份到密碼管理器。
