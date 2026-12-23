---
title: "Immich 上傳大影片一直失敗：用 Tailscale 直連繞過 Cloudflare 100MB 限制"
description: "iPhone Immich App 傳影片一直逾時，查出 Cloudflare 免費方案擋 100MB、App 本機網址設錯、Docker 記憶體不足三個原因，最後用區網加 Tailscale 直連解決"
date: 2026-12-23T15:14:00+08:00
slug: "immich-large-video-upload-tailscale"
draft: false
tags:
  - Immich
  - Tailscale
  - Cloudflare
  - Docker
categories:
  - Mac
---

iPhone 上的 Immich App 一直跳上傳失敗，而且失敗的幾乎都是影片。查到最後是三個原因疊在一起，其中最關鍵的是 **Cloudflare 免費方案單次上傳最多 100MB**。解法是不讓大檔案經過 Cloudflare：在家走區網，外出走 Tailscale 直連。

## 症狀

Immich App 的「上傳詳細資訊」裡一排紅字，全是 MOV：

```text
NSErrorClientException: The request timed out.
[domain=NSURLErrorDomain, code=-1001], uri=https://<immich 網域>/api/assets
```

- `-1001` 是 iOS 的**請求逾時**：手機送出上傳後等太久，自己放棄了。
- `/api/assets` 是 Immich 接收上傳的 API。
- 伺服器那端也對得上：Cloudflare Tunnel 的 log 在同一時間記到 `Incoming request ended abruptly: context canceled`，表示另一端（手機）中途取消。

所以伺服器沒有拒絕，是傳不完。

## 我的環境

| 項目 | 內容 |
|---|---|
| 主機 | Mac mini（Apple Silicon，24GB） |
| Immich | Docker Desktop，官方 `docker-compose.yml` |
| 對外連線 | Cloudflare Tunnel（免費方案），`https://<immich 網域>` |
| 手機 | iPhone，Immich App 開背景備份 |

## 原因 1：Cloudflare 免費方案單次上傳上限 100MB

這是 Cloudflare 官方文件寫明的，所有經過 Cloudflare proxy 的網域都一樣，Tunnel 也不例外：

| 方案 | 單次上傳上限 |
|---|---|
| Free | 100 MB |
| Pro | 100 MB |
| Business | 200 MB |
| Enterprise | 可調到 5 GB |

付費升到 Pro 也沒用。iPhone 拍的影片長一點就超過 100MB，**這些檔案透過 Cloudflare 永遠傳不上去**。就算沒超過，大檔案繞一圈 Cloudflare 傳很久，也容易碰到逾時。

那 Immich 自己能不能把檔案切小？v4 伺服器端已經支援分段續傳，但手機 App 的分段上傳 PR 還沒合併，而且 PR 寫明 **iOS 背景上傳仍然整個檔案一次送**。短期內只能從網路路徑下手。

## 原因 2：App 的「本機網路」網址設錯了

Immich App 有「自動 URL 切換」（設定 → 網路）：連到指定的 Wi-Fi 時用本機網址，其他時候用外部網址。我的設定長這樣：

| 欄位 | 原本 | 應該是 |
|---|---|---|
| Wi-Fi 名稱 | 家裡的 SSID | 不變 |
| 本機網路的伺服器端點 | `https://<immich 網域>/api` | `http://<Mac mini 區網 IP>:2283` |

本機網址填的是 Cloudflare 網址。功能有開，但在家上傳還是走：

```text
iPhone → 家裡路由器 → 網際網路 → Cloudflare → Tunnel → 回到家裡的 Mac mini
```

明明手機和 Mac mini 在同一個區網，卻繞出去又繞回來，還吃到 100MB 的限制。

注意幾點：

- 用 `http`，不是 `https`。區網直連 Mac mini 沒有憑證。
- 結尾不用加 `/api`，App 會自己補。
- Mac 的防火牆要允許 Docker 連入（系統設定 → 網路 → 防火牆 → 選項）。
- 先用手機 Safari 開 `http://<Mac mini 區網 IP>:2283/api/server/ping`，看到 `{"res":"pong"}` 就代表通了。

## 原因 3：Docker VM 記憶體不夠，Immich 一直被 OOM 砍掉

Tunnel 的 log 裡還有另一種錯誤，每次持續一兩分鐘：

```text
Unable to reach the origin service. The service may be down or it may not be
responding to traffic from cloudflared: EOF
```

這段時間不管檔案大小都會失敗。奇怪的是容器沒有重啟紀錄，Mac 也沒睡眠。最後是看 **Docker VM 裡的 kernel log** 才找到：

```bash
docker run --rm --privileged --pid=host alpine \
  nsenter -t 1 -m -- dmesg -T | grep 'Killed process'
```

```text
[Mon Dec  7 04:12:07 2026] Out of memory: Killed process 809 (immich) anon-rss=1211956kB
[Tue Dec  8 06:47:01 2026] Out of memory: Killed process 17492 (immich) anon-rss=872352kB
[Sun Dec 13 02:16:14 2026] Out of memory: Killed process 23782 (immich) anon-rss=1060348kB
...
```

Docker Desktop 的 VM 只配了 **2.5GB**，swap 也快滿了。兩週內 Immich 被砍了 11 次，每一次都跟 Tunnel 斷線的時間對得上。程序被砍後 Immich 會自己拉起來，所以 `docker ps` 看起來一直是 Up，很難發現。

**修正**：Docker Desktop → Settings → Resources → Memory 調到 6GB。改完後 VM 的 swap 從 864MB 降到 0。

> 要用指令改的話，是 `~/Library/Group Containers/group.com.docker/settings-store.json` 裡的 `MemoryMiB`。要先 `docker desktop stop` 再改、改完 `docker desktop start`，不然 Docker 關閉時可能把舊值寫回去。

## 解法：在家走區網，外出走 Tailscale 直連

在家的問題靠原因 2 的修正解決。外出時呢？Cloudflare 的 100MB 還在，所以要讓手機**不經過 Cloudflare**，直接連回家裡的 Mac mini。我本來就有在用 Tailscale，正好派上用場。

### 為什麼 Tailscale 可以

Tailscale 是建立在 WireGuard 上的私人 VPN。手機和 Mac mini 加入同一個 tailnet 後，各自拿到一個 `100.x.y.z` 的位址，能直接互連：

- **沒有上傳大小限制**：Tailscale 只是轉送封包，不像 Cloudflare 那樣代理 HTTP 請求。
- **多半是點對點直連**：在 Mac mini 上跑 `tailscale status`，看到手機那行是 `active; direct`，表示沒經過 Tailscale 的中繼伺服器。
- **不用在路由器開 port**，家裡的 IP 也不會暴露。

### 設定步驟

**1. 確認 Mac mini 的 Tailscale 位址**

```bash
tailscale ip -4
# 100.x.y.z

tailscale status --json | python3 -c 'import json,sys; print(json.load(sys.stdin)["Self"]["DNSName"])'
# <主機名稱>.<tailnet>.ts.net.
```

macOS 上如果沒有 `tailscale` 指令，路徑是 `/Applications/Tailscale.app/Contents/MacOS/Tailscale`。

**2. 確認透過 Tailscale 連得到 Immich**

```bash
curl http://<Mac mini 的 Tailscale IP>:2283/api/server/ping
# {"res":"pong"}
```

Docker 的 `ports: '2283:2283'` 預設綁在所有網路介面上，Tailscale 的介面也包含在內，不用額外設定。

**3. 設定 Immich App**（設定 → 網路 → 自動 URL 切換）

| 區塊 | 內容 |
|---|---|
| 本機網路 | Wi-Fi：家裡的 SSID<br>伺服器端點：`http://<Mac mini 區網 IP>:2283` |
| 外部網路（第 1 個） | `http://<Mac mini 的 Tailscale IP>:2283` |
| 外部網路（第 2 個） | `https://<immich 網域>` |

外部網路清單是**由上往下試，用第一個連得到的**：

- Tailscale 有開：用第 1 個，沒有大小限制。
- Tailscale 沒開：100.x 連不到，自動改用第 2 個 Cloudflare 當備援。

位址填 IP 比填 MagicDNS 名稱保險，因為後者要 iPhone 的 Tailscale 有開 DNS 功能。

**4. iPhone 的 Tailscale 打開 On Demand**

在 Tailscale App 裡設定「按需連線」：家裡的 Wi-Fi 不連，其他網路自動連。出門就不用記得手動開 VPN。

**5. 測試**

關掉 Wi-Fi、用行動網路，然後：

1. Safari 開 `http://<Mac mini 的 Tailscale IP>:2283/api/server/ping`，應該看到 `{"res":"pong"}`。
2. Immich App 的網路設定頁最上方「目前的伺服器位址」應該顯示 Tailscale 的網址。
3. 到「上傳詳細資訊」重試失敗的影片。

### 結果

| 情境 | 走哪裡 | 上傳上限 |
|---|---|---|
| 在家 | 區網直連 | 無 |
| 外出，Tailscale 有開 | Tailscale 直連 | 無 |
| 外出，Tailscale 沒開 | Cloudflare Tunnel | 100MB |

改完之後在外面用 Tailscale 上傳大影片，完全正常。Cloudflare 的網址還是留著，給瀏覽器開網頁版和分享相簿連結用，這些用途不會碰到 100MB。

## 其他可以超過 100MB 的做法

| 做法 | 說明 |
|---|---|
| Tailscale（我用的） | 免費、設定簡單。要分享給家人用，對方手機也要裝 |
| 路由器內建 VPN（WireGuard 等） | 不靠第三方服務，但要自己在路由器設定 |
| Cloudflare 升級方案 | Pro 還是 100MB，Business 才 200MB，不划算 |
| 自架 VPS 跑 frp 等反向代理 | 可以拿掉上限，但要月費和自己維護 |
| 路由器開 port forward | 沒有上限，但家裡 IP 直接暴露在網路上，還要自己處理 HTTPS，不建議 |

## 重點整理

- iPhone 上傳出現 `-1001` 逾時，先檢查 App 的**本機網址有沒有填成外部網址**。
- Cloudflare Free 和 Pro 單次上傳都只有 100MB，大影片要走不經過 Cloudflare 的路徑。
- 外出用 Tailscale 直連，App 的外部網路清單把 Tailscale 放第一、Cloudflare 放第二。
- 容器看起來一直 Up 卻偶爾連不到，去看 Docker VM 的 `dmesg`，可能是 OOM。Docker Desktop 預設的記憶體對 Immich 來說太少。
