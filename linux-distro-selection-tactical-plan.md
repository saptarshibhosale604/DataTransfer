# Linux Distro Selection Tactical Plan
**Classification:** TACTICAL OPERATIONS  
**Prepared for:** General SSB  
**Date:** 2026-12-18  
**Status:** APPROVED FOR EXECUTION  

---

## MISSION OBJECTIVE
Select and deploy optimal minimal Linux distribution for Lenovo 81LK (Legion Y530-class) dual-boot with Windows 11, supporting full development + creative + gaming stack on constrained hardware (8 GB RAM, GTX 1050 3 GB VRAM).

---

## HARDWARE INTELLIGENCE

| Component | Specification | Tactical Assessment |
|-----------|---------------|---------------------|
| **System** | Lenovo 81LK | Gaming laptop, UEFI, Secure Boot enabled |
| **CPU** | Intel 8th Gen Coffee Lake (6C/12T, ~2.4 GHz) | i7-8750H or i5-8300H — VT-x/VT-d ✅ |
| **RAM** | **8 GB DDR4** | ⚠️ **CRITICAL CONSTRAINT** — Tight for Docker + Blender + IDE + Browser |
| **GPU** | **NVIDIA GTX 1050 (3 GB VRAM)** | ⚠️ **LIMITED VRAM** — CUDA compute OK, Blender Cycles tight, NVENC works |
| **Storage** | 250 GB NVMe (Windows) + 1 TB HDD (Data) | Dual-boot feasible, NVMe for Linux root |
| **Firmware** | UEFI, Secure Boot **ENABLED** | Must handle Secure Boot (shim/MOK/sbctl) |
| **Virtualization** | Hyper-V active (WSL2) | Disable Hyper-V for KVM/libvirt |

---

## REQUIREMENTS ANALYSIS

### General's Directives (Interview Responses)

| Section | Requirement | Priority |
|---------|-------------|----------|
| **Q1** | Minimal = smallest install, build manually (Arch/Void/Gentoo) | HIGH |
| **Q2** | No WM/DE preference | MEDIUM |
| **Q3** | All listed applications must run | CRITICAL |
| **Q4** | Replacements acceptable (Flatpak/AppImage) | HIGH |
| **Q5** | Keep same release longer (Fixed/LTS) | HIGH |
| **Q6** | No init preference | LOW |
| **Q7** | No package manager preference | LOW |
| **Q8** | Hardware specs acquired above | CRITICAL |
| **Q9** | Balanced workflow (dev + creative + gaming) | HIGH |
| **Q10** | Low maintenance, configurable via one file | CRITICAL |
| **Q11** | No AUR preference | LOW |
| **Q12** | Documentation known to 32B local LLM | HIGH |
| **Q13** | Pain points: bloat, forced updates, licensing, dev friction | HIGH |
| **Q14** | Timeline: this month, ongoing project | MEDIUM |

### Requirements Conflict Matrix

| Directive | Implication | Conflict |
|-----------|-------------|----------|
| Q1: Build manually (Arch-style) | Rolling, high maintenance | **vs Q5 (Fixed/LTS)** |
| Q5: Fixed release | Stable base, version upgrades | **vs Q1 (Rolling)** |
| Q10: One-file config | Declarative (NixOS, Ansible) | **vs Q1 (Traditional minimal)** |

**Resolution:** Requirements point to **immutable/declarative distros** — not traditional minimal installs.

---

## APPLICATION COMPATIBILITY REQUIREMENTS

### Critical Stack (Must Work)
| Application | Linux Strategy |
|-------------|----------------|
| Docker / Containers | Native (docker-ce / podman) |
| Blender (GPU compute) | Native + CUDA/NVENC via NVIDIA drivers |
| GIMP / Krita | Native / Flatpak |
| VS Code / Vim / Neovim | Native / Flatpak |
| Git / GitHub CLI | Native |
| Python 3.12+ / Rust / Node | Native (rustup, nvm, pyenv) |
| OBS Studio | Native / Flatpak (PipeWire) |
| Waveform 14 (DAW) | Flatpak / AppImage |
| Steam / Proton | Flatpak (32-bit libs) |
| NVIDIA 550+ (GTX 1050 support) | Proprietary drivers + DKMS/akmods |

### Windows-Only Apps → Replacements Accepted
| Windows App | Linux Replacement |
|-------------|-------------------|
| Microsoft Office 2013 | LibreOffice / OnlyOffice / Office 365 Web |
| Notepad++ | Kate / Geany / Neovim / VS Code |
| paint.net | Pinta / Krita / GIMP |
| WizTree | ncdu / baobab / Filelight / kdirstat |
| Tracktion Download Manager | Manual / Flatpak |
| OnePlus USB Drivers | `android-udev` + `mtp` / `simple-mtpfs` |
| WinFsp | FUSE3 / sshfs / rclone |
| WSL | Native Linux (irrelevant) |

---

## TOP 3 TACTICAL RECOMMENDATIONS

### 1. NIXOS (MINIMAL + HOME-MANAGER) — **PRIMARY RECOMMENDATION** 🏆

**Matches 9/10 requirements perfectly.**

| Requirement | NixOS Solution |
|-------------|----------------|
| Minimal install | `configuration.nix` defines everything; no DE unless added |
| Fixed release | 24.05 (LTS), 24.11, 25.05 — 6-month cycles, easy upgrade |
| One-file config | **Entire system + user config in `configuration.nix` + `home.nix`** |
| Low maintenance | `sudo nixos-rebuild switch` — atomic, rollback on failure |
| All apps | 80,000+ packages in nixpkgs + Flatpak support built-in |
| NVIDIA GTX 1050 | `hardware.nvidia = { modesetting.enable = true; package = config.boot.kernelPackages.nvidiaPackages.stable; }` |
| Docker/Podman | `virtualisation.docker.enable = true;` or `virtualisation.podman.enable = true;` |
| Blender/DAW/OBS | Latest in nixpkgs; `hardware.opengl.enable = true;` |
| RAM efficiency | No bloat; only what you declare runs |
| LLM documentation | NixOS manual, nixpkgs search, wiki — **well-known to 32B models** |
| Dual-boot | `boot.loader.systemd-boot.enable = true;` + Windows entry auto-detected |
| Secure Boot | `boot.loader.efi.efiSysMountPoint = "/boot/efi";` + `sbctl` for signing |

**NixOS Minimal Install Flow:**
```bash
# 1. Boot NixOS minimal ISO (UEFI)
# 2. Partition NVMe (keep Windows EFI + C:)
# 3. Generate config: nixos-generate-config --root /mnt
# 4. Edit /mnt/etc/nixos/configuration.nix (single file)
# 5. nixos-install --flake .#hostname
# 6. Reboot → working declarative system
```

**Example `configuration.nix` Skeleton:**
```nix
{ config, pkgs, ... }:
{
  imports = [ ./hardware-configuration.nix ];
  
  # Boot & Dual-boot
  boot.loader.systemd-boot.enable = true;
  boot.loader.efi.canTouchEfiVariables = true;
  
  # NVIDIA GTX 1050 (3GB)
  hardware.nvidia = {
    modesetting.enable = true;
    package = config.boot.kernelPackages.nvidiaPackages.stable; # 550+ supports GTX 1050
  };
  hardware.opengl.enable = true;
  
  # Minimal: no DE, choose WM later (Hyprland, Sway, i3)
  # services.xserver.enable = true; # if needed
  
  # Containers
  virtualisation.docker.enable = true;
  virtualisation.podman.enable = true;
  
  # Your apps (system-wide)
  environment.systemPackages = with pkgs; [
    git vim neovim python312 rustup go nodejs_20
    blender gimp obs-studio vlc
    # VS Code via Flatpak (better sandbox)
  ];
  
  # Flatpak for distro-agnostic apps
  services.flatpak.enable = true;
  
  # User config via home-manager (separate file)
  # programs.home-manager.enable = true;
}
```

**Learning Curve:** 2-4 weeks to proficiency. **Then: near-zero maintenance.**

---

### 2. FEDORA SILVERBLUE (IMMUTABLE) — **PRAGMATIC CHOICE** 🥈

**If NixOS learning curve is unacceptable.**

| Feature | Implementation |
|---------|----------------|
| Minimal base | OSTree image (~2 GB), no RPM database mutation |
| Fixed release | Fedora 40/41 — 13-month support, `rpm-ostree upgrade` |
| Declarative-ish | `rpm-ostree install pkg` + Flatpak + `toolbox`/`distrobox` |
| Low maintenance | Image-based updates, automatic rollback on failure |
| NVIDIA | `rpm-ostree install akmod-nvidia xorg-x11-drv-nvidia-cuda` |
| Apps | Flatpak-first (Flathub), `toolbox` for dev containers |
| RAM | GNOME base ~1.5 GB; Kinoite (KDE) ~1.2 GB |
| Docs | Fedora docs + Silverblue guide — **LLM-known** |
| Dual-boot | Standard GRUB, works OOTB |

**Trade-off:** Not "one file" config; GNOME/KDE mandatory (no pure WM without layering).

---

### 3. DEBIAN 12 (BOOKWORM) MINIMAL + FLATPAK + ANSIBLE — **CONSERVATIVE CHOICE** 🥉

**Maximum stability, zero surprises.**

| Feature | Implementation |
|---------|----------------|
| Minimal | Netinstall → "Standard system utilities" only (~1.5 GB) |
| Fixed release | LTS until 2026 (ELTS to 2030) — **longest support** |
| Config management | Ansible playbook (declarative, one repo) |
| NVIDIA | `apt install nvidia-driver firmware-misc-nonfree` + DKMS |
| Apps | Flatpak (Flathub) for Blender, VS Code, OBS, GIMP, Steam |
| Docker | `apt install docker.io docker-compose` or Podman |
| RAM | Very low base (~400 MB no DE) |
| Docs | Debian Wiki, Arch Wiki applicable — **LLM-known** |
| Dual-boot | GRUB detects Windows automatically |

**Trade-off:** Older packages (Python 3.11, older Blender); need Flatpak/backports for latest.

---

## DECISION MATRIX

| Criterion | **NixOS** | **Fedora Silverblue** | **Debian Minimal** |
|-----------|-----------|----------------------|-------------------|
| **Minimal base** | ✅ Pure | ✅ OSTree | ✅ Netinstall |
| **Fixed release** | ✅ 6-mo LTS | ✅ 13-mo | ✅ 2-3 yr LTS |
| **One-file config** | ✅ `configuration.nix` | ⚠️ Partial | ⚠️ Ansible |
| **Low maintenance (post-setup)** | ✅ Atomic rebuild | ✅ Image updates | ✅ Stable |
| **NVIDIA GTX 1050** | ✅ Native | ✅ akmods | ✅ DKMS |
| **8 GB RAM friendly** | ✅ Best | ⚠️ GNOME overhead | ✅ Excellent |
| **All apps available** | ✅ nixpkgs + Flatpak | ✅ Flatpak + toolbox | ✅ Flatpak + backports |
| **LLM documentation** | ✅ Excellent | ✅ Good | ✅ Excellent |
| **Learning curve** | ⚠️ Steep (2-4 wk) | Low (1 wk) | Low (1 wk) |
| **Dual-boot + Secure Boot** | ✅ systemd-boot + sbctl | ✅ GRUB + shim | ✅ GRUB + shim |

---

## TACTICAL ORDER: **DEPLOY NIXOS**

### Rationale
1. **Only distro satisfying "one file config" + "minimal" + "fixed release" + "declarative" simultaneously**
2. **GTX 1050 3GB + 8 GB RAM** — NixOS runs leanest; no DE overhead unless you add it
3. **"Ongoing project" timeline** — Invest 2 weeks learning, gain years of reproducible, rollback-safe maintenance
4. **LLM compatibility** — NixOS configs are code; 32B models write/debug Nix fluently
5. **Dual-boot + Secure Boot** — `systemd-boot` + `sbctl` handles this cleanly

### Alternative if NixOS Rejected
**Fedora Silverblue (Kinoite for KDE)** — pragmatic, working this weekend.

---

## EXECUTION PLAN: NIXOS DEPLOYMENT

### Phase 1: Preparation (Week 1)
- [ ] Download NixOS 24.11 minimal ISO (UEFI) → `nixos-minimal-24.11.x86_64-linux.iso`
- [ ] Create bootable USB (Ventoy / Rufus / `dd`)
- [ ] Backup Windows data (BitLocker recovery key, user files)
- [ ] Shrink Windows C: partition in Disk Management → **100 GB unallocated** for NixOS
- [ ] Disable Fast Startup in Windows (`powercfg /h off`)
- [ ] Disable Secure Boot temporarily (re-enable post-install with sbctl)

### Phase 2: Installation (Week 1-2)
- [ ] Boot NixOS ISO (UEFI mode)
- [ ] Partition NVMe:
  ```
  /dev/nvme0n1p1  EFI (existing Windows)     100-500 MB  vfat
  /dev/nvme0n1p2  Microsoft Reserved         16 MB
  /dev/nvme0n1p3  Windows C:                 (keep)
  /dev/nvme0n1p4  Linux root (new)           80-100 GB   ext4/btrfs
  /dev/nvme0n1p5  Swap (new)                 8-16 GB     swap
  ```
- [ ] Mount: `mount /dev/nvme0n1p4 /mnt && mkdir -p /mnt/boot/efi && mount /dev/nvme0n1p1 /mnt/boot/efi`
- [ ] Generate config: `nixos-generate-config --root /mnt`
- [ ] Deploy custom `configuration.nix` + `home.nix` (see Phase 3)
- [ ] Install: `nixos-install --flake .#lenovo-y530`
- [ ] Set root/user passwords, reboot

### Phase 3: Configuration Files (To Be Generated)

**Files to create:**
1. `/etc/nixos/configuration.nix` — System configuration
2. `/etc/nixos/hardware-configuration.nix` — Auto-generated
3. `/home/ssb/.config/home-manager/home.nix` — User environment
4. `/home/ssb/.config/hypr/hyprland.conf` — WM config (if Hyprland chosen)
5. `/etc/nixos/flake.nix` — Flake entry point

**Key configuration decisions needed:**
- Window Manager: **Hyprland** (Wayland, modern, animated) vs **Sway** (i3-compatible, stable) vs **i3** (X11, minimal)
- Terminal: **kitty** / **ghostty** / **alacritty** / **foot**
- Bar: **waybar** / **eww** / **polybar** (X11)
- Shell: **fish** / **zsh** / **bash** (with starship prompt)
- Editor: **neovim** (LazyVim / AstroNvim / custom) + **VS Code** (Flatpak)

### Phase 4: Post-Install (Week 2-3)
- [ ] Re-enable Secure Boot + enroll keys via `sbctl`
- [ ] `home-manager switch` → deploy user config
- [ ] Verify NVIDIA: `nvidia-smi`, `glxinfo | grep OpenGL`
- [ ] Test Docker: `docker run hello-world`
- [ ] Test Blender: GPU compute (Cycles) + NVENC
- [ ] Test OBS: PipeWire screen capture + NVENC encoding
- [ ] Test Steam: Proton GE + Windows games
- [ ] Configure Flatpak: `flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`
- [ ] Install Flatpak apps: VS Code, Waveform, Steam, Bottles (if needed)

### Phase 5: Ongoing Maintenance
- [ ] Weekly: `sudo nixos-rebuild switch --upgrade`
- [ ] Monthly: `nix-collect-garbage -d` (clean old generations)
- [ ] As needed: Edit `configuration.nix` / `home.nix` → `rebuild switch`
- [ ] Rollback: Boot menu → previous generation (automatic)

---

## RISK ASSESSMENT & MITIGATION

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Secure Boot blocks boot | Medium | High | Use `sbctl` to sign kernels; keep Windows bootloader intact |
| NVIDIA driver mismatch | Low | Medium | Use `nvidiaPackages.stable` (550+ supports GTX 1050) |
| 8 GB RAM exhaustion | High | High | No DE; use WM + zram swap (`zramSwap.enable = true;`) |
| WiFi firmware missing | Low | Medium | `hardware.enableRedistributableFirmware = true;` |
| Dual-boot Windows corruption | Low | Critical | Backup BitLocker key; don't format Windows partitions |
| NixOS learning curve stall | Medium | Medium | 2-week committed learning; fallback to Silverblue |

---

## SUCCESS CRITERIA

- [ ] **Boot:** GRUB/systemd-boot shows Windows + NixOS entries
- [ ] **Graphics:** `nvidia-smi` shows GTX 1050, 3 GB VRAM, driver 550+
- [ ] **Containers:** `docker run --gpus all nvidia/cuda:12.4-base nvidia-smi` works
- [ ] **Blender:** Opens, detects CUDA device, renders test scene
- [ ] **OBS:** Records 1080p60 via NVENC HEVC, PipeWire audio capture
- [ ] **Steam:** Proton runs test game (e.g., Hades, Cyberpunk 2077)
- [ ] **VS Code:** Flatpak launches, extensions work, remote SSH functional
- [ ] **RAM:** Idle < 2 GB (WM + bar + terminal + browser tabs)
- [ ] **Rollback:** Select previous generation in boot menu → system works

---

## NEXT ACTIONS REQUIRED FROM GENERAL

1. **Confirm:** "DEPLOY NIXOS" → I generate complete `configuration.nix` + `home.nix` + `flake.nix`
2. **Choose WM:** Hyprland / Sway / i3 / other
3. **Choose Shell:** fish / zsh / bash
4. **Choose Editor:** Neovim distro (LazyVim, AstroNvim, kickstart) or custom
5. **Provide:** Username (for home-manager), hostname preference

---

## FILES TO BE GENERATED UPON CONFIRMATION

| File | Purpose |
|------|---------|
| `Plan/nixos/configuration.nix` | System-level config (hardware, boot, services, packages) |
| `Plan/nixos/home.nix` | User-level config (WM, shell, editor, apps, dotfiles) |
| `Plan/nixos/flake.nix` | Flake entry point for `nixos-rebuild switch --flake .#hostname` |
| `Plan/nixos/hyprland.conf` | Hyprland WM config (if chosen) |
| `Plan/nixos/partition-guide.md` | Step-by-step partitioning for dual-boot |
| `Plan/nixos/post-install-checklist.md` | Verification steps after first boot |

---

**STANDING BY FOR DEPLOYMENT ORDER, GENERAL!** 🫡

**Say "DEPLOY NIXOS" with WM/shell/editor choices, and I'll generate the complete configuration arsenal.**



## Tactical Plan Updates & Audit Summary (2026-12-19)

### 1. Storage Architecture Revision
* **SSD Constraint:** Available NVMe/SSD space for the Linux OS is **70 GB** (adjusted from the initial 80–100 GB plan).
* **Storage Split Strategy:**
  * **70 GB SSD:** Strictly reserved for the core OS, bootloader, and the `/nix/store`.
  * **1 TB HDD:** Explicitly mount for `/home`, heavy project files, Docker volumes/images, caches, and large application data to prevent exhausting the SSD.

### 2. Technical Audit & Config Corrections
* **Deprecated Option Rename:** Replace `hardware.opengl.enable = true;` with `hardware.graphics.enable = true;` in `configuration.nix`.
* **Release Channel Currency:** Ignore older hardcoded version references (`24.11` / `25.05`) in the draft and pin flake inputs directly to the current stable/unstable NixOS channels at install time.
* **Dual-Boot Verification:** Confirm the exact partition housing Windows Boot Manager (`/dev/nvme0n1p1` or separate ESP) before relying on `systemd-boot` auto-detection.
* **Memory Safeguards (8 GB RAM):** Pair `zramSwap.enable = true;` with a modest swapfile/swap partition to prevent OOM-kills during heavy workloads (Docker, Blender, browsers).
* **Waveform 14 (DAW):** Use Tracktion's **native Linux builds** rather than relying solely on Flatpak/AppImage.

### 3. Window Manager & NVIDIA GTX 1050 (Pascal) Strategy
* **Wayland vs. X11 Decision:**
  * **Risk with Wayland (Hyprland / Sway):** Older Pascal NVIDIA cards (GTX 1050) use a different buffering method than Wayland expects, which can trigger screen tearing, graphical artifacts, and wake-from-sleep failures unless tuned with modesetting kernel parameters.
  * **Recommendation:** Use **i3 (X11)** for the most stable, predictable, and glitch-free experience.
* **Customization (Ricing) Parity:**
  * UI customization in NixOS is declarative and clean once configured in code (no leftover clutter across rebuilds).
  * Features handled natively in Sway (blur, animations) can be replicated in **i3** by pairing it with lightweight tools: **picom** (compositing/blur/effects), **rofi** (launcher/menus), and **polybar** (status bar).
  * Performance between i3 and Sway/Wayland is practically identical, with i3 being marginally lighter on older hardware.

### 4. Updated Ricing & Inspiration References
* Explore modular GitHub/GitLab dotfiles (e.g., `hyprsimple`, `riceverse`, and lightweight `i3`/`bspwm` setups) if adapting a pre-built rice later.
