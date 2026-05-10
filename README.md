# FreeBSD VM session notes

Target host: `mybsd` at `172.16.242.134` (FreeBSD 15.0-RELEASE-p8, VMware VM).
Login user: `rexwang`. Same password is used for `rexwang` login, `su`, and
`sudo` on this host — set it in `$PW` before running the commands below
(don't commit the value):

```sh
read -rs PW && export PW   # type the password, then Enter
```

## Current bootstrap state

- `rexwang` is in `wheel` (groups: `0(wheel),1001(rexwang)`).
- `%wheel ALL=(ALL:ALL) ALL` is enabled via `/usr/local/etc/sudoers.d/wheel`
  (mode 0440, root:wheel). `visudo -c` parses clean.
- `zsh 5.9_5` is installed at `/usr/local/bin/zsh`. `/etc/shells` already lists
  it (and `/usr/local/bin/rzsh`).
- `rexwang`'s login shell is `/usr/local/bin/zsh` (`getent passwd rexwang`).
- Direct `root@` SSH login remains **disabled** — escalate via `sudo`.
- Xorg + XFCE + LightDM are installed; `dbus`, `moused`, `vmware-guestd`,
  `lightdm` are all enabled at boot. The greeter runs on **vt9**.
- Java toolchain: `openjdk21` 21.0.10, `maven` 3.8.9, `gradle` 9.3.1
  (selector via `javavmwrapper`).
- Zsh theme: **Powerlevel10k** at `~/powerlevel10k`, sourced from
  `~/.zshrc`, configured via `~/.p10k.zsh` (rainbow preset). MesloLGS NF
  installed system-wide at `/usr/local/share/fonts/MesloLGS-NF/`.
- C/C++ toolchain: base clang 19.1.7 (as `cc`/`c++`) plus `gcc15` 15.2.0
  from pkg (`gcc15`, `g++15` at `/usr/local/bin`, runtime libs at
  `/usr/local/lib/gcc15/`).

So the simple operational pattern from here on is just `sshpass + sudo -S`.
No `su`, no `pexpect` needed unless something resets the wheel/sudoers state.

## SSH connection (non-interactive, via sshpass)

`sshd` advertises `keyboard-interactive` only — do **not** force
`PreferredAuthentications=password` or you get `Permission denied`.

```sh
sshpass -p "$PW" ssh \
    -o StrictHostKeyChecking=no \
    -o UserKnownHostsFile=/dev/null \
    rexwang@172.16.242.134 '<remote command>'
```

If you ever need pexpect again, the SSH password prompt is
`Password for rexwang@mybsd:` — match it with `[Pp]assword[^:]*:` (text
between `Password` and the trailing `:`).

## Running privileged commands

```sh
# One-shot privileged command (outer "..." so $PW expands locally;
# the literal password ends up in the remote stdin, never on a remote argv)
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y <package>"

# Quick sanity check
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' id"
# -> uid=0(root) gid=0(wheel) groups=0(wheel),5(operator)
```

### How sudo is configured on this box

`/usr/local/etc/sudoers.d/wheel` contains exactly one rule:

```
%wheel ALL=(ALL:ALL) ALL
```

Read as: members of group `wheel` may, from any host (`ALL`), run any
command (`ALL`), as any target user (`ALL`) and any target group (`ALL`),
**after authenticating with their own password**. `rexwang` is in `wheel`,
so the rule applies. Root's password is irrelevant to sudo — it always
asks for *your* password (i.e. `$PW` in our setup).

Sudo caches that authentication for 5 minutes per terminal by default,
so chained `sudo` calls in the same shell don't keep prompting.

### Common usage patterns

```sh
# Interactive — what you'll use 99% of the time on the console.
sudo pkg install -y <package>      # prompts for your password

# Read password from stdin (scripts / non-interactive over SSH).
echo "$PW" | sudo -S -p '' <command>

# Several privileged steps in one credential check (avoids re-prompts and
# lets you put a multi-line script in one place).
sudo sh -c '
    sysrc some_enable=YES
    service some start
'

# Open an interactive root shell (keeps your $HOME and env mostly intact).
sudo -i        # full login shell as root (cd to /root, fresh env)
sudo -s        # shell as root in current dir, partial env preserved

# Run a single command as a different non-root user.
sudo -u rexwang whoami    # -> rexwang

# Re-run the previous command with sudo prepended (handy after a
# permission-denied failure).
!!  →  sudo !!

# Preserve your current environment (PATH, EDITOR, etc.) — useful when
# pip/cargo/etc. complain about a missing var under sudo.
sudo -E <command>
```

### Useful flags

| Flag | What it does |
|---|---|
| `-l` | List what *you* are allowed to run via sudo. |
| `-v` | Refresh the credential cache without running a command. |
| `-k` | Forget the cached credential (force re-prompt next time). |
| `-n` | Non-interactive; fail immediately if a password is needed. |
| `-S` | Read password from stdin (paired with `-p ''` to silence prompt). |
| `-E` | Preserve environment variables. |
| `-i` / `-s` | Login shell / non-login shell as the target user. |
| `-u <user>` | Run as a non-root user (default target is root). |

### Editing sudoers safely

Never edit `/usr/local/etc/sudoers` or files in `sudoers.d/` directly —
a syntax error locks everyone out of sudo. Use `visudo`, which validates
on save:

```sh
sudo visudo                                       # main file
sudo visudo -f /usr/local/etc/sudoers.d/wheel     # a drop-in
sudo visudo -c                                    # validate everything
```

`EDITOR=vi` (or `nano`, `vim`, …) before `visudo` picks the editor.

### Optional: passwordless sudo for this dev VM

If you don't want to keep typing your password on this single-user VM,
swap the rule to `NOPASSWD`:

```sh
echo '%wheel ALL=(ALL:ALL) NOPASSWD: ALL' \
    | sudo tee /usr/local/etc/sudoers.d/wheel >/dev/null
sudo visudo -c   # confirm parsed OK
```

Trade-off: anyone who gets a shell as `rexwang` (e.g. via a leaked SSH
key, a compromised desktop session, or a malicious script you run) gets
instant root with no second factor. Fine for an isolated dev VM,
**don't do this on a shared / production host**.

### Logs

`sudo` events go to syslog; on FreeBSD they land in `/var/log/auth.log`
(also visible via `tail -f /var/log/messages`). Failed authentications,
allowed commands, and TTY are all recorded.

## System info snapshot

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

Findings: Intel Core Ultra 7 255H, 4 vCPU, ~16 GiB RAM, ZFS pool `zroot`
(~57 GiB free), single NIC `em0` 172.16.242.134/24.

## Installing software: `pkg` and the ports tree

FreeBSD has two coexisting paths to install third-party software. **`pkg`**
is the binary package manager — fast, pre-built, dependency-resolved.
**Ports** is a source tree at `/usr/ports` where you `make install` from
upstream sources with whatever options you flip. They share the same package
database, so installs from either show up in `pkg info`.

**Default to `pkg`.** Reach for ports only when you need a build option
that's off by default, want to apply a local patch, or need a version
that hasn't landed in the pkg repo yet.

### `pkg` cheat-sheet

```sh
# Refresh the repo catalog (cheap; pkg auto-refreshes when stale anyway).
sudo pkg update

# Search
pkg search <pattern>             # substring match on name + comment
pkg search -L name -x '^foo[0-9]'  # regex restricted to name field
pkg rquery '%n %v' '<pat>'       # remote: name + version, scriptable

# Install / remove
sudo pkg install -y <pkg> ...    # -y assumes yes, accepts multiple names
sudo pkg delete <pkg>            # remove (its dependencies stay)
sudo pkg autoremove              # prune orphan dependencies

# Inspect
pkg info                         # list everything installed
pkg info -E <pat>                # exit 0 iff installed (good for scripts)
pkg info <pkg>                   # detail for one package
pkg info -l <pkg>                # list files installed by it
pkg which /path/to/file          # which package owns this file
pkg version -v                   # local vs remote version, all packages

# Upgrade
sudo pkg upgrade -y              # upgrade everything
sudo pkg upgrade -y <pkg>        # one package only

# Pin / unpin (block accidental upgrades, e.g. for a tested toolchain)
sudo pkg lock <pkg>
sudo pkg unlock <pkg>

# Security
pkg audit -F                     # fetch vuln DB, list affected installed pkgs
```

Repository config lives in `/etc/pkg/FreeBSD.conf` (system defaults) and
`/usr/local/etc/pkg/repos/*.conf` (your overrides). The `latest` branch
is recommended over `quarterly` for desktops/dev boxes.

### Ports tree

The official ports tree is now distributed via git (portsnap was retired).
Clone once, pull to update:

```sh
sudo pkg install -y git                                    # if not already
sudo git clone https://git.FreeBSD.org/ports.git /usr/ports
sudo git -C /usr/ports pull --ff-only                      # update later
```

Find a port (categories like `editors/`, `devel/`, `www/`, `sysutils/`,
`security/`, `lang/`, `x11/`):

```sh
cd /usr/ports
ls editors/                        # browse a category
make search name=vim               # search across the whole tree
```

Build and install one:

```sh
cd /usr/ports/editors/vim

sudo make showconfig               # current options
sudo make config-recursive         # tick options for this port + all deps,
                                   # so dialogs don't pop mid-build
sudo make install clean            # compile, install, then wipe work/

# Later
sudo make deinstall                # remove this port
sudo make reinstall                # rebuild after toggling options
```

For a heavier ports workflow — building lots of ports cleanly in jails,
serving your own pkg repo — install **poudriere** (`pkg install -y
poudriere`). It's the same machinery the official build cluster uses.

### Don't freely mix the two

If you build a port locally, then run `sudo pkg upgrade`, pkg will happily
replace your custom build with the standard binary (option flags reset).
Either keep your custom builds in `pkg lock`, or commit to a poudriere-
backed local repo for everything.

## XFCE desktop install (Xorg + LightDM, VMware-tuned)

The package set: `xorg` (full meta — pulls `xf86-video-vmware` and friends),
`xfce` (DE meta), `lightdm` + `lightdm-gtk-greeter` (display manager and
GTK greeter), `open-vm-tools` (host integration: clipboard, screen resize,
guestinfo). Footprint: ~400 packages, 591 MiB download, ~4 GiB on-disk.

```sh
# 1. Install
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y \
        xorg xfce lightdm lightdm-gtk-greeter open-vm-tools"

# 2. Enable services at boot and start them now (single sudo session
#    so the password is prompted only once)
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' sh -c '
        sysrc dbus_enable=YES lightdm_enable=YES \
              vmware_guestd_enable=YES moused_enable=YES
        service dbus start
        service moused start
        service vmware-guestd start
        service lightdm start
    '"

# 3. Verify from the SSH side (no GUI access required)
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    'pgrep -lf "lightdm|Xorg|dbus-daemon"; ls /var/log/lightdm/'
```

Expected to see in `pgrep`: `lightdm` supervisor, `Xorg :0 ... vt9 -novtswitch`,
`lightdm-gtk-greeter`, plus per-seat `dbus-daemon` and `at-spi2`. Logs land in
`/var/log/lightdm/{lightdm.log,seat0-greeter.log,x-0.log}` and
`/var/log/Xorg.0.log`.

The greeter only renders on the **VMware console window** — there's nothing
to view from SSH. If the console is on a text VT after `service lightdm
start`, press `Ctrl+Alt+F9` (Xorg attaches to vt9). The greeter's session
dropdown defaults to *Xfce Session*.

## Java toolchain (OpenJDK 21 + Maven + Gradle)

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y openjdk21 maven gradle"
```

6 packages, 304 MiB download / 490 MiB on-disk. Pulls
`openjdk21 21.0.10+7.1`, `maven 3.8.9` (the FreeBSD port lags upstream
3.9.x — fine for most uses, swap to `pkg install maven-wrapper` per-project
if you need newer), `gradle 9.3.1`, plus `javavmwrapper`, `alsa-lib`,
`maven-wrapper`.

`javavmwrapper` already exposes the active JDK at `/usr/local/bin/java`,
so plain `java`/`javac` work without further config. Tools that look up
`JAVA_HOME` by environment (some IDE-side gradle wrappers, etc.) want it
exported — handled by `~/.zshrc` below.

Verify:

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    'java -version; mvn -v | head -1; gradle -v | grep ^Gradle'
# openjdk version "21.0.10" 2026-01-20
# Apache Maven 3.8.9 (e26b057cc3a17459358ef53e4d0e2e381bf08a1c)
# Gradle 9.3.1
```

## Powerlevel10k (p10k) zsh theme + MesloLGS NF font

`git` is required for the clone:

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y git"
```

Install the theme as `rexwang` and stage the *rainbow* preset:

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 '
    git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/powerlevel10k
    cp ~/powerlevel10k/config/p10k-rainbow.zsh ~/.p10k.zsh
'
```

Drop a starter `~/.zshrc` (the instant-prompt header **must** stay near
the top, before any code that could prompt the user):

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 'cat > ~/.zshrc' <<'ZSHRC'
# ~/.zshrc

# Powerlevel10k instant prompt — must stay close to the top.
if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
  source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
fi

# Java toolchain
export JAVA_HOME=/usr/local/openjdk21
export PATH="$JAVA_HOME/bin:$PATH"

# History
HISTFILE=~/.zsh_history
HISTSIZE=10000
SAVEHIST=10000
setopt SHARE_HISTORY HIST_IGNORE_DUPS HIST_IGNORE_SPACE

# Sensible defaults
setopt AUTO_CD AUTO_PUSHD PUSHD_IGNORE_DUPS
bindkey -e
autoload -Uz compinit && compinit

# Powerlevel10k theme
source ~/powerlevel10k/powerlevel10k.zsh-theme
[[ -f ~/.p10k.zsh ]] && source ~/.p10k.zsh
ZSHRC
```

Re-style anytime via `p10k configure` — the wizard needs an interactive TTY.
Sanity check the file with `zsh -n ~/.zshrc`.

### MesloLGS NF font (required for the rainbow preset glyphs)

The rainbow preset draws Powerline arrows and dev-icon glyphs that need a
Nerd Font on the *display* terminal. Without one, you'll see tofu boxes.

```sh
# 1. Fetch the four .ttf files into /tmp/meslo (no sudo needed)
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 '
    set -e
    mkdir -p /tmp/meslo && cd /tmp/meslo
    for f in "Regular" "Bold" "Italic" "Bold Italic"; do
        enc=$(printf "%s" "$f" | sed "s/ /%20/g")
        curl -fsSL -o "MesloLGS NF $f.ttf" \
            "https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20${enc}.ttf"
    done
'

# 2. Install system-wide and refresh fontconfig cache
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' sh -c '
        mkdir -p /usr/local/share/fonts/MesloLGS-NF
        cp /tmp/meslo/*.ttf /usr/local/share/fonts/MesloLGS-NF/
        chmod 644 /usr/local/share/fonts/MesloLGS-NF/*.ttf
        fc-cache -f /usr/local/share/fonts
    '"

# 3. Verify
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 'fc-list | grep -i MesloLGS'
```

Then in the **XFCE Terminal Emulator**: *Edit → Preferences → Appearance →
Font → MesloLGS NF Regular*. For a local terminal SSHing in, set the same
font on the local side.

## C/C++ toolchain (gcc15)

Base FreeBSD 15.0 already ships **clang 19.1.7** as `cc`/`c++` — that's the
default C/C++ compiler and works out of the box. To add the latest GCC:

```sh
sshpass -p "$PW" ssh ... rexwang@172.16.242.134 \
    "echo \"$PW\" | sudo -S -p '' pkg install -y gcc15"
```

4 packages (`gcc15`, `binutils`, `mpc`, `mpfr`), 117 MiB download /
556 MiB on-disk. Binaries land at `/usr/local/bin/gcc15`,
`/usr/local/bin/g++15`. Runtime libs (`libstdc++.so.6`, `libgcc_s.so.1`)
at `/usr/local/lib/gcc15/` — link with `-Wl,-rpath=/usr/local/lib/gcc15`
so distributed binaries find them at runtime. (For ports using
`USES=compiler`/`USE_GCC` this happens automatically.)

If you need a newer Clang than base, add `pkg install -y llvm22` — gives
`/usr/local/bin/clang22` and `clang++22` (versioned, doesn't replace base).

### Hello-world test compile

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

Expected: both binaries print their hello message. `ldd hello_cpp` should
resolve `libstdc++.so.6` and `libgcc_s.so.1` from `/usr/local/lib/gcc15/`
(proof the rpath took effect).

## Bootstrap history (how we got here)

Initial state had three privilege walls — recorded for future reference in
case the VM is reset.

1. **`sudo` blocked** — `sudo` was installed but `rexwang` had no sudoers
   entry, so it failed silently (exit 1, no output).
2. **`su` blocked** — FreeBSD's default `/etc/pam.d/su` restricts `su` to
   root to members of `wheel` only. Non-wheel users get `su: Sorry` *before*
   the password prompt, so even the correct root password is useless.
3. **Direct `root@` SSH disabled** — `Permission denied (publickey,
   keyboard-interactive)` regardless of password.

Two heredoc gotchas worth remembering:

- `ssh -tt` + heredoc to drive `su` does not work: `tcsh`'s startup runs
  `resizewin`, which sends a terminal cursor query and eats the early stdin,
  so commands following `su -` are silently lost.
- Driving the pty with `pexpect` works, but watch the prompt regex — it must
  allow text between `Password` and `:` (`Password for rexwang@mybsd:`).

The unblock required exactly one command on the **VM console** (not SSH):

```sh
pw groupmod wheel -m rexwang
```

After that, the rest was scriptable from a normal SSH session: install zsh,
write `/usr/local/etc/sudoers.d/wheel`, `chsh -s /usr/local/bin/zsh rexwang`,
`visudo -c` to validate. Scripts used:

- `/tmp/install_zsh.py` — pexpect driver: `ssh → su → pkg install -y zsh`.
- `/tmp/configure_shell_sudo.py` — pexpect driver that updates `/etc/shells`,
  `chsh`, and writes `/usr/local/etc/sudoers.d/wheel` with `visudo -c`
  validation. Uses a `__DONE_$?__` sentinel between commands so the prompt
  matcher doesn't mis-sync on output containing `# `.

If you need pexpect locally:

```sh
pip3 install pexpect    # 4.9.0
```
