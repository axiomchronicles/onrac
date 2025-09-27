
<!-- Onrac README — interactive + animated README for GitHub / local repo -->

<p align="center">
  <!-- Animated SVG logo (fallback: ASCII below) -->
  <svg width="220" height="120" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
    <defs>
      <linearGradient id="g" x1="0" x2="1" y1="0" y2="1">
        <stop offset="0%" stop-color="#041124"/>
        <stop offset="100%" stop-color="#0ea5a4"/>
      </linearGradient>
      <filter id="glow">
        <feGaussianBlur stdDeviation="2.2" result="coloredBlur"/>
        <feMerge>
          <feMergeNode in="coloredBlur"/>
          <feMergeNode in="SourceGraphic"/>
        </feMerge>
      </filter>
    </defs>

    <!-- shield shape -->
    <g filter="url(#glow)">
      <path d="M50 4 L78 18 L78 51 C78 72 62 90 50 96 C38 90 22 72 22 51 L22 18 Z" fill="url(#g)"/>
    </g>

    <!-- rotating ring -->
    <g transform="translate(50,52)">
      <g>
        <circle r="20" fill="none" stroke="#ffffff" stroke-opacity="0.08" stroke-width="2">
          <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="9s" repeatCount="indefinite" />
        </circle>
        <circle r="12" fill="none" stroke="#ffffff" stroke-opacity="0.06" stroke-width="1.2">
          <animateTransform attributeName="transform" type="rotate" from="360" to="0" dur="6s" repeatCount="indefinite" />
        </circle>
      </g>
      <text x="0" y="5" font-size="7.5" text-anchor="middle" font-family="Verdana,monospace" fill="#fff">ONRAC</text>
    </g>
  </svg>

  <!-- ASCII fallback for terminals / viewers that don't render SVG -->
  <pre style="font-size:10px;line-height:0.9;margin-top:6px;text-align:center">
   ____  _   _ ____  _____  _    _____
  / __ \| \ | |  _ \|  __ \| |  / ____|
 | |  | |  \| | |_) | |__) | | | (___
 | |  | | . ` |  _ <|  _  /| |  \___ \
 | |__| | |\  | |_) | | \ \| |  ____) |
  \____/|_| \_|____/|_|  \_\_| |_____/ 
  </pre>
</p>

# Onrac — Arch, reimagined in shadows
[![version](https://img.shields.io/badge/version-0.1-blue.svg)](https://github.com/yourusername/onrac)
[![license](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![status](https://img.shields.io/badge/status-alpha-orange.svg)](#)

**Onrac** is a lightweight, security-minded Arch spin with a preconfigured Hyprland desktop, curated rice, and a branded GUI installer. This README is crafted to be _interactive_ in modern markdown viewers (collapsible sections, inline animation, copy-friendly code blocks) and copy-ready for your repo.

---

<details>
<summary><strong>Quick preview (animated)</strong> — click to expand</summary>

> If your platform renders inline SVG and HTML in README previews (GitHub/GitLab sometimes sanitize SVG), you will see the animated shield at the top. If not, the ASCII fallback is shown. For full visual results, view this README on your GitHub repo or a markdown viewer that supports inline SVG animation (or open it in a modern browser).

</details>

---

## 🚀 Quickstart (boot the live ISO)
<details>
<summary>Quick 3-step flow</summary>

1. Download `Onrac-<version>.iso` (release assets).  
2. Verify signature & checksum:
```bash
sha256sum Onrac-<version>.iso > Onrac-<version>.iso.sha256
gpg --verify Onrac-<version>.iso.sig Onrac-<version>.iso
```
3. Flash to USB and boot:
```bash
sudo dd if=Onrac-<version>.iso of=/dev/sdX bs=4M status=progress oflag=sync
```
Open the **Onrac Installer** from the live desktop and follow the GUI flow.

</details>

---

## 🔧 Build & Test (developer-friendly)
> These commands are copy-paste ready. Use them when developing the ISO.

<details>
<summary>Prepare build host</summary>

```bash
# update and install the build tools on an Arch host or VM
sudo pacman -Syu
sudo pacman -S --needed archiso git base-devel qemu edk2-ovmf
```

</details>

<details>
<summary>Make a reproducible ISO</summary>

```bash
# copy the releng profile and customize
cp -r /usr/share/archiso/configs/releng onrac-iso
cd onrac-iso

# edit packages.x86_64 and airootfs/etc/skel/ to include your rice
# add calamares, hyprland, themes and your branding in airootfs

mkarchiso -v -w work -o out onrac-iso
# resulting ISO: out/Onrac-<version>.iso
```

</details>

<details>
<summary>QEMU test (UEFI)</summary>

```bash
# prepare OVMF vars once
cp /usr/share/edk2-ovmf/x64/OVMF_VARS.fd /tmp/OVMF_VARS.fd

# quick boot
qemu-system-x86_64 -enable-kvm -m 4G -smp 2 -cpu host \
  -cdrom out/Onrac-<version>.iso -boot d \
  -drive if=pflash,format=raw,readonly,file=/usr/share/edk2-ovmf/x64/OVMF_CODE.fd \
  -drive if=pflash,format=raw,file=/tmp/OVMF_VARS.fd \
  -netdev user,id=net0 -device virtio-net-pci,netdev=net0
```

For persistent testing, attach a qcow2 drive:
```bash
qemu-img create -f qcow2 onrac-test.qcow2 40G
# add: -drive file=onrac-test.qcow2,format=qcow2,id=disk
```

</details>

---

## 🛡 Security & Signing
<details>
<summary>GPG sign releases & packages</summary>

- Sign ISO and packages with a GPG key. Publish the public key on the website & include key instructions.
- Example sign ISO:
```bash
gpg --output Onrac-<version>.iso.sig --detach-sig Onrac-<version>.iso
```
- For packages (repo), sign and instruct users to `pacman-key --add your_onrac_pubkey.asc` then `pacman-key --lsign-key <KEYID>`.

</details>

---

## 🖥 Installer (Calamares recommended)
<details>
<summary>Calamares setup notes</summary>

- Add `calamares` to `packages.x86_64` in your `onrac-iso` build.  
- Place branding under `airootfs/etc/calamares/branding/Onrac/` and configure modules in the Calamares `settings` folder.  
- Use `post-install` hooks to enable services and copy the rice to the installed user (e.g., `/etc/skel/` is already applied by default).  
- Keep the installer clean — allow manual and guided partitioning, and choose sensible defaults for locales and bootloader.

</details>

---

## 🖱 Hyprland — quick tips & keybindings
<details>
<summary>Move window to workspace 4 (and not switch)</summary>

In `hyprland.conf` add:
```ini
bind = SUPER, 4, movetoworkspace, 4        # switch to workspace 4
bind = SUPER SHIFT, 4, movetoworkspace, 4  # move focused window to ws 4 (doesn't switch)
```
From command line (live environment):
```bash
hyprctl dispatch movetoworkspace 4
```

</details>

---

## 🧩 Packaging — PKGBUILD example
<details>
<summary>Small theme package example</summary>

```bash
pkgname=onrac-theme
pkgver=0.1.0
pkgrel=1
pkgdesc="Onrac GTK + Hyprland theme"
arch=('x86_64')
url="https://github.com/yourusername/onrac"
license=('MIT')
source=("onrac-theme.tar.gz")
sha256sums=('SKIP') # replace with real sums

package() {
  install -d "$pkgdir/usr/share/onrac/themes"
  cp -r "$srcdir"/* "$pkgdir/usr/share/onrac/themes/"
}
```
Build with `makepkg -f` and add to your repo with `repo-add onrac.db.tar.gz *.pkg.tar.zst`.

</details>

---

## ✨ First-boot hook (example)
<details>
<summary>onrac-firstboot (toy example)</summary>

```bash
#!/bin/bash
# /usr/local/bin/onrac-firstboot
# runs once to finalize user rice & services
if [ -f /usr/local/bin/.onrac-firstboot-done ]; then exit 0; fi
# enable recommended services
systemctl enable --now ufw.service
# copy default rice to user
cp -r /etc/skel/.config ~/"$SUDO_USER"/.config
chown -R "$SUDO_USER":"$SUDO_USER" ~/"$SUDO_USER"/.config
touch /usr/local/bin/.onrac-firstboot-done
```
Place this in your `airootfs` and register it to run once after install via Calamares or a systemd --user service.

</details>

---

## 🎨 Theming & Branding best-practices
<details>
<summary>Where to put things in the ISO</summary>

- `/airootfs/etc/os-release` — set `NAME="Onrac"` `PRETTY_NAME="Onrac Linux"` `ID=onrac`  
- `/usr/share/onrac/` — wallpapers, icons, small assets  
- `/airootfs/etc/skel/` — default user rice (`.config/hypr/`, `waybar`, `kitty` etc.)  
- Keep binary & firmware packages separate; keep `airootfs` minimal for smaller ISOs.

</details>

---

## ✅ Contributing & workflow
<details>
<summary>Contribute</summary>

1. Fork repo & create a branch.  
2. Add changes (rice, package, calamares theme).  
3. Add automated CI that builds the ISO and runs a smoke QEMU test.  
4. Open a PR with screenshots & test notes.

Add `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` to guide contributors.

</details>

---

## License & Credits
Onrac uses open source components — choose a license for your configs (`MIT`/`GPL-3.0`). See `LICENSE` in this repo.  
Credits: Arch Linux, Hyprland, Calamares and many community contributors.

---

## Want it tweaked?
If you'd like I can:
- generate a matching `CALAMARES` branding folder,  
- produce a `packages.x86_64` tuned for Hyprland + gaming/editing, or  
- create an `airootfs/etc/skel/` starter rice layout with sample configs — tell me which and I'll produce files you can download.

---

*Generated for Onrac — copy this `README.md` to your repository root. Preview in GitHub to see inline animation (where supported).*

