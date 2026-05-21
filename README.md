# FreeBSD `mylab` 作業筆記

目標主機：`mylab`，IP 為 `10.0.0.4`（FreeBSD 15.0-RELEASE，實體筆記型電腦）。
登入帳號：`rexwang`。登入、`su`、`sudo` 共用同一組密碼。
請在執行下列指令前先設到 `$PW`（請勿將密碼寫入版控）：

```sh
read -rs PW && export PW   # 輸入密碼後按 Enter
```

## 硬體規格

| 元件 | 詳細 |
|------|------|
| CPU | Intel Core i7-8550U @ 1.80 GHz（8 個邏輯核心）|
| 記憶體 | 約 32 GiB |
| 磁碟 | ZFS `zroot`，約 456 GiB |
| GPU | Intel UHD Graphics 620（主要）+ NVIDIA GeForce MX150 |
| 無線網卡 | Intel Wireless 8265/8275（`iwm0` → `wlan0`）|
| 有線網卡 | Intel Gigabit Ethernet（`em0`，`10.0.0.4/24`）|

> **非 VMware 虛擬機** — 實體裸機，因此**不使用** VMware 驅動
> （`xf86-video-vmware`、`open-vm-tools`）。GPU 驅動為 `i915kms`（Intel DRM）。

---

## 環境啟用狀態

- `rexwang` 已加入 `wheel` 群組（`groups: 0(wheel),1001(rexwang),44(video)`）。
- `%wheel ALL=(ALL:ALL) ALL` 已透過 `/usr/local/etc/sudoers.d/wheel` 啟用
  （權限 0440，擁有者 root:wheel）。`visudo -c` 驗證通過。
- 直接以 `root@` 走 SSH 登入已**停用**——權限提升請改走 `sudo`。
- 登入 shell：`/usr/local/bin/zsh`（`zsh 5.9_5`）。
- Zsh 主題：**Powerlevel10k**，安裝於 `~/powerlevel10k`，設定檔為 `~/.p10k.zsh`。
- X 視窗系統：**Xorg 1.21** + **XFCE 4** + **LightDM**（greeter 顯示在 VT9）。
- 有線網路：`em0` → `10.0.0.4/24`，DHCP。
- 無線網路：`wlan0` → `milkway`（WPA2-PSK，5 GHz）→ `10.0.0.10/24`，DHCP。
- Java 工具鏈：`openjdk21` 21.0.10、`maven39` 3.9.14、`gradle` 9.5.1。
- Nerd Fonts：MesloLGS / JetBrainsMono / FiraCode / Symbols（系統層級）。
- Arduino CLI：`avr-gcc` 14.2、`avrdude` 7.3、`arduino-builder`、`simavr` 1.7。
- Pico SDK：`arm-none-eabi-gcc` 14.2、`cmake`、`pico-sdk` 2.1.1（`~/pico/`）。

---

## SSH 連線（透過 sshpass，不需互動）

此主機的 `sshd` 只通告 `keyboard-interactive` 認證方式；**請勿**強制設定
`PreferredAuthentications=password`，否則會直接被拒（`Permission denied`）。

```sh
sshpass -p "$PW" ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    rexwang@10.0.0.4 '<遠端指令>'
```

SSH 密碼提示為 `Password for rexwang@mylab:`，若使用 `pexpect` 驅動，
請以 `[Pp]assword[^:]*:` 比對。

---

## sudo / visudo

### sudo 的設定方式

`/usr/local/etc/sudoers.d/wheel` 內僅有一條規則：

```
%wheel ALL=(ALL:ALL) ALL
```

屬於 `wheel` 群組的成員，可從任意主機以任意使用者身分執行任意指令，
但**必須先用自己的密碼通過驗證**。sudo 從不要求 root 密碼。
驗證狀態預設快取 5 分鐘（以 terminal 為單位）。

### 常見使用模式

```sh
# 互動式（console / 附 TTY 的 SSH）
sudo pkg install -y <套件>

# 非互動式——密碼透過 stdin 傳入
echo "$PW" | sudo -S -p '' <指令>

# 一次驗證、連續多個特權步驟
echo "$PW" | sudo -S -p '' sh -c '
    sysrc some_enable=YES
    service some start
'

# 取得 root shell
sudo -i   # 完整 login shell（切到 /root，環境重整）
sudo -s   # 在當前目錄開 shell，保留部分環境

# 以特定非 root 使用者執行
sudo -u rexwang whoami

# 把上一個失敗的指令加上 sudo 重跑
sudo !!

# 保留環境變數
sudo -E <指令>
```

### 常用 flag

| Flag | 用途 |
|------|------|
| `-l` | 列出自己可透過 sudo 執行的權限 |
| `-v` | 重新整理驗證快取（不執行任何指令）|
| `-k` | 清除快取的驗證狀態（強迫下次重輸密碼）|
| `-n` | 非互動模式；若需要密碼就直接失敗 |
| `-S` | 從 stdin 讀密碼（搭配 `-p ''` 隱藏提示）|
| `-E` | 保留環境變數 |
| `-i` / `-s` | 以目標使用者開 login / 非 login shell |
| `-u <user>` | 以非 root 使用者身分執行（預設目標是 root）|

### 安全地編輯 sudoers

千萬不要直接編輯 `/usr/local/etc/sudoers` 或 `sudoers.d/` 內的檔案——
語法錯誤會把所有人鎖在 sudo 之外。請使用 `visudo`，它在存檔時會驗證語法：

```sh
sudo visudo                                   # 主檔
sudo visudo -f /usr/local/etc/sudoers.d/wheel # drop-in
sudo visudo -c                                # 完整驗證
```

執行前可用 `EDITOR=vi`（或 `nano`、`vim`）指定編輯器。

### 選用：免密碼 sudo（僅限 dev 機）

```sh
echo '%wheel ALL=(ALL:ALL) NOPASSWD: ALL' \
    | sudo tee /usr/local/etc/sudoers.d/wheel >/dev/null
sudo visudo -c
```

⚠ 任何拿到 `rexwang` shell 的途徑都能直接取得 root。獨立開發機可接受，
**請勿在共用 / 正式環境啟用**。

---

## Zsh + Powerlevel10k

### 安裝步驟

```sh
# 安裝 zsh 與 git
echo "$PW" | sudo -S -p '' pkg install -y zsh git

# 更換登入 shell
echo "$PW" | sudo -S -p '' pw usermod rexwang -s /usr/local/bin/zsh

# Clone Powerlevel10k
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
```

`/etc/shells` 已包含 `/usr/local/bin/zsh` 與 `/usr/local/bin/rzsh`。

### `~/.zshrc`

```zsh
# 啟用 Powerlevel10k instant prompt（須保留在檔案頂端，位於任何輸出之前）
if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
  source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
fi

source ~/powerlevel10k/powerlevel10k.zsh-theme

# 歷史紀錄
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=10000
setopt SHARE_HISTORY HIST_IGNORE_DUPS HIST_IGNORE_SPACE HIST_VERIFY

# 常用設定
setopt AUTO_CD CORRECT EXTENDED_GLOB NO_BEEP

# 補全
autoload -Uz compinit && compinit
zstyle ':completion:*' menu select
zstyle ':completion:*' matcher-list 'm:{a-z}={A-Z}'

# 按鍵綁定（emacs 模式）
bindkey -e
bindkey '^[[A' history-search-backward
bindkey '^[[B' history-search-forward

# 常用別名
alias ll='ls -lAhF'
alias la='ls -A'
alias grep='grep --color=auto'
alias df='df -h'
alias pkg='sudo pkg'

# 環境變數
export EDITOR=vi
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
export JAVA_HOME=/usr/local/openjdk21
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:$PATH"

[[ -f ~/.p10k.zsh ]] && source ~/.p10k.zsh
```

### Powerlevel10k 設定（`~/.p10k.zsh`）

精簡風格（lean style），設定檔位於 `~/.p10k.zsh`。

- **左側 prompt：** OS 圖示 → 目錄（智慧截短）→ git 狀態 → 換行 → `❯`
- **右側 prompt：** 離開碼 · 指令耗時 · 背景工作數 · 時間

隨時可重新執行互動式精靈（需要真實 TTY）：

```sh
p10k configure
```

Nerd Font 圖示（``、`⎇` 等）需要終端機使用 **MesloLGS Nerd Font** 或其他
Nerd Font，否則會顯示豆腐方塊。字型已系統層級安裝，見「Nerd Fonts」章節。

---

## X 視窗系統（Xorg + XFCE + LightDM）

### 架構概覽

| 層次 | 套件 | 說明 |
|------|------|------|
| X 伺服器 | `xorg` 1.21.1.22 | 完整 meta 套件 |
| GPU 驅動 | `drm-kmod` → `i915kms` | Intel UHD 620 核心模組 |
| 輸入驅動 | `xf86-input-libinput` | 指標、鍵盤、觸控板 |
| 桌面環境 | `xfce` + `xfce4-goodies` | XFCE 4 完整版 + 額外工具 |
| 顯示管理員 | `lightdm` + `lightdm-gtk-greeter` | greeter 顯示在 VT9 |
| Session 管理員 | `seatd` | FreeBSD 上的 logind 替代方案 |

### 安裝指令

```sh
# GPU 核心驅動
echo "$PW" | sudo -S -p '' pkg install -y drm-kmod

# X 伺服器 + XFCE + LightDM
echo "$PW" | sudo -S -p '' pkg install -y \
    xorg xfce xfce4-goodies \
    lightdm lightdm-gtk-greeter \
    seatd
```

### `/etc/rc.conf` 設定項目

```sh
sysrc kld_list="i915kms"          # 開機時載入 Intel DRM
sysrc dbus_enable=YES
sysrc moused_enable=YES
sysrc devd_enable=YES
sysrc seatd_enable=YES
sysrc lightdm_enable=YES          # 開機自動進入圖形登入畫面
sysrc consolekit_enable=YES
```

### Xorg 設定（`/etc/X11/xorg.conf.d/`）

**`10-modesetting.conf`** — Intel UHD 620，使用 modesetting + DRI3 + Glamor：

```
Section "Device"
    Identifier  "Intel UHD 620"
    Driver      "modesetting"
    BusID       "PCI:0:2:0"
    Option      "AccelMethod" "glamor"
    Option      "DRI" "3"
EndSection

Section "Screen"
    Identifier  "Default Screen"
    Device      "Intel UHD 620"
    DefaultDepth 24
    SubSection "Display"
        Depth 24
        Modes "1920x1080" "1600x900" "1280x800" "1024x768"
    EndSubSection
EndSection
```

**`20-libinput.conf`** — 指標、鍵盤、觸控板：

```
Section "InputClass"
    Identifier  "libinput pointer"
    MatchIsPointer "on"
    Driver      "libinput"
    Option      "NaturalScrolling" "true"
EndSection

Section "InputClass"
    Identifier  "libinput keyboard"
    MatchIsKeyboard "on"
    Driver      "libinput"
    Option      "XkbLayout" "us"
EndSection

Section "InputClass"
    Identifier  "libinput touchpad"
    MatchIsTouchpad "on"
    Driver      "libinput"
    Option      "Tapping" "on"
    Option      "NaturalScrolling" "true"
    Option      "DisableWhileTyping" "true"
EndSection
```

### LightDM 主要設定

`/usr/local/etc/lightdm/lightdm.conf`：
```ini
user-session=xfce
greeter-session=lightdm-gtk-greeter
minimum-vt=9
logind-check-graphical=false
```

`/usr/local/etc/lightdm/lightdm-gtk-greeter.conf`：
```ini
[greeter]
theme-name = Greybird
icon-theme-name = elementary-xfce
font-name = Sans 11
clock-format = %a, %b %d  %H:%M
background = /usr/local/share/xfce4/backdrops/xfce-shapes.svg
```

### `~/.xinitrc`（不使用 LightDM 時直接執行 `startx`）

```sh
#!/bin/sh
export XDG_SESSION_TYPE=x11
export XDG_CURRENT_DESKTOP=XFCE

if [ -z "$DBUS_SESSION_BUS_ADDRESS" ]; then
  eval $(dbus-launch --sh-syntax --exit-with-session)
fi

exec startxfce4
```

### 必要的群組設定

```sh
# rexwang 必須同時屬於 video 與 _seatd 群組
sudo pw groupmod video  -m rexwang
sudo pw groupmod _seatd -m rexwang
```

### 進入 greeter

LightDM greeter 執行在 **VT9**。若開機後停在文字終端機，請按：
```
Ctrl + Alt + F9
```
以 `rexwang` 登入後自動進入 XFCE session。

### 手動啟動服務（首次安裝後）

```sh
echo "$PW" | sudo -S -p '' sh -c '
    kldload i915kms
    service dbus start
    service moused start
    service seatd start
    service lightdm start
'
```

---

## 有線網路（`em0`）

Intel Gigabit Ethernet，始終連線的有線網路。

| 項目 | 值 |
|------|----|
| 介面 | `em0` |
| IP | `10.0.0.4/24`（DHCP）|
| 閘道 | `10.0.0.1` |

**`/etc/rc.conf` 設定項目：**

```sh
ifconfig_em0="DHCP"
```

**查詢 / 更新：**

```sh
ifconfig em0                        # 顯示目前 IP
sudo dhclient em0                   # 重新取得 DHCP 租約
```

---

## 無線網路（`wlan0`）

Intel Wireless 8265/8275（`iwm0`），連接至 `milkway` 5 GHz 基地台。

| 項目 | 值 |
|------|----|
| 介面 | `wlan0`（parent：`iwm0`）|
| SSID | `milkway` |
| 認證 | WPA2-PSK（AES-CCM）|
| 頻段 | 5 GHz，channel 40（5200 MHz，802.11a）|
| BSSID | `34:98:b5:a8:56:37` |
| IP | `10.0.0.10/24`（DHCP）|
| 地區 | TW（台灣）|

### `/etc/rc.conf` 設定項目

```sh
wlans_iwm0="wlan0"
create_args_wlan0="country TW regdomain TAIWAN"
ifconfig_wlan0="WPA DHCP"
ifconfig_wlan0_ipv6="inet6 accept_rtadv"
```

### `/etc/wpa_supplicant.conf`

```
ctrl_interface=/var/run/wpa_supplicant
eapol_version=2
ap_scan=1
fast_reauth=1

network={
    ssid="milkway"
    scan_ssid=0
    psk="0000FFFF"
    priority=5
}
network={
    priority=0
    key_mgmt=NONE
}
```

### 連線 / 狀態查詢

```sh
# 查詢關聯狀態與 IP
ifconfig wlan0
wpa_cli -i wlan0 status

# 重新取得 DHCP 租約
sudo dhclient wlan0

# 掃描附近的 AP
sudo ifconfig wlan0 up scan

# 透過 WiFi 驗證網際網路連線
ping -c3 8.8.8.8
```

---

## Java 工具鏈

| 套件 | 版本 | 路徑 |
|------|------|------|
| `openjdk21` | 21.0.10+7.1 | `/usr/local/openjdk21` |
| `maven39` | 3.9.14 | `/usr/local/share/java/apache-maven-3.9` |
| `gradle` | 9.5.1 | `/usr/local/share/java/gradle` |
| `javavmwrapper` | 2.7.10 | 統一入口 `/usr/local/bin/java` |

### 安裝指令

```sh
echo "$PW" | sudo -S -p '' pkg install -y openjdk21 maven39 gradle
```

### procfs（openjdk 必要）

```sh
# 立即掛載
sudo mount -t procfs proc /proc

# 永久生效（寫入 /etc/fstab）
printf "proc\t/proc\t\tprocfs\t\trw\t0\t0\n" | sudo tee -a /etc/fstab
```

`/etc/fstab` 的 procfs 條目：
```
proc    /proc           procfs          rw      0       0
```

### `JAVA_HOME`（加入 `~/.zshrc`）

```sh
export JAVA_HOME=/usr/local/openjdk21
```

`javavmwrapper` 已將 `/usr/local/bin/java` 指向目前選用的 JDK，
`java`/`javac` 可直接使用。`JAVA_HOME` 供需要明確路徑的工具（IDE、Gradle wrapper 等）使用。

### 版本驗證

```sh
java -version      # openjdk version "21.0.10" 2026-01-20
javac -version     # javac 21.0.10
mvn --version      # Apache Maven 3.9.14 ...
gradle --version   # Gradle 9.5.1 / JVM 21.0.10
```

---

## Nerd Fonts

Powerlevel10k 以及多種終端工具需要 Nerd Font 才能正確顯示圖示（``、`⎇` 等）；
無 Nerd Font 時會看到豆腐方塊。

### 已安裝字型（系統層級，路徑 `/usr/local/share/fonts/nerd-fonts/`）

| 套件 | 字族名稱 | 用途 |
|------|---------|------|
| `nerd-fonts-meslo` | **MesloLGS Nerd Font** | Powerlevel10k 官方推薦 ✅ |
| `nerd-fonts-jetbrainsmono` | **JetBrainsMono Nerd Font** | 開發用等寬字型 |
| `nerd-fonts-firacode` | **FiraCode Nerd Font** | 支援連字的等寬字型 |
| `nerd-fonts-symbols` | **Symbols Nerd Font** | 純圖示備用字型 |

### 安裝指令

```sh
echo "$PW" | sudo -S -p '' pkg install -y \
    nerd-fonts-meslo \
    nerd-fonts-jetbrainsmono \
    nerd-fonts-firacode \
    nerd-fonts-symbols
sudo fc-cache -f
```

### 在 XFCE 終端機設定字型

**XFCE Terminal：** *Edit → Preferences → Appearance → Font*
→ 選擇 `MesloLGS Nerd Font Regular`，大小 12

**其他常用選項：**
- `JetBrainsMono Nerd Font Regular`
- `FiraCode Nerd Font Regular`（有連字）

> 若是從本機 SSH 連入，**本機終端機**也必須設定 Nerd Font，
> 否則 Powerlevel10k 圖示仍會顯示為豆腐方塊。

### 驗證字型已載入

```sh
fc-list | grep -i "MesloLGS Nerd"
fc-list | grep -i "JetBrainsMono Nerd"
```

---

## 安裝軟體：`pkg`

```sh
sudo pkg update                      # 重整 catalog
sudo pkg install -y <套件>           # 安裝
sudo pkg delete <套件>               # 移除
sudo pkg autoremove                  # 清掉孤兒相依
pkg info                             # 列出已安裝套件
pkg search <關鍵字>                  # 搜尋
pkg info -l <套件>                   # 列出套件安裝的檔案
pkg which /path/to/file              # 查某個檔案屬於哪個套件
sudo pkg upgrade -y                  # 全部升級
pkg audit -F                         # 檢查已知漏洞
```

Repository 設定：`/usr/local/etc/pkg/repos/`——桌面 / 開發機建議使用 `latest` 分支。

---

## Arduino 開發環境（CLI + 模擬器）

### 架構概覽

| 套件 | 版本 | 用途 |
|------|------|------|
| `avr-gcc` | 14.2.0 | AVR C/C++ 交叉編譯器 |
| `avr-libc` | 2.2.0 | AVR C 標準函式庫（`<avr/io.h>` 等）|
| `avr-binutils` | 2.44 | `ld`、`objcopy`、`objdump`、`nm`… |
| `avr-gdb` | 7.3.1 | AVR 原始碼層級除錯器 |
| `avrdude` | 7.3 | 燒錄工具（USB / ISP / JTAG）|
| `arduino-builder` | 1.3.25 | CLI sketch 編譯器（不需 IDE）|
| `arduino-core` | 1.6.18 | Arduino 核心函式庫 |
| `arduino-tools` | 1.8.2 | 編譯工具整合套件 |
| `simavr` | 1.7 | ATmega / ATtiny 軟體模擬器（**無需硬體**）|
| `openocd` | 0.12.0 | JTAG / SWD 除錯器（ARM + AVR）|
| `gcc-arm-embedded` | 14.2r1 | ARM Cortex-M/R 交叉編譯器（bonus）|
| `bossa` | 1.9.1 | SAM 晶片燒錄工具（Arduino Due 等）|

> Arduino IDE 2.x 目前**不在** FreeBSD pkg 中（Electron 架構，尚未 porting）。

### 安裝指令

```sh
echo "$PW" | sudo -S -p '' pkg install -y \
    avr-gcc avr-libc avr-binutils avr-gdb \
    avrdude arduino-builder arduino-core arduino-tools \
    simavr
```

### USB 序列埠權限

FreeBSD 的裝置名稱與 Linux 不同：

| Linux | FreeBSD | 說明 |
|-------|---------|------|
| `/dev/ttyUSB0` | `/dev/ttyU0` | USB-Serial 轉換器 |
| `/dev/ttyACM0` | `/dev/cuaU0` | Arduino Uno / CDC-ACM |

**群組設定（一次性）：**

```sh
# 加入 dialer（序列埠）與 operator（USB raw）
sudo pw groupmod dialer   -m rexwang
sudo pw groupmod operator -m rexwang
# 登出重新登入後生效，或：newgrp dialer
```

`rexwang` 目前群組：`wheel`, `operator`, `video`, `dialer` ✅

**`/etc/devfs.rules`（`devfs_system_ruleset=localrules`）：**

```
[localrules=10]
    add path ugen* mode 0660 group operator
    add path usb/* mode 0660 group operator
    add path usb   mode 0770 group operator
    add path ttyU* mode 0660 group dialer
    add path cuaU* mode 0660 group dialer
```

`/etc/rc.conf` 加入：
```sh
sysrc devfs_system_ruleset=localrules
```

插入 Arduino 後確認裝置：
```sh
dmesg | tail -5          # 看 ucom / ttyU 出現
ls /dev/cuaU*            # 列出 USB 序列裝置
```

### 編譯流程

**以 ATmega328P（Arduino Uno）為例：**

```sh
# 1. 編譯 C 原始碼 → ELF
avr-gcc -mmcu=atmega328p -DF_CPU=16000000UL -Os -o sketch.elf sketch.c

# 2. 轉換為 HEX（avrdude 燒錄格式）
avr-objcopy -O ihex -R .eeprom sketch.elf sketch.hex

# 3. 查看 Flash / SRAM 用量
avr-size --format=berkeley sketch.elf
# text = Flash，data = 初始化變數，bss = 未初始化變數
```

**常用 MCU 的 `-mmcu` 旗標：**

| Arduino 板 | MCU | `-mmcu` | Flash |
|-----------|-----|---------|-------|
| Uno / Nano | ATmega328P | `atmega328p` | 32 KB |
| Mega 2560 | ATmega2560 | `atmega2560` | 256 KB |
| Leonardo | ATmega32U4 | `atmega32u4` | 32 KB |
| Uno R4 | RA4M1（ARM）| — 用 ARM 工具鏈 | 256 KB |

### 燒錄到實體 Arduino

```sh
# Uno / Nano（USB-Serial）
avrdude -c arduino -p m328p -P /dev/cuaU0 -b 115200 -U flash:w:sketch.hex

# 燒錄速率依 bootloader；Nano clone 常需 -b 57600
avrdude -c arduino -p m328p -P /dev/cuaU0 -b 57600  -U flash:w:sketch.hex

# 驗證已燒入（-U flash:v:...）
avrdude -c arduino -p m328p -P /dev/cuaU0 -b 115200 -U flash:v:sketch.hex
```

### 模擬執行（simavr，無需硬體）

```sh
# 查看支援的晶片
simavr --list-cores

# 模擬 ATmega328P @ 16 MHz（Ctrl+C 停止）
simavr -m atmega328p -f 16000000 sketch.elf

# 限制執行時間（例如 5 秒後自動停止）
timeout 5 simavr -m atmega328p -f 16000000 sketch.elf
```

支援的晶片包括：`atmega328p`、`atmega2560`、`atmega1284p`、`atmega32`、
`atmega16`、`attiny25`、`attiny44`、`attiny2313a` 等。

### 完整 Blink 範例

```c
/* blink.c — 讓 Uno 的 pin 13（PB5）每 500 ms 閃爍一次 */
#define F_CPU 16000000UL
#include <avr/io.h>
#include <util/delay.h>

int main(void) {
    DDRB |= (1 << PB5);        // PB5 設為輸出（Arduino pin 13）
    while (1) {
        PORTB |=  (1 << PB5);  // LED ON
        _delay_ms(500);
        PORTB &= ~(1 << PB5);  // LED OFF
        _delay_ms(500);
    }
}
```

```sh
avr-gcc -mmcu=atmega328p -DF_CPU=16000000UL -Os -o blink.elf blink.c
avr-objcopy -O ihex -R .eeprom blink.elf blink.hex
avr-size --format=berkeley blink.elf
# text=176  data=0  bss=0  → 只用了 176 bytes Flash ✅

# 模擬
timeout 2 simavr -m atmega328p -f 16000000 blink.elf

# 燒錄（接上 Uno 後）
avrdude -c arduino -p m328p -P /dev/cuaU0 -b 115200 -U flash:w:blink.hex
```

---

## Raspberry Pi Pico 開發環境（RP2040 / RP2350）

### 架構概覽

| 工具 | 來源 | 版本 | 說明 |
|------|------|------|------|
| `arm-none-eabi-gcc` | pkg `gcc-arm-embedded` | 14.2.1 | ARM Cortex-M 交叉編譯器 |
| `cmake` | pkg | 3.31.10 | 建置系統 |
| `ninja` | pkg | 1.13.2 | 快速建置後端 |
| `picocom` | pkg | 3.1 | 序列埠監控（USB CDC）|
| `openocd` | pkg | 0.12.0 | SWD 除錯 + 燒錄（Picoprobe）|
| `pico-sdk` | GitHub clone | 2.1.1 | 官方 SDK（含 TinyUSB、mbedTLS）|
| `pico-examples` | GitHub clone | sdk-2.1.1 | 官方範例程式 |

> `pico-sdk` 和 `pico-examples` 安裝於 `~/pico/`。

### 安裝指令

```sh
# 1. 系統套件
echo "$PW" | sudo -S -p '' pkg install -y cmake ninja picocom

# 2. 加入 ~/.zshrc（已設定）
export PATH="/usr/local/gcc-arm-embedded-14.2.rel1/bin:$PATH"
export PICO_SDK_PATH="$HOME/pico/pico-sdk"

# 3. Clone SDK 與範例
mkdir -p ~/pico
git clone --depth=1 --branch 2.1.1 \
    https://github.com/raspberrypi/pico-sdk.git ~/pico/pico-sdk
git -C ~/pico/pico-sdk submodule update --init --depth=1
git clone --depth=1 --branch sdk-2.1.1 \
    https://github.com/raspberrypi/pico-examples.git ~/pico/pico-examples
```

### `~/.zshrc` 新增項目

```zsh
export PATH="/usr/local/gcc-arm-embedded-14.2.rel1/bin:..."
export PICO_SDK_PATH=$HOME/pico/pico-sdk
```

### 建置流程

```sh
export PICO_SDK_PATH=$HOME/pico/pico-sdk
mkdir build && cd build

# Pico 1（RP2040）
cmake ../pico-examples -DPICO_BOARD=pico -DCMAKE_BUILD_TYPE=Release -G Ninja

# Pico 2（RP2350）
cmake ../pico-examples -DPICO_BOARD=pico2 -DCMAKE_BUILD_TYPE=Release -G Ninja

# 編譯目標（blink / hello_usb / hello_uart / …）
ninja blink
ninja hello_usb
```

輸出檔案：
- `blink/blink.uf2` — 拖曳燒錄用（BOOTSEL 模式）
- `blink/blink.elf` — OpenOCD / GDB 除錯用

### 燒錄方式

**UF2 拖曳燒錄（最簡單）**

1. 按住 **BOOTSEL** 鈕，同時插入 USB
2. Pico 出現為 USB 磁碟機（FreeBSD 上為 `/dev/da0`）
3. 掛載並複製：

```sh
sudo mount -t msdosfs /dev/da0 /mnt
sudo cp blink.uf2 /mnt/
sudo umount /mnt
# Pico 自動重開並執行程式
```

**OpenOCD + Picoprobe（SWD 除錯燒錄）**

```sh
openocd -f interface/cmsis-dap.cfg \
        -f target/rp2040.cfg \
        -c "program blink.elf verify reset exit"
```

### 序列監控（hello_usb / hello_uart）

```sh
# USB CDC（hello_usb）
picocom -b 115200 /dev/cuaU0

# UART（hello_uart，接 TX/RX 至 USB-Serial 轉換器）
picocom -b 115200 /dev/cuaU0

# 離開：Ctrl+A  Ctrl+X
```

### 支援板型（`-DPICO_BOARD=`）

| 板型 | 值 | 晶片 |
|------|----|------|
| Raspberry Pi Pico | `pico` | RP2040 |
| Raspberry Pi Pico W | `pico_w` | RP2040 + CYW43439 WiFi |
| Raspberry Pi Pico 2 | `pico2` | RP2350 |
| Raspberry Pi Pico 2 W | `pico2_w` | RP2350 + WiFi |
| Adafruit Feather RP2040 | `adafruit_feather_rp2040` | RP2040 |

### 驗證結果

| 目標 | 板型 | Flash | SRAM | UF2 |
|------|------|------:|-----:|----:|
| `blink` | Pico 1（RP2040）| 6.5 KB | 1.2 KB | 13 KB ✅ |
| `hello_usb` | Pico 1（RP2040）| 22.9 KB | 3.9 KB | 45 KB ✅ |
| `blink` | Pico 2（RP2350）| 5.8 KB | 0.8 KB | 13 KB ✅ |

---

## 系統資訊查詢

```sh
sshpass -p "$PW" ssh \
    -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
    rexwang@10.0.0.4 '
    echo "=== uname ===";   uname -a
    echo "=== uptime ===";  uptime
    echo "=== CPU ===";     sysctl hw.model hw.ncpu
    echo "=== Memory ===";  sysctl hw.physmem
    echo "=== Disk ===";    df -h
    echo "=== Network ==="; ifconfig em0 wlan0 | grep inet
    echo "=== GPU ===";     pciconf -lv | grep -A2 vgapci
'
```

---

## 學習資源

### 官方文件

| 資源 | 網址 | 說明 |
|------|------|------|
| **FreeBSD Handbook** | https://docs.freebsd.org/en/books/handbook/ | 最重要的入門到進階完整手冊 |
| **FreeBSD FAQ** | https://docs.freebsd.org/en/books/faq/ | 常見問題解答 |
| **Man Pages（線上）** | https://man.freebsd.org/ | 所有指令、系統呼叫、設定檔的手冊頁 |
| **Porter's Handbook** | https://docs.freebsd.org/en/books/porters-handbook/ | 如何撰寫 / 維護 ports |
| **Developer's Handbook** | https://docs.freebsd.org/en/books/developers-handbook/ | 核心開發、系統程式設計 |
| **Design and Implementation** | https://docs.freebsd.org/en/books/arch-handbook/ | FreeBSD 架構手冊 |
| **Release Notes** | https://www.freebsd.org/releases/ | 各版本發行說明 |
| **Security Advisories** | https://www.freebsd.org/security/advisories/ | 官方資安公告 |

### 書籍

| 書名 | 作者 | 說明 |
|------|------|------|
| **Absolute FreeBSD, 3rd Ed.** | Michael W. Lucas | 最推薦的實用入門書，涵蓋日常管理到進階調校 |
| **FreeBSD Mastery: Storage Essentials** | Michael W. Lucas | ZFS、GEOM、磁碟管理深入解說 |
| **FreeBSD Mastery: Advanced ZFS** | Michael W. Lucas & Allan Jude | ZFS 進階主題 |
| **FreeBSD Mastery: Jails** | Michael W. Lucas | FreeBSD Jail 容器技術 |
| **FreeBSD Mastery: Networking** | Michael W. Lucas | 網路設定與防火牆（pf）|
| **The Design and Implementation of the FreeBSD Operating System, 2nd Ed.** | McKusick, Neville-Neil, Watson | BSD 核心實作原理（學術向）|
| **UNIX and Linux System Administration Handbook, 5th Ed.** | Nemeth et al. | 通用 Unix 管理，含 BSD 章節 |

> Michael W. Lucas 的書可在 https://mwl.io/ 購買（DRM-free PDF）。

### 影音教學

| 頻道 / 節目 | 網址 | 說明 |
|------------|------|------|
| **BSD Now** | https://www.bsdnow.tv/ | 每週 BSD 新聞 + 深入訪談 Podcast（最活躍）|
| **FreeBSD Foundation YouTube** | https://www.youtube.com/@FreeBSDProject | 官方演講、BSDCan / EuroBSD 錄影 |
| **RoboNuggets（YouTube）** | 搜尋 "FreeBSD tutorial" | 桌面安裝與設定教學影片 |
| **BSDCan 議程錄影** | https://www.bsdcan.org/ | 年度 FreeBSD 研討會完整錄影 |
| **EuroBSDCon 議程錄影** | https://eurobsdcon.org/ | 歐洲 BSD 研討會錄影 |

### 社群與論壇

| 平台 | 說明 |
|------|------|
| **FreeBSD Forums** | https://forums.freebsd.org/ — 官方論壇，新手友善 |
| **FreeBSD Mailing Lists** | https://lists.freebsd.org/ — `freebsd-questions`（一般）、`freebsd-ports`、`freebsd-current` |
| **Reddit r/freebsd** | https://www.reddit.com/r/freebsd/ |
| **IRC `#freebsd`** | irc.libera.chat — 即時問答 |
| **Discord（unofficial）** | https://discord.gg/freebsd — 非官方 Discord 伺服器 |
| **FreeBSD Wiki** | https://wiki.freebsd.org/ — 社群維護的知識庫與開發文件 |

### 新聞與部落格

| 資源 | 說明 |
|------|------|
| **FreeBSD Journal** | https://freebsdfoundation.org/our-work/journal/ — 官方雙月刊（PDF 免費）|
| **Phoronix FreeBSD Tag** | https://www.phoronix.com/linux/FreeBSD — 效能測試與新聞 |
| **DistroWatch FreeBSD** | https://distrowatch.com/freebsd — 版本追蹤與評測 |
| **Planet FreeBSD** | https://planet.freebsd.org/ — 開發者部落格彙整 |

### 本機常用查詢

```sh
# 查任何指令、檔案、設定的手冊頁
man <指令>          # 例如：man zfs、man pf、man rc.conf
man -k <關鍵字>     # 搜尋手冊頁標題（apropos）

# FreeBSD 特定章節
man 5 rc.conf       # 設定檔格式（第 5 節 = 檔案格式）
man 8 ifconfig      # 系統管理指令（第 8 節）
man 4 iwm           # 裝置驅動程式（第 4 節）

# 版本與系統資訊
freebsd-version -ku       # kernel + userland 版本
uname -a                  # 完整系統資訊
pkg version -v            # 已安裝套件 vs repo 版本比較
```

### 主題式學習路徑

```
入門
  └─ Handbook Ch.1–4（安裝、基礎、套件管理）
  └─ Absolute FreeBSD Ch.1–8

系統管理
  └─ Handbook Ch.8 ZFS、Ch.12 網路、Ch.14 jail
  └─ FreeBSD Mastery: Storage / Jails / Networking

桌面使用（本機設定）
  └─ Handbook Ch.6 Xorg
  └─ FreeBSD Wiki: XFCE、LightDM、DRM/i915kms

嵌入式開發（本機已設定）
  └─ Arduino Reference: https://www.arduino.cc/reference/en/
  └─ AVR-LibC Manual: https://www.nongnu.org/avr-libc/user-manual/
  └─ Pico SDK Docs: https://www.raspberrypi.com/documentation/microcontrollers/
  └─ Pico Examples: ~/pico/pico-examples/

安全強化
  └─ Handbook Ch.13 Security
  └─ FreeBSD Security How-To: https://docs.freebsd.org/en/articles/security-hardening/

核心開發
  └─ Developer's Handbook
  └─ Architecture Handbook
  └─ BSDCan 錄影（kernel、networking、ZFS track）
```
