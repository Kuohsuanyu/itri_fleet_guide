# 車隊系統使用說明

給管理車輛的同事看的。照著做就能加車、看狀態、收通知,不需要懂程式。

> 目前是初步設想,只用模擬車測過,還沒有裝到真的車上。
>
> 通訊架構、機櫃、IPC／PC、預計採購:[硬體與採購規劃](hardware/README.md)

## 目錄

1. [四個程式倉庫各放什麼](#1-四個程式倉庫各放什麼)
2. [資料怎麼走](#2-資料怎麼走)
3. [同事加入](#3-同事加入)
4. [新增一台車](#4-新增一台車)
5. [手機看狀態、收通知](#5-手機看狀態收通知)
6. [歷史資料與保留時間](#6-歷史資料與保留時間)
7. [車子連不上](#7-車子連不上)
8. [同事離職、車子遺失](#8-同事離職車子遺失)
9. [第一次架設(管理者)](#9-第一次架設管理者)
10. [不可以放進 GitHub 的東西](#10-不可以放進-github-的東西)

---

## 1. 四個程式倉庫各放什麼

| 倉庫 | 內容 | 誰會用到 |
|---|---|---|
| **itri_fleet_guide** | 這份說明 | 所有人 |
| [itri_fleet_server](https://github.com/Kuohsuanyu/itri_fleet_server) | 車隊連結:接收車輛資料、登記車輛、發出警報 | 維護伺服器的人 |
| [itri_fleet_database](https://github.com/Kuohsuanyu/itri_fleet_database) | 資料庫:資料表、保留時間、查詢 | 要查歷史或改保留時間的人 |
| [itri_fleet_dashboard](https://github.com/Kuohsuanyu/itri_fleet_dashboard) | 儀表板:網頁畫面與手機 App | 要改畫面的人 |
| [itri_fleet_agent](https://github.com/Kuohsuanyu/itri_fleet_agent) | 車端程式:裝在 Jetson 或樹莓派上 | 處理車輛的人 |

## 2. 資料怎麼走

```
車子的 ROS 2 / MQTT  →  車端程式  →  Tailscale 加密連線  →  公司的伺服器  →  儀表板、手機通知
                                                              └→  資料庫
```

- 資料存在公司自己的電腦,不放在雲端。
- 斷線時車子會先存在自己的硬碟,最多 7 天或 200 MB,連回來自動補傳。
- 這套系統只看不控制,不會對車子發出任何指令。

## 3. 同事加入

每個人用**自己的帳號**,不要共用。

**管理者:** 開 [Tailscale 的 Users 頁](https://login.tailscale.com/admin/users),產生邀請連結傳給同事。

**同事:**

1. 開啟邀請連結,用自己的 Google、GitHub 或 Microsoft 帳號登入。
2. 在手機或電腦安裝 Tailscale,用同一個帳號登入。
3. 開啟管理者給的儀表板網址,輸入儀表板密碼。密碼請當面或用私訊給,不要寫在這裡。

## 4. 新增一台車

**管理者:**

1. 儀表板選單 → **「加車」**,填車名,按「產生金鑰」。
2. 把金鑰傳給裝車的同事。一台車一把,只能用一次,預設 30 分鐘內有效。

**裝車的同事:** 底盤程式開著,在車子的電腦執行:

```bash
git clone https://github.com/Kuohsuanyu/itri_fleet_agent.git
bash itri_fleet_agent/setup.sh
```

1. 畫面列出全部 ROS topic。輸入編號挑選(例如 `1,3,5-8`),或輸入 `all` 全部傳。
2. 貼上金鑰。中間會問車子電腦的 sudo 密碼。
3. 出現 **「✓ 連結成功」** 和最近幾筆資料就完成了。

**管理者:** 不需要的 topic 不用請同事重選。管理頁 → 那台車的「設定」→「要接收哪些 topic」,只勾重要的。

電量、速度、急停、驅動板是自動判斷的。判斷錯了,在同一個「設定」頁修改,同車型的車可以一起套用。

裝車時卡住的話,先看車端程式的
[可能遇到的困難](https://github.com/Kuohsuanyu/itri_fleet_agent#可能遇到的困難)。

## 5. 手機看狀態、收通知

| 頁面 | 用途 |
|---|---|
| **燈號** | 簡易。每台車一個燈:紅 = 需要處理、黃 = 注意、綠 = 正常、灰 = 離線 |
| **點一台車** | 詳細。目前的問題、全部 topic、趨勢圖、最近的事件,除錯用 |

1. 手機開著 Tailscale,用 https 開頭的儀表板網址打開。http 開頭的不能開通知。
2. iPhone:用 Safari 按「分享」→「加入主畫面」,再從主畫面打開(iOS 16.4 以上)。
   Android:用 Chrome 選單的「加到主畫面」。
3. 按「開啟通知」。點通知會直接打開那台車的詳細頁。

| 預設會通知的情況 | 條件 |
|---|---|
| 車輛離線或停止回報 | 超過 60 秒 |
| 嚴重錯誤 | 急停、驅動板離線、馬達警報等 |
| 電量低 | 低於 20% |

條件可以在管理頁的「預警」修改。

## 6. 歷史資料與保留時間

管理頁的「Topic」選一台車,按「圖表」看趨勢,按「下載 CSV」取得檔案。
下載網址可以貼給同事,對方要在 Tailscale 內而且登入過儀表板才打得開。

| 資料多舊 | 保留什麼 |
|---|---|
| 31 天內 | 完整資料 |
| 31 天到 1 年 | 每 10 分鐘一筆的平均、最小、最大值 |
| 超過 1 年 | 自動刪除 |
| 事件、警報、登記紀錄 | 永久保留 |

磁碟空間低於 5% 時,會提早把最舊的一天壓縮並刪除,而且留下紀錄。

## 7. 車子連不上

| 儀表板顯示 | 先檢查 |
|---|---|
| 已登記,還沒有連線過 | 車上執行 `journalctl -u itri-agent -n 50` |
| 已連線,還沒收到車輛資料 | 底盤程式有沒有開、`ROS_DOMAIN_ID` 是不是一樣 |
| 沒有車輛資料,但 agent 還在線 | 底盤程式當掉了 |
| 離線 | 車子的電源和網路 |
| 整個場域都離線 | 那個場域的網路 |
| 全部打不開 | 伺服器電腦有沒有開機、Tailscale 有沒有連線 |

指令貼上後停在下載:在車上執行 `tailscale status` 看有沒有伺服器那台。有的話,
多半是伺服器的 Windows 防火牆,用系統管理員開 PowerShell 執行:

```powershell
New-NetFirewallRule -DisplayName "ITRI Fleet" -Direction Inbound -Protocol TCP -LocalPort 443,1883,8080,8081,8082 -RemoteAddress 100.64.0.0/10 -Action Allow
```

## 8. 同事離職、車子遺失

**同事離職**

1. 在 Tailscale 的 Users 頁移除他的帳號,並刪除他的裝置。
2. 換掉儀表板密碼(`config.yaml` 的 `http.password`),重啟伺服器。

**車子遺失或報廢**

1. 管理頁按那台車的「撤銷」,立刻斷線,舊的帳密失效。
2. 在 Tailscale 的 Machines 頁刪除那台裝置。

每台車的帳密都不同,撤銷一台不影響其他車。

## 9. 第一次架設(管理者)

需要一台一直開著的 Windows 電腦,裝好 Python 3.9 以上、Git 和 Tailscale。

**步驟 1:下載並安裝。** 四個資料夾要放在同一層:

```bat
git clone https://github.com/Kuohsuanyu/itri_fleet_server.git
git clone https://github.com/Kuohsuanyu/itri_fleet_database.git
git clone https://github.com/Kuohsuanyu/itri_fleet_dashboard.git
git clone https://github.com/Kuohsuanyu/itri_fleet_agent.git
cd itri_fleet_server
python tools\setup.py
```

**步驟 2:啟動。** 執行 `scripts\0_控制台.bat`,按 `1` 啟動,按 `a` 開管理頁。
畫面會列出給同事用的 https 網址。如果提示要開啟 HTTPS,照它給的連結開。

**步驟 3:讓系統自動產生 Tailscale 金鑰。** 只要做一次。

1. 到 [Access Controls](https://login.tailscale.com/admin/acls),在最外層的大括號裡加上這段後儲存:

   ```json
   "tagOwners": { "tag:robot": ["autogroup:admin"] },
   ```

2. 到 [Trust credentials](https://login.tailscale.com/admin/settings/trust-credentials)
   → Credential → OAuth。只勾 **Auth Keys 的 Write**,標籤選 `tag:robot`,按 Generate credential。
3. 把得到的 ID 和 Secret 填進伺服器的 `itri_fleet_server\config.yaml`:

   ```yaml
   tailscale:
     oauth_client_id: 貼在這裡
     oauth_client_secret: 貼在這裡
     tag: tag:robot
   ```

4. 重啟伺服器。

**步驟 4:停電後自動恢復。**

1. 執行 `scripts\10_復電自動啟動.bat`。
2. 電腦的 BIOS 把「AC 電源恢復後」設成自動開機。
3. Tailscale 圖示按右鍵 → Preferences → **Run unattended**。
4. 實際拔一次電測試。

**步驟 5:伺服器停擺時通知你。** 伺服器斷電時自己發不出通知,所以由外部服務監看。

1. 到 [healthchecks.io](https://healthchecks.io) 建一個 check,Period 設 1 分鐘,Grace Time 設 5 分鐘。
2. 把它給的網址填進 `config.yaml`,重啟伺服器:

   ```yaml
   heartbeat:
     url: 貼在這裡
     interval_s: 60
   ```

只會送出「我還活著」,不會送車輛資料。

**步驟 6:研究室的大螢幕。** 螢幕接在伺服器這台電腦上。

1. 執行 `scripts\11_大螢幕.bat`。之後登入 Windows 就會全螢幕顯示燈號,不用輸入密碼。離開按 Alt+F4。
2. 把 Windows 設成開機自動登入,停電後才會自己恢復。建議另外開一個一般使用者帳號來登入,
   因為自動登入代表走到這台電腦前的人都能使用它。

**步驟 7:正式上線前收緊權限。** 套用
[tailscale-acl.hujson](https://github.com/Kuohsuanyu/itri_fleet_server/blob/main/docs/tailscale-acl.hujson),
讓車子只連得到伺服器的兩個埠,車和車之間不通。套用前先看檔案開頭的說明。

## 10. 不可以放進 GitHub 的東西

就算是私有倉庫也不行。刪掉檔案後,歷史紀錄裡還是看得到。

- 儀表板密碼、資料庫密碼、`config.yaml`、`screen.key`
- Tailscale 金鑰(`tskey-` 開頭)和 OAuth Secret
- 新增車輛時產生的金鑰(`ITRI1.` 開頭)
- 車上的 `credentials.json`
- healthchecks.io 給的網址

不小心放上去的話,**立刻作廢並換一組新的**,只刪檔案沒有用。
