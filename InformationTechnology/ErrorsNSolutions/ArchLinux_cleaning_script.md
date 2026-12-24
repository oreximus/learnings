# Arch Linux System cleanup script

**Date: 2026-12-24**

**Source**: [claude.ai](https://claude.ai/share/88a38dbb-3142-45d0-accd-85c7087f35f8)

I can give you the DaVinci Resolve removal now, but **I don't know your hardware yet**, so I can't safely say which drivers are unnecessary. Removing the wrong one can leave you without graphics, Wi-Fi or a bootable system.

⚠️ This script **permanently deletes your Resolve projects and settings**. Export any projects you want to keep first.

```bash
cat > ~/remove-resolve.sh << 'EOF'
#!/usr/bin/env bash
read -rp "Delete DaVinci Resolve and ALL its projects? (yes/no) " ans
[[ $ans == yes ]] || exit 1

# Remove the package, if installed through pacman/AUR
for p in davinci-resolve davinci-resolve-studio; do
  pacman -Qq "$p" &>/dev/null && sudo pacman -Rns "$p"
done

# Leftovers, including installs from Blackmagic's own installer
sudo rm -rf /opt/resolve /var/BlackmagicDesign
sudo rm -f /usr/share/applications/*blackmagic* /usr/share/applications/*DaVinci*
sudo rm -f /usr/lib/udev/rules.d/*blackmagic* /etc/udev/rules.d/*blackmagic*
rm -rf ~/.local/share/DaVinciResolve ~/"DaVinci Resolve Media"
rm -f ~/.local/share/applications/*blackmagic* ~/.local/share/applications/*DaVinci*
df -h /
EOF
bash ~/remove-resolve.sh
```

For the drivers and tools, run this. It only reads information and deletes nothing:

```bash
{
  echo "== HARDWARE =="; lspci -k; lsusb
  echo "== GPU/DRIVER PACKAGES =="; pacman -Qq | grep -Ei 'nvidia|amd|intel|vulkan|opencl|rocm|cuda|xf86|firmware|dkms'
  echo "== KERNELS =="; pacman -Qq | grep -E '^linux'
  echo "== LARGEST PACKAGES =="
  LC_ALL=C pacman -Qi | awk '/^Name/{n=$3} /^Installed Size/{print $4$5, n}' | sort -rh | head -40
} > ~/system-report.txt
```

Paste the contents of `~/system-report.txt` here (skim it first). I'll then tell you what's safe to remove, why, and give you one script for it. Also mention what you use this machine for, such as Android/Flutter development, VMs, security tools or gaming.
