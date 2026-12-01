# Debian 13 laptop setup kit

Scripts + guide that turn a fresh **Debian 13.7 "trixie"** netinst install into a lean GNOME 48
desktop with tiling and the "Gooey" frosted-glass look, dual-booting the existing Ubuntu on the same laptop.
`README.md` is the public showcase + install guide; the published guide is `guide.html` →
https://claude.ai/artifact/F62ZrkQMFMyFxCmGKEMHXu (republish with the Artifact tool, passing that `url`).

## Where things are
- **Git repo (main copy):** `~/Documents/debian13-setup` on the laptop, remote
  `github.com/kkattmos/my-debian-desktop-setup` (will be **public**; the user pushes, Claude only commits).
  `commands.txt` is an old pasted chat reply: keep it out of commits.
- **Ventoy USB stick** (exFAT, `/dev/sda1`), folder `debian-install/debian13-setup`; may be older than the repo.
  Mount point differs per machine:
  - on the Debian laptop: `/media/kkattmos/Ventoy/debian-install`
  - on the other machine: `/run/media/kkattmos/Ventoy/debian-install`
- exFAT has no Unix permissions: always run scripts as `bash script.sh`, never `./script.sh`.
- After editing files on the stick, run `sync` before telling the user to unplug it.
- Claude sessions usually run **on the laptop itself** (hostname `420pc`, the Claude desktop app, inside the
  user's GNOME session). There Claude can read state and run non-sudo commands directly; sudo needs the
  user's password, so sudo steps and interactive prompts (Seafile login etc.) are still run by the user.

## Target machine
- Laptop "420pc" (Dell Inspiron 14 5440): Intel Core 7 150U + NVIDIA GeForce MX570 A (desktop runs on Intel; NVIDIA driver installed by hand, see Status), 32+ GB RAM, UEFI + Secure Boot, Realtek RTL8852BE Wi-Fi
  (rtw89 driver, needs `firmware-realtek`), Intel SOF audio, Goodix fingerprint reader `27c6:631c` (libfprint `goodixmoc`, in Debian 13), 1 TB NVMe `nvme0n1`, screen 2240×1400 (16:10), battery ~42 Wh (80% health).
- User `kkattmos` (uid 1000). Chulalongkorn student: ChulaWiFi is WPA2-Enterprise PEAP/MSCHAPv2,
  domain match `wifi.it.chula.ac.th`, no CA cert (copied from the Ubuntu NetworkManager profile).
  eduroam: same credentials, identity `<ID>@eduroam.chula.ac.th`, anonymous `anonymous@eduroam.chula.ac.th`,
  domain match `it.chula.ac.th` (its RADIUS cert is CN=it.chula.ac.th, so the `wifi.` suffix fails). Priorities:
  ChulaWiFi 10, eduroam 5, everything else 0.
- The Seafile server is reached over **Tailscale** (tailnet address), so Tailscale must be up before SeaDrive.

## Disk layout (as installed)
```
p1  1 GB   EFI (shared with Ubuntu, not formatted)
p2  466 GB Ubuntu ext4 (still in use; later absorbed by 90-absorb-ubuntu.sh)
p3  185 GB LUKS2 -> nvme0n1p3_crypt -> Btrfs  (Debian /)
p7  1 GB   ext4 /boot (placed at the END of the old p3 space on purpose)
p4, p5     150 GB ext4 each, unknown data - never touch
p6  763 MB Ubuntu swap (unencrypted - Debian must NOT use it; zram instead)
```
Btrfs subvolumes: `@rootfs` → `/` (installer's name, kept), `@home`, `@snapshots` → `/.snapshots`,
`@var_log`, `@var_cache`, `@docker` → `/var/lib/docker`. Mount options `noatime,compress=zstd:1`,
fstab uses `UUID=<btrfs fs uuid>`. Snapper snapshots only `/` (apt pre/post, keep 10).

## Decisions (agreed with the user - don't re-litigate)
- Normal graphical installer (user rejected Expert mode). Manual partitioning, LUKS kept.
- Minimal GNOME 48 from individual packages (no `gnome-core`, no GDM), APT with no recommends.
- Tiling: **Tiling Shell** extension (Forge unmaintained, Pop Shell not packaged).
- Login manager: **Ly 1.4.1** built from source with **Zig 0.16.0**, `-Denable_x11_support=false`
  (Ly is not packaged in Debian). Runs on tty2 (`ly@tty2.service`).
- Firefox ESR, no Chrome in the scripts (the user installed Chrome by hand anyway, see Status). ONLYOFFICE, Docker CE, Tailscale from their official APT repos.
- Docker and PhotoPrism are installed but OFF at boot; toggled with the `svc` zsh function.
- PhotoPrism: native `.deb` (not Docker), SQLite, user service.
- SeaDrive: **CLI** AppImage as a systemd **user** service + `loginctl enable-linger` (starts at boot).
- Neovim: upstream release tarball (Debian's 0.10 is too old) + LazyVim (+ lang.clangd + dap.core extras; `cpp.lua` maps `F5`/`<leader>cb`
  = compile + run in a Snacks terminal - `<leader>cr` is LSP rename, keep it; its nvim-dap opts replace the clangd extra's
  "Launch file" with "Build & debug current file" (`terminal = "integrated"` so cin works in the dap-ui console;
  the trailing `Error("EOF while parsing")` there is codelldb-launch, harmless; dap-ui is NOT auto-closed on exit -
  LazyVim's auto-close hid the program output)); `markdown.lua` (2026-10-12): in `.md` files diagnostics are
  signs only (inline virtual text broke render-markdown's tables; `.ipynb` keeps it), markdownlint gets
  `--config ~/.config/nvim/.markdownlint-cli2.yaml` (MD013 line length + MD060 table spacing off); `.ipynb` via
  jupytext.nvim + molten-nvim (python venv `~/.local/share/nvim-py`, also the `python3` kernel, with
  numpy/scipy/matplotlib/pandas/sympy). Colab-like layout (2026-10-03): jupytext **Markdown** style (not `# %%`),
  render-markdown draws the cells, otter.nvim gives pyright in code blocks, kernel auto-starts on open,
  `Alt+Enter` = run + next cell. `~/.config/jupytext/jupytext.toml` hides the notebook metadata header.
  Inline plots (2026-10-03): notebooks run in **kitty** (`nb` zsh function, `nvim-notebook.desktop` = default for
  `application/x-ipynb+json`), image.nvim kitty backend + ImageMagick (`magick_cli`); only when `$KITTY_WINDOW_ID`
  is set, else plots pop up in Loupe. Ptyxis stays the default terminal. kitty is on the blur whitelist.
  Text consoles (2026-10-13): zshrc starts `cage -- kitty -o background_opacity=1` on a tty login
  (`-o login`, `$TTY == /dev/tty[0-9]*`, `XDG_SESSION_TYPE == tty`; not run in a loop, Ctrl+D = plain console;
  errors in `~/.cache/cage.log`); cage is in 36's package list. Ly session **"Kitty"**
  (`dotfiles/wayland-sessions/kitty.desktop` → `/usr/share/wayland-sessions/`, installed by 36 with sudo): same
  cage + kitty, picked in Ly's session list; quitting kitty returns to Ly. Installed on the laptop 2026-10-13: list is
  0 shell, 1 gnome-wayland, 2 gnome, 3 kitty; saved `kkattmos:2` = GNOME, so the default stayed GNOME. `tty.lua`: when `TERM=linux`, mini.icons ascii +
  every LazyVim/snacks-picker icon stripped to ASCII, plain lualine/bufferline/gitsigns/which-key/noice symbols.
  Console font (by hand, not scripted): `/etc/default/console-setup` TerminusBold 14x28.
- Shell: plain zsh + **Powerlevel10k** (git clone to `~/.local/share/powerlevel10k`, no oh-my-zsh; user wanted the
  `p10k configure` wizard, 2026-09-28 - replaced Starship) + Debian-packaged plugins, one `~/.zshrc`.
  `~/.p10k.zsh` holds the wizard's answers and is never overwritten.
- STM32CubeIDE **1.9.1** (course requirement) needs `libncurses5`/`libtinfo5` from Debian 12
  (sha256-pinned in 10-system.sh) and a `GDK_BACKEND=x11` wrapper. NOTE: the laptop actually has
  `st-stm32cubeide-1.19.0` (ST's .deb bundle, installed by hand); 40-stm32cubeide.sh still targets 1.9.1 -
  ask the user before changing either.
- Thai fallback font: **Sarabun** (not packaged; per-user). Its `<prefer>` lists Noto Sans/DejaVu first so Latin is
  unchanged; monospace keeps TLWG. Test fallback with `fc-match -s` + first font whose charset has `e01-e3a`
  (plain `fc-match Family:lang=th` just returns the named family).
- Packet Tracer 9.0.1 from the Ubuntu .deb (libfuse2 is satisfied by libfuse2t64).
- Terminal: **Ptyxis 48.5** replaces GNOME Console (Console 48 has no palette UI). Per-user dconf profile:
  palette **`'Gooey'`** (built-in; replaced Tokyo Night 2026-09-29), opacity **0.70**, font
  `JetBrainsMono Nerd Font 12`, dark. fastfetch runs from ~/.zshrc above the p10k instant prompt only when
  `$PTYXIS_VERSION` is set and `SHLVL==1` (desktop SHLVL is 0). cava uses pipewire input.
- **"Gooey everywhere" look** (2026-09-29, 37-desktop-look.sh). Palette: navy `#0D101B`, raised `#1F222D`,
  hover `#2A2E3C`, blue `#6488C4`, bright blue `#97BBF7`, off-white `#EBEEF9`; the 16 ANSI colours are in
  `dotfiles/nvim/lua/plugins/colorscheme.lua`.
  - **Blur my Shell** live blur ONLY on `org.gnome.Ptyxis`, `org.gnome.Nautilus`, `firefox-esr` (sigma 22,
    `dynamic-opacity=false`, `opacity=255`). User chose live blur over static+vivid (colour boost only works in
    static mode). Top bar: **static** (wallpaper-only) blur, pipeline `pipeline_gooey_panel`, brightness 0.30.
    Settings live in `dotfiles/dconf/blur-my-shell.ini` (from `dconf dump`, applied with `dconf load`).
  - Battery (measured 2026-09-29): live blur on every app + top bar = +3.7-4.2 W. Current set: +0.03 W idle,
    +1.2 W terminal scrolling, +1.4-2.0 W while blurred Firefox is visible (user kept Firefox blurred).
  - Every other libadwaita app: SOLID Gooey navy via `~/.config/gtk-4.0/gtk.css` (not blurred, so must be opaque);
    Files keeps 70% navy (`window.view`); Ptyxis excluded (`:not(.ptyxis-window)`).
  - Shell (dock, quick settings, calendar, menus, notifications, dialogs, OSD, Alt+Tab): own stylesheet-only
    extension **`gooey-dock@kkattmos`** (display name "Gooey Shell" - the uuid stays, see lessons).
  - Own extension **`workspace-label@kkattmos`** (workspace name in the top bar, click to rename).
  - Also enabled: **Switch Workspace** (`switchWorkSpace@sun.wxg@gmail.com`, `Ctrl+Above_Tab`).
    `System_Monitor@bghome.gmail.com` is a stale enabled-list entry with no files; 31 drops it.
  - Own extension **`tidy-session@kkattmos`** (2026-11-01): `Super+B` = `firefox-esr --new-window`, `Super+C` = move
    Claude's single window to this workspace + `claude://claude.ai/new` (Claude has `SingleMainWindow`, no new windows).
    `Shift+Super+D` (2026-11-12) = ffplay fullscreen `~/.local/share/gifs/dam-damn.gif` only while Shift+Super stay held
    (50 ms modifier poll; shortcuts have no release event). The GIF was downloaded by hand from Tenor, not scripted.
    Wraps `EndSessionDialog.prototype._confirm` (all of Power Off/Restart/Log Out + countdown): focus Firefox, press
    `Shift+Alt+F12` via a Clutter virtual keyboard (OneTab "all windows" command; key set by hand in Firefox, F12 because
    Thai layout has no Latin letters), wait for one window titled `OneTab*`, then `request_quit()`; if that check fails,
    Firefox is left to be killed so its crash restore keeps the tabs. Then Claude `request_quit()`. Reason: Firefox
    treats the session-end kill as a crash and restored every old tab. Alt+Tab = `switch-windows` (31 defaults).
  - Firefox ESR: `user.js` + `chrome/userChrome.css` (solid navy header, `#browser` 70% navy) + `userContent.css`.
    The user's Kanagawa Wave theme stays installed; overrides need `!important`. (After the ESR 153 upgrade the
    active theme was "System theme — auto", Kanagawa disabled; the CSS works with either.)
  - ONLYOFFICE: `~/.local/share/onlyoffice/Gooey.json` (imported once by hand; the imported copy is
    `desktopeditors/uithemes/Gooey.json`). Last key injects a CSS rule forcing Cantarell (workaround).
  - Papirus-Dark icons, Cantarell 12, 24h clock, battery %, wallpaper `wallhaven-72mrmv.jpg` (sha256-pinned,
    downloaded at install time - never commit the image).
  - GRUB: **Space Isolation** theme (2026-10-01, 38-grub-theme.sh), 1920x1080 build with `GRUB_GFXMODE=1920x1080,auto`
    (the screen is 2240x1400; no matching build exists). Text 1.33x bigger (2026-10-13): fonts + highlight bar
    from the 2560x1440 tarball, layout = `dotfiles/grub/space-isolation-theme.txt` (2560 layout, "Booting" + countdown
    moved 50 px left). Not yet run on the laptop.
  - NOT themed, on purpose: Claude desktop and Discord (Electron; would need app.asar patching / a ToS-breaking
    client mod - user declined), GTK3 apps (Disks). STM32CubeIDE colours are per-workspace prefs, done by hand in
    `~/Documents/2026a-repo/embedded-sys-lab-workspace` (keys include `org.eclipse.ui.r30.`); panels stay #2F2F2F.

## Script order
| Script | Run as | Notes |
|---|---|---|
| `00-ubuntu-prep.sh` | user, on Ubuntu | ISO download/verify, stash, write USB |
| `10-system.sh <user>` | `sudo`, twice | run 1: Btrfs subvolumes + compression + disable Ubuntu swap, reboot; run 2: everything else |
| `20-wifi.sh` | user | ChulaWiFi + eduroam + home Wi-Fi via nmcli (system-owned secrets); no SSIDs in the file |
| `30-user.sh` | **user, no sudo** | zsh, Nerd Font, Neovim/LazyVim, calls 35/31/36/37, Tailscale, SeaDrive (URL asked, no default), PhotoPrism |
| `31-gnome-settings.sh` | **user, no sudo** | installs 3 e.g.o extensions (Tiling Shell, Blur my Shell **pinned v72** via `PINNED`, Switch Workspace) + 3 own ones from `dotfiles/gnome-shell/extensions`; GNOME settings as dconf system defaults |
| `32-check.sh` | user | read-only status report - ask the user for its output first when debugging |
| `33-clean-root-leftovers.sh` | `sudo` | one-off: removes what an accidental `sudo bash 30-user.sh` put in /root |
| `34-no-ubuntu-swap.sh` | `sudo` | one-off: masks systemd-gpt-auto-generator (/dev/null symlink), swapoff p6; 10-system.sh now does this too |
| `35-thai-font.sh` | **user, no sudo** | Sarabun TTFs (Google Fonts) + `~/.config/fontconfig/conf.d/60-thai-sarabun.conf`; called by 30 |
| `36-terminal-look.sh` | **user** (sudo only for missing pkgs) | ptyxis/fastfetch/cava + kitty/imagemagick/cage, Ptyxis profile via `dconf write` + read-back, `~/.config/xdg-terminals.list`, installs fastfetch/cava/kitty configs + zshrc (.bak if different), `nvim-notebook.desktop` as the .ipynb default; called by 30 |
| `37-desktop-look.sh` | **user** (sudo only if no Papirus icons) | `dconf load` Blur my Shell + Tiling Shell layouts (verified key by key), interface keys, wallpaper, gtk.css, nvim colorscheme, Firefox profile files, ONLYOFFICE theme; called by 30. Needs a Firefox ESR profile (start Firefox once) |
| `38-grub-theme.sh` | `sudo`, optional | Space Isolation GRUB theme v0.2.0 (1920x1080 + 2560x1440 release tarballs, sha256-pinned; bigger-font theme.txt from dotfiles/grub) → `/boot/grub/themes/space-isolation`; sets GRUB_THEME/BACKGROUND/TERMINAL_OUTPUT/GFXMODE (by sourced value, so quoting differences don't count), update-grub, checks grub.cfg |
| `39-fingerprint.sh <user>` | `sudo`, optional | fprintd + libpam-fprintd, makes `/etc/pam.d/ly` password-only (`.bak`, checked), enrolls `$FINGER` if none, `pam-auth-update --enable fprintd` (profile is `Default: no`), reads common-auth back |
| `40-stm32cubeide.sh`, `41-packettracer.sh` | user | need the user's own downloads (st.com / NetAcad logins) |
| `42-bitwarden.sh` | `sudo`, optional | Bitwarden desktop official `.deb` from GitHub releases (version + sha256 pinned; skipped if the installed one is newer - it self-updates via electron-updater + pkexec) + `dotfiles/polkit/com.bitwarden.Bitwarden.policy` → `/usr/share/polkit-1/actions/`, checked with `pkaction` |
| `90-absorb-ubuntu.sh` | `sudo`, later | moves Debian onto p2 (btrfs device add/remove), deletes p3, grows p2; resumable |

`dotfiles/` mirrors the live files: `zshrc`, `fastfetch/`, `cava/`, `nvim/lua/plugins/` (colorscheme, notebook, cpp,
web, markdown, tty, csv) + `nvim/.markdownlint-cli2.yaml`, `gnome-shell/extensions/`, `dconf/`, `gtk-4.0/`, `firefox/`, `onlyoffice/`, `systemd/`, `jupytext/`, `kitty/`, `applications/`,
`grub/`, `wayland-sessions/`, `polkit/` (Bitwarden's unlock action, copied verbatim from the app's `app.asar`).
When the user tweaks the look by hand, copy the live file back into `dotfiles/` (`dconf dump` for dconf dirs;
drop internal keys like `rounded-blur-found`, and for Tiling Shell keep only `layouts-json`/`selected-layouts`,
never `overridden-settings`).

## Status (2026-09-30)
- Install done; 10-system.sh runs 1+2 done; Ly works (PAM `class=user`); 30-user.sh done as the user
  (GNOME ok, SeaDrive active + mounted, PhotoPrism env written); 33 cleanup done; Ptyxis + Gooey look done by hand
  in sessions on 2026-09-28/29, now captured in 36/37 + dotfiles.
- 37-desktop-look.sh was run on the laptop 2026-09-30: all keys read back ok (no visible change, same values).
- 31 (new extension list) has NOT been rerun on the laptop yet (needs sudo): the system default still lists only
  Tiling Shell; the user's own enabled-extensions value holds all of them, so nothing is broken.
- **Ubuntu's p6 swap is still active** (32-check `!!`): the user must run `sudo bash 34-no-ubuntu-swap.sh` + reboot.
- Also installed by hand, not scripted: claude-desktop (apt repo), discord, zoom, postman (snap), pysolfc;
  `google-chrome-stable` (.deb 2026-09-28, now via Google's `google-chrome.sources` repo);
  **NVIDIA driver** (2026-10-28: `nvidia-open` + `nvidia-driver` + `nvidia-opencl-icd` from NVIDIA's CUDA repo
  `cuda-debian13-x86_64.list`, 620.70 on 2026-12-01, DKMS module loaded; amd64 only, no i386 packages);
  **Steam** (2026-12-01: i386 multiarch + `steam-installer` + `steam-devices`, Debian contrib).
- GRUB theme installed by hand 2026-10-01 (same files/values as 38; running 38 changes nothing).
- **`GRUB_DISABLE_OS_PROBER=false` is missing** from the laptop's `/etc/default/grub` (10-system.sh adds it;
  how it got lost is unknown, no backup), so Ubuntu has no GRUB entry. 32-check shows `GRUB os-prober off`.
- 2026-10-05: ChulaWiFi fixed by hand + eduroam added (same values as 20-wifi.sh); both tested on campus.
- 2026-10-05: fingerprint set up by hand (same result as 39: right index finger, fprintd in common-auth,
  `/etc/pam.d/ly` password-only, original kept as `/etc/pam.d/ly.bak`); Ly login + keyring tested ok.
- 2026-10-07: 42-bitwarden.sh run on the laptop (Bitwarden 2026.9.1 + polkit policy); `pkcheck --action-id
  com.bitwarden.Bitwarden.unlock --process $$ --allow-user-interaction` → GNOME dialog → finger → rc 0.
  The user has NOT logged in to Bitwarden or imported the Google passwords yet - don't import until asked.
  Plan: Bitwarden replaces Google Password Manager on the laptop (Firefox extension) and iPhone (AutoFill).
  Open question: the user asked for auto-lock; switching Ly → GDM (the only way to get GNOME's lock screen)
  was offered, not decided yet.
- 2026-10-08: slow logins traced to Blur my Shell v74; laptop rolled back to pinned v72 (same files as 31 installs).
  A temporary tracer `login-trace.service` (user unit, `~/.local/bin/login-trace.sh`, logs in `~/login-trace/`) is
  still enabled - not part of the repo; remove when no longer needed.
- 2026-11-01: Tidy Session + Alt+Tab applied live without sudo (extension copied + added to the user's
  enabled-extensions, loads at next login; keybindings set per user). Not yet tested; the OneTab shortcut must be set by hand.
- Not yet done: 20-wifi.sh (profiles exist, created by hand), 40/41 course tools via the scripts, 90 (Ubuntu still kept).
  guide.html has NOT been updated for 37 / Gooey yet (still says Tokyo Night, 88%).

## Hard-won lessons (bugs already hit - don't reintroduce)
- **`gsettings set` exits 0 even when it cannot save** (no session bus) - it only warns.
  `gsettings get` reads the dconf file directly, so it does NOT prove the bus works. GNOME settings
  are therefore written as dconf system defaults (`/etc/dconf/profile/user` + `/etc/dconf/db/local.d/`
  + `sudo dconf update`) and verified by reading back. Per-user values override these defaults.
- GNOME (g-s-d) writes a **per-user** `input-sources sources` at the first login, which hides the system
  default. 31 compares `dconf read` with `dconf read -d` and `dconf reset`s only differing managed keys
  (needs the session bus). `dconf dump /` also prints system-db values, so it is useless for finding overrides.
- `dconf read` prints doubles with 17 digits (0.70 → `0.69999999999999996`): 36/37 compare numbers as numbers.
- **User scripts must refuse `EUID 0`.** `systemctl --user` printing "consider using
  --machine=<user>@.host" is the tell-tale sign a script ran as root.
- **`set -euo pipefail` + a `grep` that matches nothing kills the script silently.** Never use grep
  for display-only output; avoid `| head -1` under pipefail (use `sed -n 1p` or `grep -m1`). For globs that may
  match nothing use `shopt -s nullglob` + an array, not `ls | ...`.
- Ly's upstream PAM file registers the desktop as `pam_systemd.so class=greeter` → wrong session
  class; 10-system.sh rewrites it to `class=user`.
- **Fingerprint at the Ly login locks the keyring**: pam_fprintd succeeds, pam_unix is skipped, so
  pam_gnome_keyring gets no password ("The login keyring did not get unlocked"). Ly also waits for the finger
  after Enter. 10/39 replace Ly's `auth include login` with login's stack minus pam_fprintd.
- **Bitwarden on Linux** unlocks via polkit action `com.bitwarden.Bitwarden.unlock` (`auth_self` → PAM `polkit-1` →
  common-auth → fprintd). The .deb doesn't ship the policy; the app's setup button writes it via pkexec and then runs
  `chcon` (SELinux), which fails on Debian → "Failed to set up polkit policy". The snap can't reach polkit at all
  (comment in the app's code, although Bitwarden's help page lists snap). Biometrics also need a working Secret
  Service (gnome-keyring unlocked at login - another reason Ly stays password-only).
- **No GDM = no lock screen at all**: gnome-shell's `LoginManager.canLock()` asks `org.gnome.DisplayManager`
  on the system bus, and `Main.screenShield` is only created when that answers. Super+L, `loginctl lock-session`
  and the auto-lock settings do nothing; suspend wakes unlocked. swaylock etc. can't work (mutter has no
  ext-session-lock). Read gnome-shell's JS with `gresource extract /usr/lib/gnome-shell/libshell-16.so /org/gnome/shell/...`.
- **systemd-gpt-auto-generator activates any "Linux swap" GPT partition** (p6) with no fstab entry at all.
  Fix = mask the generator: `/etc/systemd/system-generators/systemd-gpt-auto-generator -> /dev/null`
  (no GRUB/cmdline change; everything else gpt-auto could mount is already in fstab). Never alter p6
  itself (type, attributes, format): Ubuntu still uses it.
- The Debian installer activated Ubuntu's unencrypted swap even when set to "do not use";
  10-system.sh run 1 comments it out of fstab and removes `/etc/initramfs-tools/conf.d/resume`.
- journald files are NOCOW: `cp --reflink=always` fails on them - use `--reflink=auto`.
- Installer Wi-Fi lands in `/etc/network/interfaces` (ifupdown); 10-system.sh converts it to NetworkManager.
- `swapon` etc. are in `/usr/sbin`, not on a normal user's PATH - read `/proc/swaps` instead.
- The installer can't join WPA-Enterprise networks: install over home WPA2-PSK Wi-Fi.
- **Chula's RADIUS only speaks TLS 1.0/1.1**; Debian 13's OpenSSL 3.5 refuses it (Ubuntu patches wpa_supplicant), so
  NetworkManager loops on the password dialog. Fix per profile: `802-1x.phase1-auth-flags 0x60` (tls-1-0/1-1-enable)
  + `802-1x.openssl-ciphers DEFAULT@SECLEVEL=0`. Diagnose with `/usr/sbin/wpa_cli -i wlp2s0` (the user is in
  `netdev`, no sudo needed; the system journal is not readable): look for `local TLS alert` / `Domain suffix mismatch`.
  Never print `nmcli -s` output: it shows the password.
- In the partitioner, the filesystem goes on the `#1` line under the "Encrypted volume" heading,
  not on the raw `crypto` partition (that gives "in use as physical volume for encrypted volume").
- In Claude's Bash tool on the laptop, `grep` is a wrapper function (ugrep); test regexes with `/usr/bin/grep`.
- The auto-mode classifier blocks Claude from launching `sudo` commands in the Terminal panel: give the user
  the command to run instead. Non-sudo interactive scripts can be started there (`run_in_terminal`).
  It also flakes ("no verdict") in bursts: fall back to Read/Write for file work instead of retrying Bash 10×.
- Ly starts the session from tty2, so **`TERM=linux` leaks into the whole GNOME session** (user manager, gnome-shell,
  kgx) and GNOME Console passes it to the shell. p10k then assumes 8 colours + no Unicode: the wizard doesn't
  auto-start and `p10k configure` skips the style/icon questions (writes `ascii, lean_8colors`). The zshrc resets
  TERM to xterm-256color when on a pts inside a graphical session. The Claude Terminal panel already has xterm-256color.
- zsh (Claude's local shell) treats an unquoted `==` word as an error: use `echo '----'` in Bash tool calls.
- **Theming (Gooey):**
  - Never set `GTK_THEME` for libadwaita apps: libadwaita then skips its own stylesheet (no switches, cards,
    rounded corners). Use `~/.config/gtk-4.0/gtk.css` with `:not(...)` selectors to win on specificity.
  - GNOME on Wayland loads a NEW extension folder only at the next login; renaming the folder of a running
    extension breaks it until then. Hence the uuid `gooey-dock@kkattmos` is kept despite the "Gooey Shell" name.
  - Blur my Shell `dynamic-opacity` un-blurs the focused window - keep it false. Its app blur can't boost
    saturation; only static blur can. Shell popovers (quick settings, calendar) can't be blurred (square corners).
  - Apps not on the blur list must be opaque, or sharp windows behind show through.
  - Firefox ESR 153 (apt upgrade from 140, 2026-10-04) renamed the chrome colour variables (`--toolbox-bgcolor` →
    `--toolbox-background-color`, `--arrowpanel-background` → `--panel-background-color`, `-bgcolor`/`-color` →
    `-background-color`/`-text-color`, hover/active/focus moved to the end); old names silently do nothing. To find
    the current names, unzip `/usr/lib/firefox-esr/{omni.ja,browser/omni.ja}` and read
    `LightweightThemeConsumer.sys.mjs` + `global/design-system/toolbar.css`. In 153 `--toolbox-background-color`
    paints `<body>` (header + page area): userChrome resets `body` to transparent and paints `#navigator-toolbox`
    and `#browser` directly. Check colours by sampling
    the user's screenshots, not by assuming ("Do not guess" - the user's words).
  - ONLYOFFICE's start page reads a different set of theme variables than the editors.
  - Electron apps (Claude desktop, Discord) ignore GTK CSS and create opaque windows.
- **Blur my Shell v74 stalls the login** (auto-updated from v72 on 2026-10-06 23:55; first slow login the next boot).
  The shell shows the desktop only when its main loop is idle (`layout.js`: `GLib.idle_add(PRIORITY_LOW)` before the
  startup animation); with v74 the loop spins (sysprof: `g_source_ref`/`clock_gettime`/`ppoll` + mozjs) for 10-60 s
  after "extension is enabled". Without the extension or with v72: ~1-2 s. v74 enables overview/dock/panel blur
  before startup-complete and adds the paint-signals repaint hack to the STATIC panel blur (exact culprit not
  isolated). Fix: v72 from the GitHub release, metadata `version` 9999 - e.g.o `update-info` then returns `{}`
  (GNOME applies both "upgrade" AND "downgrade" answers; checked 2026-10-08: 72 → "upgrade", 74 and 9999 → `{}`).
  v74 copy kept at `~/.local/share/gnome-shell/blur-my-shell@aunetx.v74.bak`. Login timing: `journalctl --user -b`
  lines "extension is enabled" → "GNOME Shell started" (normal ~1-2 s). Debian's binaries have no frame pointers,
  so sysprof stacks are shallow; record a login from a TTY with `sudo sysprof-cli` (needs auth, file is root 0640).
- **STM32CubeIDE 1.19.0 hangs on the splash ("Java Is Not Responding") when a `.ioc` editor was left open** (2026-11-04). At startup
  `CubeMxEditor` waits on the AWT thread, which sits in `GTKEngine.native_get_gtk_setting` (Swing's GTK look and feel) on a futex, forever.
  Fix = `-Dswing.systemlaf=javax.swing.plaf.nimbus.NimbusLookAndFeel` under `-vmargs` in `/opt/st/stm32cubeide_1.19.0/stm32cubeide.ini`
  (by hand, not scripted). NOT Metal: ST's `DefaultSwingLookAndFeelManager` swaps the cross-platform L&F back to GTK. Thread dump without a JDK:
  `kill -QUIT <java pid>`, output lands in `journalctl --user` (launched from the desktop). Use `pgrep -x java`; `pgrep -f` also matches your own shell.
- **Windows on the external screen vanished after a workspace switch** (2026-10-24; GNOME 48.7 Wayland, DP monitor,
  `workspaces-only-on-primary=true`, so external-screen windows are on all workspaces). Cause: Blur my Shell v72
  `components/overview.js` patches `_finishWorkspaceSwitch` to `hide()` the actor of every window on a non-active
  workspace whenever `applications.blur` is on; that includes those windows, and nothing re-shows them (dragging does,
  then it hides again). Found by elimination: Tiling Shell off = still broken, Blur my Shell off = fine,
  `applications/blur false` = fine. Fix: 31 patches that line to skip `window.is_on_all_workspaces()`; the shell
  caches extension modules, so it needs a re-login. Re-check if the pin moves off v72 (`blur-on-overview` code in
  `applications.js` has a similar hide, off by default).
- GRUB theme: `GRUB_THEME` must point at a `theme.txt` that exists - Debian's `00_header` silently drops the theme
  otherwise (no error; look for `Found theme:` in the update-grub output). The space-isolation repo keeps `theme.txt`
  in per-resolution subfolders, so cloning the repo into `/boot/grub/themes` doesn't work. After a menu entry is
  picked, the theme is gone and `05_debian_theme`'s background shows (desktop-base's blue one unless
  `GRUB_BACKGROUND` is set). `/boot/grub/grub.cfg` is root-only (0600): Claude can't read it, ask the user.
- **Ly saves the session as a list POSITION, not a name** (`/etc/ly/save.txt`: line 1 = last user index, then
  `user:session_index`). List = shell first (x11/xinitrc off), then each session dir in raw readdir order (unsorted):
  check with `python3 -c 'import os; print(os.listdir("/usr/share/wayland-sessions"))'`. Adding or removing a
  session file can shift the positions and silently change the preselected session.
- **The Linux console can't show Nerd Font icons** (kernel fonts: max 512 glyphs, PSF only; missing chars show
  as a diamond). kmscon is not in Debian 13; fbterm has no true colour. Hence cage + kitty on tty logins.
  Not tested from Claude (no tty access): ask the user how it behaves.
- **GNOME 48's built-in screen recorder has no audio at all** (screencastService.js pipelines are video-only).
  10-system.sh installs Kooha + `gstreamer1.0-pulseaudio` (Kooha's sound source; not a dependency, and APT skips recommends).
- **AnyDesk can't share this desktop** (2026-11-22): on Linux it only captures X11; under GNOME Wayland it sees an empty
  XWayland screen. 10-system.sh installs `gnome-remote-desktop` (RDP, Settings → System → Remote Desktop → Desktop Sharing;
  iPad client = Microsoft Windows App). No GDM = no headless remote login, only sharing a logged-in session.
  AnyDesk 8.1.1 was installed by hand on the laptop.
- **Steam + NVIDIA** (2026-12-01): `steam-installer`'s debconf warns "nvidia-driver-libs:i386 required" because the
  `nvidia-driver` package is installed. Just press OK: the CUDA repo has no i386 builds (Debian's i386 550 wouldn't match
  620), and Steam draws on Intel/Mesa (32-bit Mesa comes via `steam-libs-i386`). 64-bit games can use the MX570 A via
  launch options `__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia __VK_LAYER_NV_optimus=NVIDIA_only %command%`;
  32-bit games stay on Intel. SteamOS itself was rejected: its installer wipes the whole disk (no dual boot).
- **Ptyxis 48 can't draw images**: VTE 0.80 has sixel built in, but Ptyxis never calls
  `vte_terminal_set_enable_sixel` (DA1 reply `61;1;21;22;28`, no `4`), and VTE has no kitty graphics protocol.
- Notebooks: jupytext.nvim's `output_extension = "auto"` makes it call `jupytext --to auto:...`, which fails on Colab
  notebooks (no `language_info`) - keep an explicit extension. molten can't start a kernel until
  `~/.local/share/jupyter/runtime/` exists (notebook.lua creates it). `MoltenImportOutput` prints
  "Out[_]: Never Run" under cells without output, so notebook.lua imports from a filtered temp copy.
  `jupytext --update` drops cell metadata when `cell_metadata_filter` is set - only filter notebook metadata.
  Test notebook changes headless on a COPY of a SeaDrive notebook, never the original.
- `run 37 on the laptop` = safe verification: every value equals the live state, put() only writes `.bak` when a file differs.

## Working conventions
- Scripts must be **idempotent / resumable**: check state before each step, keep `.bak`/`.installer-bak` copies.
- Every change that can brick boot (fstab, crypttab, initramfs, GRUB) is verified before the script
  says it's safe to reboot (`findmnt --verify`, unpacking the initramfs, grepping grub.cfg).
- Verify package names against the real Debian 13 index before adding them
  (`https://deb.debian.org/debian/dists/trixie/main/binary-amd64/Packages.xz`).
- After editing scripts: `bash -n` every file, test any sed/awk on a realistic sample, `sync` (stick),
  and give the user the sha256 prefix so they can confirm the copy on the laptop.
- Keep **README.md**, the guide page and CLAUDE.md in sync with the scripts; republish the guide to the same artifact URL.
- Privacy (the repo is public): never put the student ID, Wi-Fi SSIDs, passwords/tokens or the Tailscale/Seafile
  address into any committed file or the guide. Grep for `100\.[0-9]+\.` and SSIDs before committing.
- Commands the user types on the laptop go in plain (untagged) code fences - they can't be run here.
- Commit locally with the user's git identity; the user pushes to GitHub.
