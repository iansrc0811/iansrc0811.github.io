---
title: "在 Apple Silicon Mac 上安裝 Home Assistant OS 的正確方式"
description: "用 UTM 加上 HAOS 的 ARM64 映像，原生虛擬化，開機只要 24 秒"
date: 2026-12-17T17:00:00+08:00
draft: false
tags:
  - Home Assistant
  - UTM
  - M1
  - HomeKit
categories:
  - Mac
---

想在家裡的 Mac mini 上跑 Home Assistant，網路上最常見的教學是「下載 OVA 映像，用虛擬機開起來」。但如果你的 Mac 是 Apple Silicon（M1 之後的機種），**照這樣做會裝到 x86 版**，虛擬機只能用模擬的方式跑，又慢又不穩。

這篇整理在 Apple Silicon Mac 上安裝 Home Assistant OS（HAOS）的正確方式。

## 先搞清楚：要用哪個映像

| 映像 | 架構 | 在 Apple Silicon 上 |
|---|---|---|
| `haos_ova-<版本>.qcow2` / `.vmdk` | x86-64 | ❌ 只能模擬，每條指令都要即時翻譯 |
| `haos_generic-aarch64-<版本>.qcow2` | ARM64 | ✅ 用 Apple Hypervisor 原生執行 |

很多教學叫你下載的 OVA 是 x86 版。UTM 選「模擬」照樣開得起來，表面上看不出問題，所以很容易裝錯。我自己實際比較過兩種：

| | x86（模擬） | ARM64（虛擬化） |
|---|---|---|
| 開機到有網路 | 6 分多鐘 | 24 秒 |
| VM 內的 load average | 約 1.8 | 約 0.2 |
| 長時間運作 | 連跑兩個多月後卡死 | 穩定 |

## 為什麼用 HAOS，而不是 Docker 版

HA 也有 Container 版，可以跑在 Docker Desktop 上，記憶體用得比較少。但在 Mac 上有一個很大的限制：**區網的自動發現功能不能用**。

- Docker Desktop 的容器跑在 Mac 裡的一台 Linux VM，透過 NAT 上網。容器可以主動連出去，也可以用 `-p` 開 port，但 **mDNS、SSDP 這類多播封包出不了那台 VM**。
- 就算開 `network_mode: host`，這裡的 host 也是那台 Linux VM，不是 Mac。
- Tailscale 也幫不上忙，它只傳單播，不轉送 mDNS。

影響最大的是 **HomeKit Bridge**：iPhone 和 HomePod 靠 mDNS（Bonjour）廣播找到橋接器，收不到廣播就會變成「無回應」。其他像 Chromecast、部分裝置的自動發現也一樣。另外，Container 版沒有 add-on，USB dongle（Zigbee、Z-Wave）也無法直通。

如果你跟我一樣，要用 HomeKit 在 iPhone 上控制冷氣、除濕機，就用 HAOS。

## 安裝步驟

### 1. 安裝 UTM

到 [UTM 官網](https://mac.getutm.app/) 下載，或用 Homebrew：

```bash
brew install --cask utm
```

### 2. 下載 ARM64 映像

到 [HAOS releases](https://github.com/home-assistant/operating-system/releases) 下載最新的 `haos_generic-aarch64-<版本>.qcow2.xz`，比對頁面上的 sha256 後解壓縮。注意有些版本只發給 Raspberry Pi，裡面沒有 generic-aarch64，遇到的話往前找上一個版本：

```bash
shasum -a 256 haos_generic-aarch64-<版本>.qcow2.xz
xz -d haos_generic-aarch64-<版本>.qcow2.xz
```

### 3. 在 UTM 建 VM

1. 新增虛擬機，選「**虛擬化**」（Virtualize），**不要選「模擬」**
2. 作業系統選「其他」（Other）
3. 開機 ISO 選「略過」（Skip ISO boot），之後再接上磁碟
4. 記憶體 1.5GB～2GB，CPU 2 核心。我的 HA 實際用約 0.9GB
5. 建好後進設定：
   - 「磁碟機」刪掉預設的空磁碟，**匯入**剛才解壓縮的 qcow2，介面選 VirtIO
   - 「網路」模式選**橋接**（Bridged），介面選 Mac 實際連網的那張卡（Wi-Fi 通常是 `en1`，有線網路通常是 `en0`）
   - UEFI 開機保持開啟（預設值）

橋接模式很重要：VM 會直接拿到一個區網 IP，跟家裡其他裝置在同一個網段，mDNS 才送得出去。

也可以用 AppleScript 一次建好：

```applescript
tell application "UTM"
  set img to POSIX file "/path/to/haos_generic-aarch64.qcow2"
  make new virtual machine with properties {backend:qemu, configuration:{name:"HAOS", architecture:"aarch64", memory:1536, cpu cores:2, drives:{{source:img}}, network interfaces:{{mode:bridged, host interface:"en1"}}}}
end tell
```

建完可以確認設定裡的 `hypervisor` 是 `true`，代表是原生虛擬化。

### 4. 第一次開機

開機後 VM 會從路由器拿到 IP，接著在背景下載 HA Core，大約幾分鐘。這段期間打開 `http://homeassistant.local:8123`（或 VM 的 IP）就會看到初始設定頁。

如果是從其他 HA 搬過來，初始設定頁可以直接選「**從備份還原**」。HA 的備份跟 CPU 架構無關，x86 上做的備份也能還原到 ARM64。

### 5. 給 VM 一個固定 IP

在路由器的 DHCP 設定裡，用 VM 的 MAC 位址保留一個固定 IP。之後不管是 Cloudflare Tunnel、反向代理，還是手機 App 的連線位址，都不用再改。

VM 的 MAC 在 UTM 的網路設定裡看得到，也可以自己指定。

### 6. 開機自動啟動

Mac 重開機後要自動開 VM，可以放一個 LaunchAgent 到 `~/Library/LaunchAgents/`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>local.utm.haos-autostart</string>
    <key>RunAtLoad</key>
    <true/>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/osascript</string>
        <string>-e</string>
        <string>tell application "UTM" to start virtual machine named "HAOS"</string>
    </array>
</dict>
</plist>
```

VM 名稱要跟 UTM 裡的一致，之後改名的話記得一起改。

## 注意事項

- **螢幕鎖定時，UTM 不回應 AppleScript**。遠端用 `osascript` 或 `utmctl` 操作 UTM 時，指令會直接卡住，嚴重時 UTM 會死結，只能結束重開。要遠端操作，得先解鎖螢幕。
- **不要讓兩台 VM 用同一個 MAC 同時開機**。如果搬遷時讓新 VM 沿用舊的 MAC（這樣固定 IP 就不用改），舊的 VM 記得改名、改 MAC，免得不小心點開時兩台搶同一個 IP。
- **反向代理的 `trusted_proxies` 要在 UI 改**。HA 2026.9 之後，`http:` 的設定改到「設定 → 系統 → 網路」裡，YAML 寫的會被忽略。
- **SSH 主機金鑰**：重裝或換 VM 後，用 SSH add-on 連線前要先 `ssh-keygen -R <HA IP>`。
- **安裝完記得升級**。初始設定完成後，到「設定 → 系統 → 更新」把 HA 升到最新版。

## 給 AI agent 的安裝 prompt

如果你有用 Claude Code 這類可以在終端機執行指令的 AI agent，可以把下面這段整個複製給它，讓它幫你裝。prompt 裡寫了每一步怎麼檢查，也寫了哪些事要先問你。

````markdown
請在這台 Mac 上用 UTM 安裝 Home Assistant OS（HAOS）的 ARM64 版。依照下面的步驟做，每一步都要實際執行檢查指令，確認通過才進下一步。任何一步失敗就停下來，告訴我卡在哪裡和錯誤訊息，不要自己繞過。

## 規則
- 不要用 sudo。需要管理員權限的事告訴我，讓我自己做。
- 不要動 UTM 裡已經存在的其他虛擬機（不要啟動、停止、修改或刪除）。
- 不要修改路由器設定，固定 IP 由我自己設。
- UTM 要用 AppleScript（osascript）操作。如果 osascript 超過 30 秒沒回應，多半是 Mac 螢幕鎖定了：停下來請我解鎖，不要一直重試，也不要強制結束 UTM。
- HA 的初始設定（建立帳號、密碼）由我自己在瀏覽器完成，你不要代填。

## 1. 事前檢查
- `uname -m` 必須是 `arm64`。如果是 `x86_64`，代表這是 Intel Mac，這份流程不適用，停下來告訴我。
- `df -h ~` 確認至少有 40GB 可用空間。
- `sysctl -n hw.memsize` 確認總記憶體，VM 要分 2GB 出去。
- 檢查 `/Applications/UTM.app` 是否存在。沒有的話，先問我要不要用 `brew install --cask utm` 安裝。
- 用 `route get default | awk '/interface/{print $2}'` 找出 Mac 目前連網的網路介面（例如 en0 或 en1），後面橋接網路要用。

## 2. 下載映像
- 建一個空的工作目錄，例如 `~/haos-install`。
- 找出最新一個「有 generic-aarch64 映像」的正式版。不要直接用 `releases/latest`，因為有些版本只發給 Raspberry Pi，裡面沒有 generic-aarch64：
  ```bash
  curl -s 'https://api.github.com/repos/home-assistant/operating-system/releases?per_page=20' \
    | jq -r '[.[] | select(.prerelease|not) | select(any(.assets[]; .name|test("^haos_generic-aarch64-.*\\.qcow2\\.xz$")))][0]
             | .tag_name, (.assets[] | select(.name|test("^haos_generic-aarch64-.*\\.qcow2\\.xz$")) | .digest, .browser_download_url)'
  ```
  輸出依序是版本、sha256、下載網址。
- 下載 `haos_generic-aarch64-<版本>.qcow2.xz`。注意是 **generic-aarch64**，不是 ova（ova 是 x86 版）。
- 比對 checksum：用 `shasum -a 256` 算出的值，必須跟上面的 sha256 一致，不一致就停下來。
- 用 `xz -d` 解壓縮，得到 .qcow2 檔。

## 3. 建立虛擬機
用 AppleScript 建立，名稱叫 `HAOS`（如果已經有同名的虛擬機，先問我要用什麼名稱）：

```applescript
tell application "UTM"
  set img to POSIX file "<qcow2 的絕對路徑>"
  make new virtual machine with properties {backend:qemu, configuration:{name:"HAOS", architecture:"aarch64", memory:2048, cpu cores:2, drives:{{source:img}}, network interfaces:{{mode:bridged, host interface:"<步驟 1 找到的網路介面>"}}}}
end tell
```

檢查：用 `tell application "UTM" to get configuration of virtual machine named "HAOS"` 讀回設定，必須同時符合：
- `architecture:aarch64`
- `hypervisor:true`（代表原生虛擬化。如果是 false，代表在模擬，停下來告訴我）
- `uefi:true`
- 網路 `mode:bridged`，`host interface` 是步驟 1 找到的介面
- 記下網路介面的 `address`（MAC 位址），最後要回報給我

## 4. 開機並確認網路
- `tell application "UTM" to start virtual machine named "HAOS"`
- 每 5 秒檢查一次，最多等 10 分鐘：
  - `arp -an` 裡出現步驟 3 記下的 MAC，對應的就是 VM 的 IP（注意 arp 顯示的 MAC 可能省略前導 0）
  - `curl -s -o /dev/null -w '%{http_code}' http://<VM IP>:8123/` 回 200 或 302
- 第一次開機會在背景下載 HA Core，8123 一開始可能先轉到「準備中」的頁面，這是正常的。繼續等到 `http://<VM IP>:8123/api/onboarding` 回傳 JSON。

## 5. 確認 mDNS 正常
- 執行 `dns-sd -B _home-assistant._tcp local.` 約 5 秒後中斷，輸出裡必須看得到 Home Assistant。看得到就代表區網的自動發現和 HomeKit 都能正常運作。
- 也確認 `curl -s -o /dev/null -w '%{http_code}' http://homeassistant.local:8123/` 有回應。

## 6. 設定開機自動啟動
- 建立 `~/Library/LaunchAgents/local.utm.haos-autostart.plist`，RunAtLoad 為 true，執行：
  `/usr/bin/osascript -e 'tell application "UTM" to start virtual machine named "HAOS"'`
- 用 `plutil -lint` 檢查格式。
- 不需要現在載入，下次登入時會自動生效。

## 7. 回報
用條列告訴我：
- HAOS 版本、VM 的 IP、MAC 位址
- 每一項檢查的結果（通過／失敗）
- 我接下來要做的事：
  1. 打開 `http://<VM IP>:8123` 完成初始設定（或選「從備份還原」）
  2. 在路由器用這個 MAC 保留固定 IP
  3. 初始設定完成後，到「設定 → 系統 → 更新」升到最新版
````
