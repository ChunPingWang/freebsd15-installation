# FreeBSD 虛擬機作業筆記

目標主機：`mybsd`，IP 為 `172.16.242.134`（FreeBSD 15.0-RELEASE-p8，VMware 虛擬機）。
登入帳號：`rexwang`。本機 `rexwang` 登入、`su`、`sudo` 共用同一組密碼——
請在執行下列指令前先設到 `$PW`（請勿將密碼寫入版控）：

```sh
read -rs PW && export PW   # 輸入密碼後按 Enter
```

## 目前的環境啟用狀態

- `rexwang` 已加入 `wheel` 群組（`groups: 0(wheel),1001(rexwang)`）。
- `%wheel ALL=(ALL:ALL) ALL` 已透過 `/usr/local/etc/sudoers.d/wheel` 啟用
  （權限 0440，擁有者 root:wheel）。`visudo -c` 驗證通過。
- 已安裝 `zsh 5.9_5`，路徑為 `/usr/local/bin/zsh`。`/etc/shells` 已包含此
  shell（以及 `/usr/local/bin/rzsh`）。
- `rexwang` 的登入 shell 已設為 `/usr/local/bin/zsh`（可用 `getent passwd
  rexwang` 確認）。
- 直接以 `root@` 走 SSH 登入仍**已停用**——權限提升請改走 `sudo`。
- 已安裝 Xorg + XFCE + LightDM；`dbus`、`moused`、`vmware-guestd`、
  `lightdm` 皆已加入開機啟動。greeter 顯示在 **vt9**。
- Java 工具鏈：`openjdk21` 21.0.10、`maven` 3.8.9、`gradle` 9.3.1
  （由 `javavmwrapper` 處理選擇器）。
- Zsh 主題：**Powerlevel10k**，安裝於 `~/powerlevel10k`，由 `~/.zshrc`
  載入，設定檔為 `~/.p10k.zsh`（rainbow preset）。MesloLGS NF 字型已
  系統層級安裝於 `/usr/local/share/fonts/MesloLGS-NF/`。
- C/C++ 工具鏈：base 內建 clang 19.1.7（即 `cc`/`c++`），另由 pkg 安裝
  `gcc15` 15.2.0（`gcc15`、`g++15` 位於 `/usr/local/bin`，runtime libs
  位於 `/usr/local/lib/gcc15/`）。

從此之後的操作模式很單純：`sshpass + sudo -S` 即可。除非 wheel 或 sudoers
設定被重置，否則不再需要 `su` 或 `pexpect`。

## SSH 連線（透過 sshpass，不需互動）

此主機的 `sshd` 只通告 `keyboard-interactive` 認證方式；**請勿**強制設定
`PreferredAuthentications=password`，否則會直接被拒（`Permission denied`）。

```sh
sshpass -p "$PW" ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    rexwang@172.16.242.134 '<遠端指令>'
```

未來若還需要使用 pexpect，SSH 密碼提示為 `Password for rexwang@mybsd:`，
請以 `[Pp]assword[^:]*:` 比對（涵蓋 `Password` 與結尾冒號之間的文字）。

## 執行需要 root 權限的指令

```sh
# 單次特權指令（外層用 "..."，讓 $PW 在本地展開；
# 密碼只會走進 remote stdin，不會出現在遠端的 argv 上）
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y <套件>"

# 快速驗證
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' id"
# -> uid=0(root) gid=0(wheel) groups=0(wheel),5(operator)
```

### 本機 sudo 的設定方式

`/usr/local/etc/sudoers.d/wheel` 內僅有一條規則：

```
%wheel ALL=(ALL:ALL) ALL
```

讀法：屬於 `wheel` 群組的成員，可從任意主機（`ALL`）以任意目標使用者
（`ALL`）與任意目標群組（`ALL`）執行任意指令（`ALL`），但**必須先用
自己的密碼通過驗證**。`rexwang` 已加入 `wheel`，因此規則適用。
sudo 從不要求 root 密碼——它要的永遠是**你自己的**密碼（即本文中
的 `$PW`）。

sudo 預設會把通過驗證的狀態快取 5 分鐘（以 terminal 為單位），所以
同一個 shell 內接連執行 sudo 不會反覆要密碼。

### 常見使用模式

```sh
# 互動式——console 上 99% 的場合都是這樣用。
sudo pkg install -y <套件>          # 會詢問你的密碼

# 從 stdin 讀密碼（腳本 / 非互動式 SSH 場景）。
echo "$PW" | sudo -S -p '' <command>

# 一次驗證、連續多個特權步驟（避免反覆驗證，多行腳本集中放在一處）。
sudo sh -c '
    sysrc some_enable=YES
    service some start
'

# 取得互動式 root shell（保留 $HOME 與大部分環境）。
sudo -i        # 完整 login shell（切到 /root、環境重整）
sudo -s        # 非 login shell，留在當前目錄、保留部分環境

# 以其他非 root 使用者身分執行單一指令。
sudo -u rexwang whoami    # -> rexwang

# 把上一個失敗的指令加上 sudo 重跑（permission denied 後常用）。
!!  →  sudo !!

# 保留目前環境變數（PATH、EDITOR 等）——遇到 pip/cargo 等抱怨缺變數時很有用。
sudo -E <command>
```

### 常用 flag

| Flag | 用途 |
|---|---|
| `-l` | 列出**自己**可透過 sudo 執行的權限。 |
| `-v` | 重新整理驗證快取，但不執行任何指令。 |
| `-k` | 清除快取的驗證狀態（強迫下次重新輸密碼）。 |
| `-n` | 非互動模式；若需要密碼就直接失敗。 |
| `-S` | 從 stdin 讀密碼（搭配 `-p ''` 隱藏提示）。 |
| `-E` | 保留環境變數。 |
| `-i` / `-s` | 以目標使用者開 login / 非 login shell。 |
| `-u <user>` | 以非 root 使用者身分執行（預設目標是 root）。 |

### 安全地編輯 sudoers

千萬不要直接編輯 `/usr/local/etc/sudoers` 或 `sudoers.d/` 中的檔案——
語法錯誤會把所有人鎖在 sudo 之外。請使用 `visudo`，它在存檔時會驗證：

```sh
sudo visudo                                       # 主檔
sudo visudo -f /usr/local/etc/sudoers.d/wheel     # drop-in
sudo visudo -c                                    # 完整驗證
```

執行 `visudo` 前可用 `EDITOR=vi`（或 `nano`、`vim`…）指定編輯器。

### 進階：在這台 dev VM 上免密碼 sudo

如果在這台單人開發用 VM 上不想一直輸密碼，可把規則改成 `NOPASSWD`：

```sh
echo '%wheel ALL=(ALL:ALL) NOPASSWD: ALL' \
    | sudo tee /usr/local/etc/sudoers.d/wheel >/dev/null
sudo visudo -c   # 確認語法無誤
```

代價：任何拿到 `rexwang` shell 的途徑（外洩的 SSH key、被攻陷的桌面
session、誤跑的惡意腳本）都會直接拿到 root，沒有第二道驗證。
獨立的開發 VM 沒問題，**請勿在共用 / 正式環境啟用**。

### 紀錄

sudo 的事件會送到 syslog，FreeBSD 上會落在 `/var/log/auth.log`
（也可從 `tail -f /var/log/messages` 看到）。失敗的驗證、被允許的指令、
以及 TTY 都會被記錄。

## 系統資訊快照

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 '
    echo "=== uname ===";   uname -a
    echo "=== uptime ===";  uptime
    echo "=== CPU ===";     sysctl hw.model hw.ncpu hw.machine
    echo "=== Memory ==="; sysctl hw.physmem hw.usermem hw.realmem
    echo "=== Disk ===";    df -h
    echo "=== Network ==="; ifconfig
    echo "=== Top processes ==="
    ps -axro user,pid,%cpu,%mem,command | head -15
'
```

主機規格摘要：Intel Core Ultra 7 255H、4 vCPU、約 16 GiB 記憶體、ZFS 儲存池
`zroot`（約 57 GiB 可用），單一網卡 `em0` 172.16.242.134/24。

## 安裝軟體：`pkg` 與 ports tree

FreeBSD 同時提供兩條安裝第三方軟體的路徑。**`pkg`** 是二進位套件管理器
——快速、預編好、自動處理相依。**Ports** 則是位於 `/usr/ports` 的原始碼
樹，由你在上面以自選選項 `make install`。兩者共用同一份套件資料庫，
所以無論從哪一邊裝，都會出現在 `pkg info` 裡。

**預設用 `pkg`。** 只有在需要打開某個預設關閉的編譯選項、想套用本地
patch、或 pkg repo 還沒有的版本時，才動 ports。

### `pkg` 速查表

```sh
# 重整 repo catalog（成本低；pkg 在過期時也會自動重整）。
sudo pkg update

# 搜尋
pkg search <pattern>               # 對 name + comment 做子字串比對
pkg search -L name -x '^foo[0-9]'  # 只在 name 欄位做 regex
pkg rquery '%n %v' '<pat>'         # 從 remote 取 name + version，便於 scripting

# 安裝 / 移除
sudo pkg install -y <pkg> ...      # -y 自動同意，可一次列多個套件
sudo pkg delete <pkg>              # 移除單一套件（相依保留）
sudo pkg autoremove                # 清掉沒人再用的孤兒相依

# 檢視
pkg info                           # 列出所有已安裝套件
pkg info -E <pat>                  # 回傳 0 代表已安裝（適合腳本判斷）
pkg info <pkg>                     # 單一套件的詳細資訊
pkg info -l <pkg>                  # 列出該套件安裝的所有檔案
pkg which /path/to/file            # 查某個檔案屬於哪個套件
pkg version -v                     # 比對 local 與 remote 版本

# 升級
sudo pkg upgrade -y                # 升級全部
sudo pkg upgrade -y <pkg>          # 只升級單一套件

# 鎖定 / 解鎖（避免被誤升級，例如測試用的工具鏈）
sudo pkg lock <pkg>
sudo pkg unlock <pkg>

# 資安
pkg audit -F                       # 抓最新漏洞資料庫，比對已安裝套件
```

Repository 設定位於 `/etc/pkg/FreeBSD.conf`（系統預設）與
`/usr/local/etc/pkg/repos/*.conf`（你自己的覆寫）。桌面 / 開發機建議用
`latest` 分支，不要用 `quarterly`。

### Ports tree

官方 ports tree 現在以 git 發布（portsnap 已退役）。clone 一次後用
git pull 更新：

```sh
sudo pkg install -y git                                    # 若尚未安裝
sudo git clone https://git.FreeBSD.org/ports.git /usr/ports
sudo git -C /usr/ports pull --ff-only                      # 後續更新
```

尋找 port（分類例如 `editors/`、`devel/`、`www/`、`sysutils/`、
`security/`、`lang/`、`x11/`）：

```sh
cd /usr/ports
ls editors/                        # 瀏覽某個分類
make search name=vim               # 跨整個 tree 搜尋
```

編譯並安裝某一個：

```sh
cd /usr/ports/editors/vim

sudo make showconfig               # 目前的選項
sudo make config-recursive         # 一次設定該 port 與所有相依的選項，
                                   # 避免編到一半才彈 dialog
sudo make install clean            # 編譯、安裝、再清掉 work/

# 之後
sudo make deinstall                # 移除這個 port
sudo make reinstall                # 改完選項後重編
```

若要進入更進階的 ports 流程——在 jail 裡乾淨地大量編譯、自架 pkg repo
——請安裝 **poudriere**（`pkg install -y poudriere`）。這就是官方
build cluster 在用的同一套機制。

### 不要隨意混用兩套

如果你從 ports 自編裝了某個套件，之後再 `sudo pkg upgrade`，
pkg 會直接把你的自編版本換成標準二進位（你切過的 option 也跟著還原）。
要不就把自編的套件 `pkg lock`，要不就乾脆全套改用 poudriere 自架的本地 repo。

## 安裝 XFCE 桌面環境（Xorg + LightDM，針對 VMware 調整）

套件組合：`xorg`（meta，會帶入 `xf86-video-vmware` 等驅動）、`xfce`（DE
meta）、`lightdm` + `lightdm-gtk-greeter`（顯示管理員與 GTK greeter）、
`open-vm-tools`（host 整合：剪貼簿、螢幕大小自動調整、guestinfo）。
規模約 400 套件、下載 591 MiB、磁碟佔用約 4 GiB。

```sh
# 1. 安裝
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y \
        xorg xfce lightdm lightdm-gtk-greeter open-vm-tools"

# 2. 設為開機自動啟動，並立即啟動服務
#    （單次 sudo session，密碼只需輸入一次）
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' sh -c '
        sysrc dbus_enable=YES lightdm_enable=YES \
              vmware_guestd_enable=YES moused_enable=YES
        service dbus start
        service moused start
        service vmware-guestd start
        service lightdm start
    '"

# 3. 從 SSH 端驗證（不需要 GUI 連線）
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    'pgrep -lf "lightdm|Xorg|dbus-daemon"; ls /var/log/lightdm/'
```

`pgrep` 應看到：`lightdm` 主程序、`Xorg :0 ... vt9 -novtswitch`、
`lightdm-gtk-greeter`，以及對應 seat 的 `dbus-daemon` 與 `at-spi2`。
log 位於 `/var/log/lightdm/{lightdm.log,seat0-greeter.log,x-0.log}`
與 `/var/log/Xorg.0.log`。

greeter 只會在 **VMware 的 console 視窗**內繪製，從 SSH 端看不到。
若 `service lightdm start` 之後 console 仍停在文字 VT，按 `Ctrl+Alt+F9`
切到 vt9（Xorg 預設綁在這上面）。greeter 的 session 下拉選單預設為
*Xfce Session*。

## Java 工具鏈（OpenJDK 21 + Maven + Gradle）

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y openjdk21 maven gradle"
```

6 個套件、下載 304 MiB、磁碟佔用 490 MiB。會帶入
`openjdk21 21.0.10+7.1`、`maven 3.8.9`（FreeBSD port 落後 upstream
3.9.x，多數情境足夠；若需更新版本請改在專案內用 `maven-wrapper`）、
`gradle 9.3.1`，以及 `javavmwrapper`、`alsa-lib`、`maven-wrapper`。

`javavmwrapper` 已將目前選用的 JDK 暴露在 `/usr/local/bin/java`，
所以 `java`/`javac` 可直接使用，毋須額外設定。某些以環境變數查找
`JAVA_HOME` 的工具（部分 IDE 端的 gradle wrapper 等）需要明確 export，
這部分由下方 `~/.zshrc` 處理。

驗證：

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    'java -version; mvn -v | head -1; gradle -v | grep ^Gradle'
# openjdk version "21.0.10" 2026-01-20
# Apache Maven 3.8.9 (e26b057cc3a17459358ef53e4d0e2e381bf08a1c)
# Gradle 9.3.1
```

## Powerlevel10k（p10k）zsh 主題 + MesloLGS NF 字型

`git` 是 clone 必要工具：

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y git"
```

以 `rexwang` 身分安裝主題並套用 *rainbow* preset：

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 '
    git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
    cp ~/powerlevel10k/config/p10k-rainbow.zsh ~/.p10k.zsh
'
```

寫入起始版的 `~/.zshrc`（instant-prompt 區塊**必須**保留在檔案最上方，
位於任何可能向使用者要求輸入的程式碼之前）：

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 'cat > ~/.zshrc' <<'ZSHRC'
# ~/.zshrc

# Powerlevel10k instant prompt — 須保留在檔案頂端附近。
if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
  source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
fi

# Java 工具鏈
export JAVA_HOME=/usr/local/openjdk21
export PATH="$JAVA_HOME/bin:$PATH"

# 歷史紀錄
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=10000
setopt SHARE_HISTORY HIST_IGNORE_DUPS HIST_IGNORE_SPACE

# 常用預設
setopt AUTO_CD AUTO_PUSHD PUSHD_IGNORE_DUPS
bindkey -e
autoload -Uz compinit && compinit

# Powerlevel10k 主題
source ~/powerlevel10k/powerlevel10k.zsh-theme
[[ -f ~/.p10k.zsh ]] && source ~/.p10k.zsh
ZSHRC
```

要重新調整外觀，隨時執行 `p10k configure`——精靈需要互動式 TTY。
寫完後可用 `zsh -n ~/.zshrc` 做語法檢查。

### MesloLGS NF 字型（rainbow preset 的 glyph 必備）

rainbow preset 會繪製 Powerline 箭頭與開發圖示 glyph，需要顯示端的終端機
裝有 Nerd Font，否則會看到豆腐方塊。

```sh
# 1. 將四個 .ttf 抓到 /tmp/meslo（不需 sudo）
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 '
    set -e
    mkdir -p /tmp/meslo && cd /tmp/meslo
    for f in "Regular" "Bold" "Italic" "Bold Italic"; do
        enc=$(printf "%s" "$f" | sed "s/ /%20/g")
        curl -fsSL -o "MesloLGS NF $f.ttf" \
            "https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20${enc}.ttf"
    done
'

# 2. 系統層級安裝並重整 fontconfig 快取
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' sh -c '
        mkdir -p /usr/local/share/fonts/MesloLGS-NF
        cp /tmp/meslo/*.ttf /usr/local/share/fonts/MesloLGS-NF/
        chmod 644 /usr/local/share/fonts/MesloLGS-NF/*.ttf
        fc-cache -f /usr/local/share/fonts
    '"

# 3. 驗證
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 'fc-list | grep -i MesloLGS'
```

接著到 **XFCE Terminal Emulator** 內：*Edit → Preferences → Appearance →
Font → MesloLGS NF Regular*。若是從本機 SSH 進來，請在本機終端機端
也設定相同字型。

## C/C++ 工具鏈（gcc15）

FreeBSD 15.0 的 base 已內建 **clang 19.1.7**（即 `cc`/`c++`），開箱即用。
若還想要最新的 GCC：

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y gcc15"
```

4 個套件（`gcc15`、`binutils`、`mpc`、`mpfr`）、下載 117 MiB、
磁碟佔用 556 MiB。執行檔位於 `/usr/local/bin/gcc15`、
`/usr/local/bin/g++15`，runtime 函式庫（`libstdc++.so.6`、
`libgcc_s.so.1`）位於 `/usr/local/lib/gcc15/`——需要散布二進位時請以
`-Wl,-rpath=/usr/local/lib/gcc15` 連結，讓執行時找得到正確版本。
（使用 `USES=compiler`/`USE_GCC` 的 ports 會自動處理。）

若還需要比 base 更新的 Clang，可加裝 `pkg install -y llvm22`，
會提供 `/usr/local/bin/clang22` 與 `clang++22`（版本化命名，不會取代 base）。

### Hello world 編譯測試

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 '
    set -e
    mkdir -p ~/hello && cd ~/hello

    cat > hello.c <<EOF
#include <stdio.h>
int main(void) {
    printf("Hello from C, built by gcc15 on FreeBSD!\n");
    return 0;
}
EOF

    cat > hello.cpp <<EOF
#include <iostream>
#include <string_view>
int main() {
    constexpr std::string_view who = "C++23";
    std::cout << "Hello from " << who << ", built by g++15 on FreeBSD!\n";
}
EOF

    gcc15 -O2 -Wall -Wextra -o hello_c   hello.c
    g++15 -O2 -Wall -Wextra -std=c++23 \
          -Wl,-rpath=/usr/local/lib/gcc15 \
          -o hello_cpp hello.cpp

    ./hello_c
    ./hello_cpp
    ldd ./hello_cpp | head
'
```

預期結果：兩支執行檔分別印出 hello 訊息。`ldd hello_cpp` 應顯示
`libstdc++.so.6` 與 `libgcc_s.so.1` 解析到 `/usr/local/lib/gcc15/`
（代表 rpath 生效）。

## 環境啟用過程的歷史紀錄（如何走到現在這個狀態）

最初有三道權限提升的牆，記錄下來以備虛擬機被重置時參考。

1. **`sudo` 失效**——系統已安裝 `sudo`，但 `rexwang` 沒有任何 sudoers 條目，
   因此會靜默失敗（exit 1，沒有任何輸出）。
2. **`su` 失效**——FreeBSD 預設的 `/etc/pam.d/su` 只允許 `wheel` 群組成員 `su`
   到 root。非 wheel 使用者會在密碼提示**之前**就被拒絕，顯示 `su: Sorry`，
   即使密碼正確也沒用。
3. **直接以 `root@` SSH 登入已被停用**——無論密碼為何，都會回應
   `Permission denied (publickey,keyboard-interactive)`。

兩個值得記住的 heredoc 陷阱：

- 用 `ssh -tt` + heredoc 來驅動 `su` 不可行：`tcsh` 啟動時會執行
  `resizewin`，向終端機送出游標位置查詢並吃掉早期的 stdin，導致 `su -`
  之後的指令被悄悄丟失。
- 用 `pexpect` 驅動 pty 可行，但要注意 prompt 的正則：必須允許 `Password`
  與 `:` 之間有文字（`Password for rexwang@mybsd:`）。

解開封鎖的關鍵只需要一道指令，但必須在**虛擬機的 console** 上以 root 執行
（無法走 SSH）：

```sh
pw groupmod wheel -m rexwang
```

之後其餘步驟皆可從一般 SSH session 裡腳本化完成：安裝 zsh、寫入
`/usr/local/etc/sudoers.d/wheel`、`chsh -s /usr/local/bin/zsh rexwang`、最後
以 `visudo -c` 驗證。實際使用的腳本：

- `/tmp/install_zsh.py`——pexpect 驅動：`ssh → su → pkg install -y zsh`。
- `/tmp/configure_shell_sudo.py`——pexpect 驅動，負責更新 `/etc/shells`、
  執行 `chsh`、寫入 `/usr/local/etc/sudoers.d/wheel` 並以 `visudo -c` 驗證。
  指令之間以 `__DONE_$?__` 哨符分隔，避免輸出中包含 `# ` 時讓 prompt 比對
  失準。

若本機尚未安裝 pexpect：

```sh
pip3 install pexpect    # 4.9.0
```
