---
title: "Immich 自動升到 v4 之後：固定版本、PostgreSQL 14 原地升到 19"
description: "release tag 讓 Immich 半夜跳了大版本；記錄升級後的檢查，以及資料庫放在外接 SSD 時，PostgreSQL 19 升級會遇到的警告、解法和潛在風險"
date: 2026-12-23T15:31:00+08:00
slug: "immich-v4-postgresql-19-upgrade"
draft: false
tags:
  - Immich
  - Docker
  - PostgreSQL
categories:
  - Mac
---

我家的 Immich 每週日凌晨自動 `docker compose pull`。某天發現它**已經自己從 3.4.2 升到 4.0.0**，大版本，沒人通知我。

這篇記錄升級後做了哪些檢查，以及怎麼把 PostgreSQL 14 原地升到 19。我的照片和資料庫都放在**外接 SSD**，這個配置在升級時會碰到一個官方的安全檢查，後面會詳細說明警告內容、怎麼解，以及這樣做的潛在風險。

> 同一次維護還查出 iPhone 上傳大影片一直失敗的問題，另外寫在〈[Immich 上傳大影片一直失敗：用 Tailscale 直連繞過 Cloudflare 100MB 限制](/posts/immich-large-video-upload-tailscale/)〉。

## 環境

| 項目 | 內容 |
|---|---|
| 主機 | Mac mini（Apple Silicon，24GB） |
| 容器 | Docker Desktop，官方 `docker-compose.yml` |
| 外接 SSD | NVMe SSD 裝在 Thunderbolt 外接盒，APFS 格式 |
| 放在外接 SSD 的 | 照片、影片（`UPLOAD_LOCATION`）和 PostgreSQL 資料（`DB_DATA_LOCATION`） |
| 自動更新 | launchd 每週日 03:30 |

照片和資料庫都放外接 SSD，是因為 Mac mini 內建 SSD 空間有限，不想放這種會一直長大的資料。

## 為什麼會自己跳大版本

自動更新的 LaunchAgent 長這樣（`~/Library/LaunchAgents/` 底下的 plist）：

```xml
<key>ProgramArguments</key>
<array>
  <string>/bin/zsh</string>
  <string>-lc</string>
  <string>cd <immich-app> &amp;&amp; docker compose pull &amp;&amp; docker compose up -d &amp;&amp; docker image prune -f</string>
</array>
<key>StartCalendarInterval</key>
<dict>
  <key>Weekday</key><integer>0</integer>
  <key>Hour</key><integer>3</integer>
  <key>Minute</key><integer>30</integer>
</dict>
```

問題出在 `.env`：

```bash
IMMICH_VERSION=release
```

`release` 這個 tag 永遠指向**最新的正式版**，大版本也一樣。v4.0.0 一發布，週日的排程就直接拉下來了。

官方 release notes 寫「請把 `IMMICH_VERSION` 從 `v3` 改成 `v4`」，那是寫給固定大版本的人看的。用 `release` 的人什麼都不用改就升上去了。這次剛好沒有「非改不可」的項目，所以沒壞；但下次大版本如果有必須手動處理的變更，就會在半夜直接壞掉。

### 修正：固定大版本

```bash
IMMICH_VERSION=v4
```

之後自動更新只會跟 4.x 的小版本（例如 4.0.1）。v5 出來時要自己改，就有機會先看 migration guide。

## 升級後的檢查

### 版本和資料庫結構

```bash
curl -s localhost:2283/api/server/version
docker exec immich_server immich-admin schema-check
```

`schema-check` 應該回 `No schema drift detected`。

### 兩個看起來嚇人、其實沒事的 log

| 訊息 | 結論 |
|---|---|
| `Detected schema drift`，`geodata_places` 少了 index 和 primary key | 只在剛啟動時出現，是在重建地名資料表。之後 `schema-check` 正常 |
| `duplicate key value violates unique constraint "plugin_name_uq"` | v4.0.0 的已知 bug，4.0.1 修好，plugin 會自動從 2.0.1 升到 2.0.2 |

### 每日備份突然少了 100MB

升級後 Immich 的每日資料庫備份從 602MB 掉到 503MB。檔案變小不代表資料少了，要比的是**筆數**。我用這段把兩份備份裡每個表的列數算出來比對：

```bash
cnt() {
  gzip -dc "$1" | awk '/^COPY /{t=$2;n=0;next} /^\\\.$/{if(t)print t,n;t="";next} t{n++}' | sort
}
cnt immich-db-backup-<升級前>.sql.gz > before.txt
cnt immich-db-backup-<升級後>.sql.gz > after.txt
join -a1 -a2 -e0 -o0,1.2,2.2 before.txt after.txt | awk '$2!=$3'
```

結果所有表的筆數都只增不減，資料沒少。檔案變小應該是 v4 改了某些欄位的儲存格式。

## PostgreSQL 14 → 19

PostgreSQL 14 已經停止支援。v4 開始預設 PostgreSQL 19，v5 會不再支援 18 以下的版本。官方做了一個 `-upgrade` image，換上去啟動就會自動跑 `pg_upgrade`。

### 先讀升級腳本

不熟的升級工具，我習慣先讀它的腳本。image 拉下來後可以直接看：

```bash
docker pull ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade
docker run --rm --entrypoint sh ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade \
  -c 'cat /usr/local/bin/immich-docker-entrypoint.sh /usr/local/bin/major-upgrade.sh'
```

重點：

- 新的 pg19 資料建在 `<DB_DATA_LOCATION>/19/`。
- 舊的 pg14 檔案搬到 `<DB_DATA_LOCATION>/14.bak/`，**不會刪**。
- 升級前會先 `DROP EXTENSION vchord CASCADE`，因為向量索引沒辦法跨版本轉移。Immich 啟動後會自己重建。
- **entrypoint 會檢查資料目錄的檔案系統**，這就是外接 SSD 會卡住的地方。

## 資料庫放外接 SSD：會遇到什麼警告

### 警告內容

新的 entrypoint 只接受這幾種檔案系統：`ext2/ext3`、`ext4`、`xfs`、`btrfs`、`zfs`、`f2fs`、`tmpfs`。不在名單裡的，會直接停下來：

```text
PGDATA is on '<檔案系統>', which is not safe for a PostgreSQL database.
Network shares (NFS/SMB), Windows drives, and VM shared folders will corrupt your data.
Point PGDATA at local Linux storage or use a named container volume.
To bypass at your own risk, set IGNORE_DATABASE_FSTYPE=true.
```

### 為什麼外接 SSD 會被擋

在 macOS 上，Docker 容器其實跑在一台 Linux VM 裡。你在 compose 裡寫 `/Volumes/<外接碟>/...:/var/lib/postgresql/data`，這個目錄是 Docker Desktop **從 Mac 共享進 VM 的資料夾**，在容器裡看到的檔案系統叫 `fakeowner`：

```bash
docker run --rm --entrypoint sh \
  -v <外接碟>/immich/postgres:/var/lib/postgresql/data:ro \
  ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade \
  -c 'stat -f -c %T /var/lib/postgresql/data; findmnt -no FSTYPE -T /var/lib/postgresql/data'
# UNKNOWN (0x6a656a63)
# fakeowner
```

它正好屬於警告裡說的「VM shared folders」。重點是：**被擋的原因是「透過 Docker Desktop 共享進 VM」，不是「外接」**。就算資料庫放在 Mac 的內建 SSD，只要是用 bind mount 掛進去，一樣會被擋。

另外要分清楚：

| 資料 | 放外接 SSD |
|---|---|
| 照片、影片（`UPLOAD_LOCATION`） | 完全沒問題，官方甚至說可以放網路磁碟 |
| PostgreSQL 資料（`DB_DATA_LOCATION`） | 會被這個檢查擋下來 |

照片只是一般檔案，讀寫很單純。資料庫寫入時很依賴檔案系統正確處理 `fsync`、鎖定和權限，VM 共享資料夾這一層在這方面沒有保證。

### 怎麼解：兩條路

**A. 加 `IGNORE_DATABASE_FSTYPE: 'true'`，資料留在外接 SSD**

- 優點：改動最少；資料庫跟照片放在一起，不占內建 SSD。
- 缺點：略過官方的安全檢查，風險自負（見下面「潛在的問題」）。

**B. 改用 Docker named volume**

- 資料會放在 Docker VM 的虛擬磁碟裡，實際位置是 Mac 的**內建 SSD**。
- 優點：官方建議的做法；檔案系統是 VM 裡的 ext4，速度也比較快。
- 缺點：占內建 SSD；重設或移除 Docker Desktop 時，資料庫會跟著消失。
- 做法：先 `pg_dumpall` 備份，把 compose 的資料庫 volume 改成 named volume，啟動全新的 pg19，再把備份還原進去。

我選 A。理由是這個資料庫已經在同一個外接 SSD 上用 pg14 穩定跑了 15 個月，每天也有自動 SQL 備份，而且不想占內建 SSD。設定方式：

```yaml
  database:
    environment:
      POSTGRES_INITDB_ARGS: '--data-checksums'
      IGNORE_DATABASE_FSTYPE: 'true'
```

加了之後，啟動時會改成一行警告，然後繼續：

```text
[immich-docker-entrypoint] WARNING:  proceeding on unsafe filesystem 'UNKNOWN (0x6a656a63)'
```

這行之後每次啟動都會出現，屬於正常現象。

### 潛在的問題

選 A 等於接受下面這些風險。都不是一定會發生，但要知道：

**1. 資料損毀的可能**

官方擋這個，就是擔心 VM 共享資料夾沒有正確傳遞 `fsync`。平常沒事；但如果在資料庫正在寫入時**突然斷電、Docker Desktop 當掉，或 Mac kernel panic**，資料可能沒有真的寫進硬碟，PostgreSQL 重開時就可能發現資料頁壞掉。

`POSTGRES_INITDB_ARGS: '--data-checksums'` 是官方 compose 預設就有的。它不能防止損毀，但能讓 PostgreSQL 在讀到壞掉的資料頁時**報錯**，而不是默默讀出錯的資料。

**2. 外接 SSD 沒掛載就啟動**

例如 Mac 重開機時外接盒還沒認到、線被碰掉，或硬碟被退出。macOS 的 `/Volumes` 只有 root 能寫，Docker Desktop 沒辦法自己在那裡建目錄，所以通常會直接啟動失敗，而不是建一個空的資料庫。照片目錄也有 Immich 自己的 `.immich` 檢查檔，掛載不對時 server 會拒絕啟動。

但這就代表**外接 SSD 一斷，Immich 就停擺**。更危險的是資料庫正在寫入時斷線，結果就跟第 1 點一樣。外接盒的線要固定好，也不要在 Immich 執行中退出硬碟。

**3. 備份跟資料在同一顆硬碟上**

Immich 內建的每日資料庫備份，預設存在 `UPLOAD_LOCATION/backups`，也就是**同一顆外接 SSD**。這顆 SSD 壞掉的話，資料庫、照片和備份會一起沒了。至少要把照片和 `backups/` 再複製一份到別的地方（另一顆硬碟、NAS 或雲端）。

**4. 效能比較差**

資料要經過 Docker Desktop 的檔案共享層，再到外接 SSD，比 VM 內部的 ext4 慢。Immich 一般使用感覺不太出來，但重建索引、大量匯入時會比較明顯。

**5. 不要讓 Time Machine 或同步軟體直接碰資料庫目錄**

直接複製一個正在運作的 PostgreSQL 目錄，拿到的多半是不一致的狀態，還原後不一定能用。我的 Time Machine 已經排除了 `postgres/` 這個資料夾，資料庫的備份一律以 SQL dump 為準。檢查方法：

```bash
tmutil isexcluded <外接碟>/immich/postgres
# [Excluded] ...
```

### 降低風險的做法

| 風險 | 做法 |
|---|---|
| 寫到一半斷電或當機 | 保留 `--data-checksums`；可以考慮加 UPS |
| 外接 SSD 斷線 | 線材和外接盒固定好；不要在 Immich 執行中退出硬碟 |
| 備份跟資料在同一顆 | 每日 SQL 備份和照片再複製到另一個地方 |
| 升級出事 | 升級前一定做 SQL dump 和資料目錄完整複製兩份備份（見下面步驟） |

## 升級步驟

**1. 停服務，做兩份備份**

```bash
cd <immich-app>
docker compose stop immich-server immich-machine-learning

# 第一份：SQL 備份（資料庫還開著）
docker exec immich_postgres pg_dumpall -U postgres --clean --if-exists \
  | gzip > <備份資料夾>/pg14-dumpall.sql.gz
gzip -dc <備份資料夾>/pg14-dumpall.sql.gz | tail -3   # 結尾要有 dump complete

# 第二份：停資料庫後，完整複製資料目錄
docker compose stop database redis
cp -Rp <外接碟>/immich/postgres <備份資料夾>/postgres-pg14
diff -rq <外接碟>/immich/postgres <備份資料夾>/postgres-pg14 && echo IDENTICAL
```

**2. 改 `docker-compose.yml`**

```diff
   immich-server:
     volumes:
       - ${UPLOAD_LOCATION}:/data
+      - <外接碟>/immich-cache:/cache
       - /etc/localtime:/etc/localtime:ro

   redis:
-    image: docker.io/valkey/valkey:8-bookworm@sha256:...
+    image: docker.io/valkey/valkey:9@sha256:...
     healthcheck:
-      test: redis-cli ping || exit 1
+      test: redis-cli ping | grep -q PONG || exit 1

   database:
-    image: ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0@sha256:...
+    image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade
     environment:
       POSTGRES_INITDB_ARGS: '--data-checksums'
+      IGNORE_DATABASE_FSTYPE: 'true'
```

- `/cache` 是 v4 建議新增的掛載，之後會放反查地名的資料。官方範例是 `./cache`，我一樣改放外接 SSD。
- Valkey 9 和新的健康檢查，是照官方 v4 的 compose 一起換的。

**3. 只啟動資料庫，看升級 log**

```bash
docker compose up -d database
docker logs -f immich_postgres
```

成功的 log 長這樣。我的資料庫約 2.5GB，整個升級不到一分鐘：

```text
[immich-docker-entrypoint] WARNING:  proceeding on unsafe filesystem 'UNKNOWN (0x6a656a63)'
[major-upgrade] LOG:  Upgrading PostgreSQL 14 in /var/lib/postgresql/data to 19 in /var/lib/postgresql/data/19
[major-upgrade] LOG:  Initializing the new cluster
[major-upgrade] LOG:  Dropping the vchord and pgvecto.rs extensions
[major-upgrade] LOG:  Transferring 14 -> 19
[major-upgrade] LOG:  Committing the new cluster
[major-upgrade] LOG:  Archived old cluster to /var/lib/postgresql/data/14.bak
[major-upgrade] LOG:  Major upgrade 14 -> 19 complete
[major-upgrade] WARNING:  This image is only for upgrading PostgreSQL: switch to the same tag without -upgrade
```

**4. 換回一般 image，全部啟動**

```bash
sed -i '' 's|19-vectorchord1.5.0-upgrade|19-vectorchord1.5.0|' docker-compose.yml
docker compose up -d
```

一般 image 也有同樣的檔案系統檢查，所以 `IGNORE_DATABASE_FSTYPE` 要繼續留著。Immich 啟動時會自動重建 `clip_index` 和 `face_index`，十萬筆左右只花幾秒。

**5. 驗證**

```bash
docker exec immich_postgres psql -U postgres -d immich -At \
  -c "show server_version" \
  -c "select extname||' '||extversion from pg_extension where extname in ('vchord','vector')" \
  -c "select count(*) from asset"
docker exec immich_server immich-admin schema-check
```

預期看到 PostgreSQL `19.x`、`vchord 1.5.0`，照片筆數跟升級前差不多（只會多不會少），`schema-check` 沒有 drift。

### 注意：別用舊的 digest

v4 migration guide 早期貼的 `-upgrade` image 帶了一個 sha256 digest，那個版本有 bug，在 PG18 的目錄結構下會建出一個空的資料庫（[#34219](https://github.com/immich-app/immich/issues/34219)）。現在 guide 已經改成直接用 tag，照抄之前確認一下。

## 萬一要退回 pg14

升級腳本在 log 裡有寫退回方法：

1. 停掉所有容器。
2. 刪掉 `<DB_DATA_LOCATION>/19/`。
3. 把 `<DB_DATA_LOCATION>/14.bak/` 裡的東西全部搬回 `<DB_DATA_LOCATION>/`。
4. compose 的 database image 換回原本的 pg14 image。

如果連 `14.bak` 都有問題，還有步驟 1 做的兩份備份可以用。

### 什麼時候可以刪舊資料

我的做法是等兩個條件都滿足：

- 隔天 Immich 的每日備份檔名出現 `pg19`（例如 `immich-db-backup-<日期>-v4.0.1-pg19.0.sql.gz`）。
- 用了一兩天，搜尋、人臉、相簿都正常。

之後再刪 `14.bak/` 和手動做的備份，大約可以省下 5GB。

## v4.0.1 的補充

v4.0.1 的 release notes 補了一個 v4 漏寫的 breaking change：**VectorChord 最低要求 0.4**。還在用 0.3 舊 image 的人要先換資料庫 image。確認自己的版本：

```bash
docker exec immich_postgres psql -U postgres -d immich -At \
  -c "select extname, extversion from pg_extension where extname='vchord'"
```

照這篇升到 `19-vectorchord1.5.0` 的話，會是 `1.5.0`，不受影響。

## 重點整理

- `IMMICH_VERSION=release` 會自動跳大版本，改成固定的 `v4`。
- PostgreSQL 19 用官方 `-upgrade` image 就能原地升級，舊資料會留在 `14.bak`。
- 在 macOS Docker Desktop 上用 bind mount 放資料庫（不管是外接還是內建 SSD），檔案系統都是 `fakeowner`，會被擋；要嘛加 `IGNORE_DATABASE_FSTYPE: 'true'`，要嘛改用 named volume。
- 選擇放外接 SSD，就要接受斷電損毀、硬碟斷線、備份同碟的風險；至少把每日備份複製到另一個地方。
- 升級前一定做 SQL dump 和資料目錄複製兩份備份。

## 給 AI agent 的 prompt

````markdown
幫我把 Docker Compose 部署的 Immich 資料庫從 PostgreSQL 14 升級到 19。

## 規則
- 每一步做完都要檢查，檢查沒過就停下來告訴我，不要往下做。
- 不要刪除任何資料目錄或備份；舊資料的清理由我決定。
- 指令輸出裡如果有密碼或 API key，回報時要遮掉。
- 改 docker-compose.yml 之前，先把原檔備份。

## 1. 事前檢查
- 確認 Immich 版本是 v4 以上：`curl -s localhost:2283/api/server/version`
- 確認目前資料庫是 PostgreSQL 14：`docker exec immich_postgres psql -U postgres -At -c "show server_version"`
- 讀 .env 的 DB_DATA_LOCATION，在容器裡跑 `stat -f -c %T` 看資料目錄的檔案系統。
  - 如果是 fakeowner 或其他不在官方名單（ext4、xfs、btrfs、zfs、f2fs、tmpfs）的檔案系統，停下來問我要加 IGNORE_DATABASE_FSTYPE 還是改用 named volume，並說明兩者的風險。
- 檢查：版本、檔案系統類型都已回報給我。

## 2. 備份
- `docker compose stop immich-server immich-machine-learning`
- `pg_dumpall -U postgres --clean --if-exists | gzip` 存到 DB_DATA_LOCATION 以外的資料夾。
- 檢查：dump 檔結尾有 `PostgreSQL database cluster dump complete`。
- `docker compose stop database redis`，用 `cp -Rp` 完整複製資料目錄。
- 檢查：`diff -rq` 原目錄和複本沒有差異。

## 3. 修改 compose
- database image 改成 `ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade`（不要帶 sha256 digest）。
- 如果我同意略過檔案系統檢查，在 database 的 environment 加 `IGNORE_DATABASE_FSTYPE: 'true'`。
- 檢查：`docker compose config -q` 沒有錯誤，並把 diff 給我看。

## 4. 執行升級
- `docker compose up -d database`，追蹤 `docker logs immich_postgres`。
- 檢查：log 出現 `Major upgrade 14 -> 19 complete` 和 `database system is ready to accept connections`。出現 FATAL 或 die 就停下來。

## 5. 換回一般 image 並啟動全部服務
- image 改成同 tag 但不帶 `-upgrade`，然後 `docker compose up -d`。
- 檢查：所有容器 healthy；`curl localhost:2283/api/server/ping` 回 pong。

## 6. 驗證資料
- 查 server_version、vchord 版本、asset 筆數、`immich-admin schema-check`。
- 檢查：版本是 19.x；asset 筆數不少於升級前；沒有 schema drift；server log 有重建 clip_index 和 face_index。

## 7. 回報
- 列出：升級前後版本、資料筆數比較、備份檔位置、`14.bak` 位置，以及退回 pg14 的步驟。
````
