# Seyond LiDAR 系統整合驗證

**驗證狀態　SDK Demo 已在實機正常執行，完整整合驗證待記錄。** 本文件的套件版本與預設配置取自本目錄的交付檔，實機配置與結果按批次記錄於下方。

驗證範圍涵蓋 AGX Orin 上的開機供電、M20 AI 乙太網路、Seyond ROS 2 驅動，以及應用端能否持續接收並使用點雲。

## 1. 交付檔

| 檔案 | 用途 |
| --- | --- |
| `seyond-lidar-power-20261217-164544.deb` | AGX Orin 供電套件（arm64），提供 `seyond-power.service` |
| `setup-m20-ai-network-20261217-165216.deb` | M20 AI 網路套件，建立 `br0` 與兩個成員埠的 NetworkManager 設定 |
| `seyond-ros2-foxy-3.103.11-rv3.6.8-arm.deb` | ROS 2 Foxy 驅動（arm64），套件名稱 `seyond-foxy-driver`，ROS 套件名稱 `seyond` |
| `inno-lidar-sdk-release-client-sdk-3.103.11-arm-public.tgz` | Seyond Client SDK，內含點雲接收範例 `demo` 和設備診斷工具 `innovusion_lidar_util` |
| `seyond_sw_ros.tar.gz`（不在 git 內，見下方說明） | ROS 驅動原始碼與設定範例，內附 `VERSION` 為 `release-client-sdk-3.103.11-rv3.6.8` |

**`seyond_sw_ros.tar.gz` 不放進 git**：

- 原因：壓縮檔內有兩支 Seyond 的建置腳本寫死了阿里雲 OSS 的存取金鑰（`src/seyond_lidar_ros/src/inno_sdk/build/oss_upload.py`、`src/seyond_lidar_ros/src/inno_sdk/build/download-sdk-release.py`），GitHub 的 push protection 會拒絕推送。這是 Seyond 的帳號，不是本專案的；不要在 GitHub 上選擇允許這組金鑰。
- 驗證流程不會用到這兩支腳本。為了保持原廠檔案不變，整個壓縮檔不納入 git，也不另外修改重包。
- 需要時從 Seyond 的原始交付取得，放回本目錄，用 SHA-256 確認是同一個檔案：

```bash
sha256sum seyond_sw_ros.tar.gz
# 249dd2c591fcac1adadf7fda358c1498938bac2345ace316469220b36154bdf6
```

- 這個檔案其實沒有壓縮（GNU tar），只是副檔名是 `.tar.gz`。解開用 `tar -xf seyond_sw_ros.tar.gz`。

## 2. 測試前記錄

| 項目 | 實機資料 |
| --- | --- |
| 主機 | 主機識別、板卡版本、JetPack／L4T、Ubuntu、ROS 2 版本 |
| LiDAR | 型號、序號、韌體版本、電源與實際接線埠 |
| 網路 | 主機介面與 IP／前綴、LiDAR IP、資料傳輸模式與連接埠 |
| 驅動與應用 | 安裝版本、啟動指令或設定檔、點雲 topic、`frame_id`、應用端訂閱方式 |
| 驗收條件 | 測試情境、觀察時間、最低點雲訊息頻率與容許中斷時間，附規格或需求來源 |

## 3. 驗證流程

以下指令在 AGX Orin 上執行。若需安裝 `.deb`，從本目錄依驗證順序逐階段執行。已有套件時，先記錄版本並直接檢查對應階段。

### 3.1 供電

#### `seyond-lidar-power` 安裝變更

- 安裝 `/lib/systemd/system/seyond-power.service` 和 `/usr/lib/seyond-lidar-power/seyond_power.py`。在執行中的 systemd 系統上，安裝腳本會重新載入 unit，將服務啟用到 `sysinit.target` 並立即啟動。若升級時服務已在執行，`systemctl start` 會保留原行程及其 GPIO 控制權。
- 若 `/etc/systemd/system/seyond-power.service` 已有內容不同的手動安裝版本，套件會保留該檔並讓套件設定失敗。若內容相同，`/etc` 的 unit 仍優先載入。
- 每次開機時，服務在本機檔案系統就緒與 udev 觸發後、進入 `sysinit.target` 前啟動。服務先驗證 `PBB.00`（GPIO09）及 `PBB.01`（GPIO08）對應 `gpiochip1` 的 offset `8`、`9`，再將兩腳設為低電位輸出並持續持有。兩腳透過同一 GPIO handle 讀回 `0` 後才向 systemd 回報就緒，最多嘗試五次。

#### 安裝與生效確認

```bash
sudo apt install ./seyond-lidar-power-20261217-164544.deb
dpkg-query -W seyond-lidar-power
systemctl is-enabled seyond-power.service
systemctl is-active seyond-power.service
systemctl show seyond-power.service -p FragmentPath -p StatusText
sudo journalctl -b -u seyond-power.service --no-pager
sudo gpioinfo gpiochip1
```

| 檢查 | 預期結果 |
| --- | --- |
| 套件與 unit | 版本為 `20261217-164544`，服務顯示 `enabled`、`active`。用 `FragmentPath` 確認載入的 unit，特別是曾手動部署的主機。 |
| GPIO 讀回與持有 | `StatusText` 為 `GPIO08=0 GPIO09=0 verified`，本次開機日誌出現 `GPIO09=0 GPIO08=0`。`gpioinfo` 顯示 offset `8`、`9` 由 `seyond-power` 持有並設為輸出。 |
| 感測器就緒 | GPIO 控制器讀回成功後，繼續以第 3.2、3.3 節的連線與點雲收流確認 LiDAR 已正常運作。 |

### 3.2 網路與資料接收

#### `setup-m20-ai-network` 安裝變更

- 安裝前確認 NetworkManager 與兩個實體埠存在，把原有連線設定檔和 `nmcli` 連線清單備份到 `/var/backups/setup-m20-ai-network/install-XXXXXXXX/`。記下安裝輸出顯示的實際路徑。
- 在 `/etc/NetworkManager/system-connections/` 安裝五個 `.nmconnection` 檔案，權限為 `root:root`、`0600`。`br0` 使用固定 IPv4 `172.168.1.100/24`，設為 `ipv4.never-default=yes`、停用 IPv6，並設定自動帶起成員。`br0-enP5p1s0f2` 與 `br0-enP5p1s0f3` 將兩個實體埠加入網橋。`syr-enP5p1s0f2` 與 `Wired connection 2` 停用 IPv4、IPv6 及自動連線。
- 關閉原先綁定或正在使用兩個埠的其他連線設定之自動連線，重新載入 NetworkManager 設定，依序啟用 `br0` 和兩個橋接成員。腳本確認兩埠已加入 `br0`，清除兩埠殘留的獨立 IP，並確認 `br0` 已取得 `172.168.1.100/24`。

#### 安裝與生效確認

安裝會切換連線並清除兩個實體埠上的 IP。請從本機主控台操作或先準備備援連線。執行路由檢查前，將 `LIDAR_IP` 設為實機的 LiDAR IP。

```bash
sudo apt install ./setup-m20-ai-network-20261217-165216.deb
dpkg-query -W setup-m20-ai-network
nmcli -f NAME,DEVICE connection show --active
nmcli -f NAME,AUTOCONNECT,DEVICE connection show
nmcli -f connection.autoconnect-slaves,ipv4.method,ipv4.addresses,ipv4.never-default,ipv6.method connection show br0
ip -br addr show dev br0
ip -o addr show dev enP5p1s0f2
ip -o addr show dev enP5p1s0f3
bridge link show master br0
ip route get "$LIDAR_IP"
```

| 檢查 | 預期結果 |
| --- | --- |
| 套件與連線 | 版本為 `20261217-165216`，作用中的連線包含 `br0` 和可用的橋接成員。原設定檔的 `AUTOCONNECT` 為 `no`。 |
| 網橋與 IP | `br0` 持有 `172.168.1.100/24`，`ipv4.never-default` 為 `yes`，IPv6 為 `disabled`。兩個成員埠的 `ip -o addr show` 均無輸出。 |
| 橋接轉送 | `bridge link` 顯示兩個實體埠的 `master` 為 `br0`。有接線且鏈路已起的埠應進入 `forwarding`，生成樹收斂可能需要約 30 秒。 |
| LiDAR 路由與收流 | 同網段的 LiDAR 應經 `dev br0`，來源 IP 應為 `172.168.1.100`。若感測器有回應 ICMP，可用 `ping -I br0 -c 3 "$LIDAR_IP"` 確認連通。依第 3.3 節確認 SDK 收流，依第 3.4 節確認 ROS 2 點雲。 |

#### 用 `innovusion_lidar_util` 查詢設備

ARM64 SDK 只在 `apps/tools/lidar_util/` 提供一個執行檔 `innovusion_lidar_util`。從本目錄在 AGX Orin 上解壓，將 `LIDAR_IP` 換成實機值。若 SDK 已解壓，可直接將 `LIDAR_UTIL` 指到現有執行檔。

```bash
LIDAR_UTIL_SDK_DIR=$(mktemp -d)
tar -xzf inno-lidar-sdk-release-client-sdk-3.103.11-arm-public.tgz -C "$LIDAR_UTIL_SDK_DIR"
LIDAR_UTIL="$LIDAR_UTIL_SDK_DIR/apps/tools/lidar_util/innovusion_lidar_util"
LIDAR_IP=172.168.1.10
"$LIDAR_UTIL" "$LIDAR_IP" help get_network
```

通用格式為 `"$LIDAR_UTIL" "$LIDAR_IP" <命令> [參數]`，查個別用法時使用 `help <命令>`。

| 常用命令 | 用途 |
| --- | --- |
| `get_model`、`get_sn`、`get_version` | 查型號、序號與軟體／韌體版本，用於比對受測設備。 |
| `get_network` | 查 LiDAR 自身的 IP、網路遮罩與閘道。主機端 `br0` 依本節前面的指令確認，點雲 UDP 埠另從實際收流設定核對。 |
| `get_status`、`get_state`、`get_error_code` | 查設備狀態、運作狀態與錯誤碼。保留原始輸出供前後比對。 |
| `get_uptime`、`get_framerate` | 查 LiDAR 自身的運行時間與回報幀率。ROS 2 訂閱端的實收頻率見第 3.4 節。 |
| `get_temperature`、`get_detector_temps`、`get_motor_speeds` | 查設備溫度、偵測器溫度與掃描馬達速度，供異常排查。 |
| `get_log [size]`、`get_log_file ./lidar-fw.log` | 在終端查看韌體日誌，或下載到主機保留。 |
| `get_config [section [key]]`、`get_config_changed [section [key]]` | 查內部設定，或查設備回報有變更的設定項目。 |

平常的整合驗證使用上述查詢。`set_ip_address`、`set_network` 會修改 LiDAR 網路設定。若需變更，先記錄原 IP、遮罩與閘道。廠商的 `set_ip_address` 流程是在舊 IP 下發變更後對舊 IP 執行 `soft_reboot`，再改用新 IP 查詢。`set_config`、`set_framerate`、`set_vertical_roi` 會修改設備參數。`soft_reboot` 重啟 LiDAR 本體，`stop` 停止裝置端點雲服務，兩者都會中斷當前收流。`start` 和 `raw_raw_capture` 用於原始資料擷取，依實機韌體支援情況與 `help` 說明操作。

指令依這版 ARM64 執行檔及 `seyond_sw_ros.tar.gz` 內的 `src/seyond_lidar_ros/src/inno_sdk/docs/innovusion_lidar_util.md` 核對（這個壓縮檔不在 git 內，取得方式見第 1 節）。

### 3.3 用 Seyond Client SDK Demo 確認點雲收流

**Demo 前先建立設備基準。** 沿用第 3.2 節的 `LIDAR_UTIL` 與 `LIDAR_IP`，依序執行下列查詢並保留輸出。核對型號、序號、版本和網路設定，記錄設備狀態、錯誤碼與運行時間。若查不到設備或狀態有異常，先對照 `br0` 路由和韌體日誌。另記下原有的資料、狀態與訊息 UDP 埠，方便比對 Demo 的設定變更。

```bash
for query in get_model get_sn get_version get_network get_status get_error_code get_uptime; do
  printf '\n%s\n' "$query"
  "$LIDAR_UTIL" "$LIDAR_IP" "$query"
done
```

**UDP 設定會變更。** Demo 以 UDP 連線，指定非零的 `--lidar-udp-port` 時，SDK 啟動流程會向 LiDAR 下發 `udp_ports_ip`，要求將資料、狀態與訊息的 UDP 埠都設為同一值。執行前先記錄原有的 UDP 設定，確認其他接收端是否還在使用。若測試使用了不同的埠，結束後先確認原設定已恢復，或確認後續接收端已配合測試後的設定，再啟動 ROS 2 驅動。

在 AGX Orin 的本目錄執行下列指令。套件已含 `apps/example/demo` 執行檔。最後一行的 IP 和 UDP 埠請換成實機值。`demo.cpp` 傳給 SDK 的裝置連線埠固定為 `8010`，`--lidar-udp-port` 指定的是 UDP 收流埠。

```bash
SDK_DIR=$(mktemp -d)
tar -xzf inno-lidar-sdk-release-client-sdk-3.103.11-arm-public.tgz -C "$SDK_DIR"
(
  cd "$SDK_DIR/apps/example" || exit 1
  LD_LIBRARY_PATH="$SDK_DIR/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" \
    ./demo --lidar-ip 172.168.1.10 --lidar-udp-port 8010
)
```

終端持續印出 `frame idx: …, total point: …`、索引往前增加且點數大於 `0`，即可確認主機上的 SDK 收到了 LiDAR 點雲。若只看到 SDK 版本、啟動訊息或狀態日誌，仍需觀察點雲輸出。請保留一段終端日誌並記錄實際 IP、UDP 埠和觀察時間。Demo 會持續執行，可用 `Ctrl+C` 結束。封包遺失、幀完整性與 ROS 2 topic 需另行檢查。

### 3.4 ROS 2 驅動與點雲

#### 安裝並啟動驅動

SDK Demo 確認能收點雲後，用 `Ctrl+C` 結束 Demo，讓 ROS 2 驅動接手 UDP 收流。從本目錄在已安裝 ROS 2 Foxy 的 arm64 主機執行。`.deb` 的 Debian 套件名稱是 `seyond-foxy-driver`，版本為 `3.103.11-rv3.6.8`。ROS 套件名稱是 `seyond`，套件安裝的 `/opt/ros/foxy/share/seyond/start.py` 會啟動 `seyond_node`。

下列 IP、裝置連線埠 `port`、UDP 收流埠 `udp_port` 都是該 launch 檔的預設值。若實機不同，換成 Demo 測通的 IP 和 UDP 埠，並將 `port` 設為實機的裝置連線埠。啟動時明確指定 `frame_topic:=/iv_points`。使用 TCP 收流時才將 `udp_port` 設為 `-1`。

```bash
sudo apt install ./seyond-ros2-foxy-3.103.11-rv3.6.8-arm.deb
dpkg-query -W seyond-foxy-driver
source /opt/ros/foxy/setup.bash
ros2 pkg prefix seyond
ros2 launch seyond start.py --show-args
ros2 launch seyond start.py \
  lidar_ip:=172.168.1.10 port:=8010 udp_port:=8010 \
  frame_topic:=/iv_points frame_id:=seyond
```

`ros2 pkg prefix seyond` 預期顯示 `/opt/ros/foxy`。`--show-args` 可確認 Foxy 找到套件提供的 launch 檔並列出參數。保持驅動在前景執行，另開終端做以下檢查。

#### 確認 `/iv_points` 持續收到非空點雲

訂閱端與驅動端使用相同的 `ROS_DOMAIN_ID`。依序執行以下指令，`echo` 看到數筆訊息後先按 `Ctrl+C`，再做頻率量測。`--no-arr` 省略點雲陣列，方便查看每筆訊息的標頭與尺寸。

```bash
source /opt/ros/foxy/setup.bash
ros2 topic info -v /iv_points
ros2 topic echo /iv_points --no-arr
timeout --signal=INT 30s ros2 topic hz /iv_points \
  --filter 'm.width * m.height > 0 and len(m.data) > 0'
```

| 檢查 | 判定方式 |
| --- | --- |
| Publisher 與型別 | `info -v` 顯示至少一個 publisher，確認發布端是本次啟動的驅動，且型別為 `sensor_msgs/msg/PointCloud2`。 |
| 點雲訊息 | `echo` 有多筆連續輸出，`header.frame_id` 與啟動設定一致（預設 `seyond`），`header.stamp` 隨新幀前進，且 `width × height` 大於 `0`。 |
| 持續收流 | `hz` 只統計尺寸與資料皆非空的訊息。觀察期間應持續更新 `average rate`，頻率達到第 2 節的下限，`max`（已收到訊息之間的最大間隔）符合容許中斷時間。若輸出中途停止，記錄停更時間，即使最後一筆平均值曾達標也算中斷。 |

上例使用 30 秒作為收流觀察窗口，正式驗收依第 2 節設定的觀察時間與門檻執行。保留 `info`、`echo`、`hz` 輸出與驅動日誌。若有 publisher 但沒有非空點雲，先比對 Demo 測通的 IP 與 UDP 埠、確認 Demo 已結束，再查驅動日誌。可另用 RViz2 或應用端比對已知場景的點雲方向與物體位置。

指令選項依 Foxy 版本核對。 [Foxy `ros2 launch`](https://github.com/ros2/launch_ros/blob/foxy/ros2launch/ros2launch/api/api.py) · [Foxy `ros2 topic info`](https://github.com/ros2/ros2cli/blob/foxy/ros2topic/ros2topic/verb/info.py) · [Foxy `ros2 topic echo`](https://github.com/ros2/ros2cli/blob/foxy/ros2topic/ros2topic/verb/echo.py) · [Foxy `ros2 topic hz`](https://github.com/ros2/ros2cli/blob/foxy/ros2topic/ros2topic/verb/hz.py)

### 3.5 持續運行與重新開機

#### 確認供電、網路與驅動恢復

重開前先依第 3.4 節建立收流基準，以 `innovusion_lidar_util` 記下重開前的 `get_status` 和 `get_uptime`，並記錄 ROS 2 驅動是由既有開機流程自動啟動，還是由操作人員手動啟動。ROS 2 `.deb` 提供 `start.py` 和 `seyond_node`，開機自啟須由主機的部署流程配置。執行 `cat /proc/sys/kernel/random/boot_id` 記下原 ID，再用 `sudo systemctl reboot` 重開主機。重新登入後再次讀取 `boot_id`，確認 ID 已變更，並將新的 ID 用於本批日誌。

重新登入後執行下列檢查。先將 `LIDAR_IP` 設為實機 IP。若採手動啟動，先讀下一節並啟動量測訂閱器，再啟動驅動。

```bash
systemctl is-enabled seyond-power.service
systemctl is-active seyond-power.service
systemctl show seyond-power.service -p StatusText
sudo journalctl -b -u seyond-power.service -o short-monotonic --no-pager
nmcli -f NAME,DEVICE connection show --active
ip -br addr show dev br0
bridge link show master br0
ip route get "$LIDAR_IP"
```

| 檢查 | 重開後的判定方式 |
| --- | --- |
| 供電服務 | `seyond-power.service` 為 `enabled`、`active`，`StatusText` 顯示 `GPIO08=0 GPIO09=0 verified`，且本次開機日誌有兩腳讀回 `0` 的紀錄。 |
| `br0` | NetworkManager 已啟用 `br0`，介面持有 `172.168.1.100/24`。兩個實體埠都屬於 `br0`，已接線且鏈路正常的埠進入 `forwarding`。至 LiDAR 的路由顯示 `dev br0` 和 `src 172.168.1.100`。 |
| LiDAR 本體 | `get_sn` 與基準相同，`get_network` 回報預期的設備網路設定，`get_status` 和 `get_error_code` 可正常讀取並與基準比對。記錄 `get_uptime` 是否重新計時，依實際供電方式判讀。AGX Orin 是否重開以 `boot_id` 為準。 |
| ROS 2 驅動 | **自動啟動**時，先查既有部署的服務狀態與本次開機日誌，例如 `systemctl status <驅動服務名稱>` 與 `journalctl -b -u <驅動服務名稱>`，並記錄是否需要人工介入。**手動啟動**時，按第 3.4 節的參數啟動並記錄下方的啟動時間。啟動後用 `pgrep -a -x seyond_node` 確認行程，再執行第 3.4 節的 `ros2 topic info -v /iv_points` 與收流檢查。 |

重開後在新終端依第 3.2 節重新設定 `LIDAR_UTIL` 和 `LIDAR_IP`，需要時重新解壓。首筆點雲量測訂閱器依下一節先啟動，設備查詢可在另一終端執行。若狀態異常，另存 `get_log_file` 輸出並和本次 `boot_id` 一起保留。

```bash
for query in get_sn get_network get_status get_error_code get_uptime; do
  printf '\n%s\n' "$query"
  "$LIDAR_UTIL" "$LIDAR_IP" "$query"
done
```

#### 量測開機至第一筆非空 `/iv_points`

在 AGX Orin 上以 Linux `CLOCK_BOOTTIME` 記錄本次開機後經過的秒數。取樣點是本機訂閱器收到第一筆非空 `PointCloud2` 的 callback，並將訊息的 `header.stamp` 另存以便對照。訂閱器要與驅動使用相同的 `ROS_DOMAIN_ID`。 [Linux `CLOCK_BOOTTIME`](https://man7.org/linux/man-pages/man2/clock_gettime.2.html) · [Foxy 訂閱 API](https://github.com/ros2/rclpy/blob/foxy/rclpy/rclpy/node.py)

```bash
source /opt/ros/foxy/setup.bash
cat /proc/sys/kernel/random/boot_id
timeout --signal=INT 120s python3 - <<'PY'
import time

import rclpy
from rclpy.qos import qos_profile_sensor_data
from sensor_msgs.msg import PointCloud2


def boot_seconds():
    return time.clock_gettime(time.CLOCK_BOOTTIME)


first_cloud_received = False


def on_cloud(msg):
    global first_cloud_received
    if msg.width * msg.height == 0 or not msg.data:
        return
    received_at = boot_seconds()
    stamp = msg.header.stamp
    print(f"first_cloud_boot_s={received_at:.3f} "
          f"points={msg.width * msg.height} frame_id={msg.header.frame_id} "
          f"header_stamp={stamp.sec}.{stamp.nanosec:09d}", flush=True)
    first_cloud_received = True


rclpy.init()
node = rclpy.create_node('seyond_first_cloud_check')
node.create_subscription(PointCloud2, '/iv_points', on_cloud, qos_profile_sensor_data)
print(f"subscriber_ready_boot_s={boot_seconds():.3f}", flush=True)
try:
    while rclpy.ok() and not first_cloud_received:
        rclpy.spin_once(node, timeout_sec=0.5)
except KeyboardInterrupt:
    pass
finally:
    node.destroy_node()
    rclpy.try_shutdown()
PY
```

- **手動啟動**時，等量測終端印出 `subscriber_ready_boot_s`，再到驅動終端連續執行下列命令，將 IP 和埠號換成實機值。記下 `first_cloud_boot_s`，以及它減去 `driver_launch_boot_s` 的秒數。前者包含登入和人工操作時間，差值是從手動發起驅動啟動到訂閱器收到點雲的時間。

  ```bash
  source /opt/ros/foxy/setup.bash
  python3 -c 'import time; print(f"driver_launch_boot_s={time.clock_gettime(time.CLOCK_BOOTTIME):.3f}")'
  ros2 launch seyond start.py \
    lidar_ip:=172.168.1.10 port:=8010 udp_port:=8010 \
    frame_topic:=/iv_points frame_id:=seyond
  ```

- **自動啟動**時，若要量測完整開機恢復時間，重開前先在既有開機流程安排同等的本機訂閱器，並確認它在驅動發布點雲前已開始監聽。用本次開機日誌保存 `subscriber_ready_boot_s` 和 `first_cloud_boot_s`。若登入後才開訂閱器且驅動已在發布，將結果標記為「登入後首筆觀測」，視為開機恢復時間的上限。
- **逾時**時，範例訂閱器等候 120 秒。若沒有印出 `first_cloud_boot_s`，記錄逾時與最後成功的階段。正式驗收使用第 2 節約定的期限，收到首筆後再依第 3.4 節檢查持續收流，記錄訊息頻率、最大間隔、驅動錯誤與應用端是否恢復訂閱。

## 4. 實機紀錄

每次測試新增一列，並附上該次的環境資料、實際指令、預期與觀察結果。保留原始日誌及證據路徑。依已確認的驗收條件判定 `PASS` 或 `FAIL`，受限於環境或前置條件時標記 `BLOCKED` 並填寫原因。

| 日期／批次 | 主機與 LiDAR | 階段／情境 | 實測值或現象 | 結果 | 證據／問題單 |
| --- | --- | --- | --- | --- | --- |
| 待補 | 待補 | SDK Demo 實機收流檢查 | 實測人員回報 Demo 正常執行 | 執行已確認 | IP、UDP 埠與點雲輸出日誌待補 |
| 待填 | 待填 | 供電、網路、點雲、重啟可分列 | 待填 | 待實測 | 待填 |

重開機測試可用下表記錄時序，並把量測輸出和本次開機日誌關聯到同一筆 `boot_id`。

| 日期／`boot_id` | 供電／`br0`／驅動結果 | 啟動方式與人工操作 | 訂閱就緒（開機後秒數） | 驅動手動發起（開機後秒數） | 第一筆非空點雲（開機後秒數） | 手動發起至首筆（秒） | 判定／證據 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 待填 | 待填 | 自動／手動 | 待填 | 手動時填寫 | 待填／逾時 | 手動時填寫 | 記錄正式驗收或登入後首筆觀測 |
