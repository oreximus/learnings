# Arch Linux System cleanup script

**Date: 2026-12-24**

**Source**: [claude.ai]()
Here are three scripts: a general cleanup, a Resolve remover, and a combined one built from the two. Paste each block into your terminal to save it.

**1. General cleanup (`~/arch-clean.sh`)** asks before each step.

```bash
cat > ~/arch-clean.sh << 'EOF'
#!/usr/bin/env bash
ask() { read -rp $'\n'"$1 [y/N] " a; [[ $a == [yY] ]]; }
has() { command -v "$1" >/dev/null; }
df -h / /home

if ask "Clear user caches (close apps first)?"; then
  rm -rf ~/.cache/*
  has npm && npm cache clean --force
  has flutter && flutter pub cache clean
fi
if ask "Trim pacman package cache?"; then
  sudo pacman -S --needed pacman-contrib && sudo paccache -rk1 && sudo paccache -ruk0
fi
if ask "Remove orphaned packages?"; then
  mapfile -t o < <(pacman -Qtdq)
  (( ${#o[@]} )) && sudo pacman -Rns "${o[@]}"
fi
ask "Trim system logs to 200MB?" && sudo journalctl --vacuum-size=200M
ask "Delete crash dumps?" && sudo rm -rf /var/lib/systemd/coredump/*
ask "Empty Trash?" && rm -rf ~/.local/share/Trash/*
has yay && ask "Clean yay cache?" && yay -Sc
has paru && ask "Clean paru cache?" && paru -Sc
has flatpak && ask "Remove unused Flatpaks?" && flatpak uninstall --unused
has docker && ask "Prune unused Docker data?" && docker system prune -a

# Drivers for GPUs this machine doesn't have
gpu=$(lspci -nn | grep -E '\[03[0-9a-f]{2}\]')
if grep -qE '\[(10de|1002|8086):' <<< "$gpu"; then
  echo "$gpu"
  p=()
  grep -q '\[10de:' <<< "$gpu" || p+=(nvidia nvidia-dkms nvidia-open nvidia-open-dkms nvidia-lts nvidia-utils nvidia-settings opencl-nvidia cuda)
  grep -q '\[1002:' <<< "$gpu" || p+=(xf86-video-amdgpu xf86-video-ati vulkan-radeon rocm-opencl-runtime)
  grep -q '\[8086:' <<< "$gpu" || p+=(xf86-video-intel intel-media-driver libva-intel-driver vulkan-intel intel-compute-runtime)
  for x in "${p[@]}"; do
    pacman -Qq | grep -qx "$x" && ask "Remove unneeded driver $x?" && sudo pacman -Rns "$x"
  done
fi
df -h / /home
EOF
```

**2. Resolve removal (`~/remove-resolve.sh`)**

If you saved this from my earlier message, you already have it and can skip this step.

⚠️ It permanently deletes your Resolve projects and media folder.

```bash
cat > ~/remove-resolve.sh << 'EOF'
#!/usr/bin/env bash
read -rp "Delete DaVinci Resolve and ALL its projects? (yes/no) " ans
[[ $ans == yes ]] || exit 0
for p in davinci-resolve davinci-resolve-studio; do
  pacman -Qq "$p" &>/dev/null && sudo pacman -Rns "$p"
done
sudo rm -rf /opt/resolve /var/BlackmagicDesign
sudo rm -f /usr/share/applications/*{blackmagic,DaVinci}* /{usr/lib,etc}/udev/rules.d/*blackmagic*
rm -rf ~/.local/share/DaVinciResolve ~/"DaVinci Resolve Media"
rm -f ~/.local/share/applications/*{blackmagic,DaVinci}*
EOF
```

**3. Combined (run this now)**

```bash
{ echo '#!/usr/bin/env bash'
  echo '('; cat ~/remove-resolve.sh; echo ')'
  echo '('; cat ~/arch-clean.sh; echo ')'
} > ~/arch-full-clean.sh
bash ~/arch-full-clean.sh
```

It leaves your VMs, Android SDK, pyenv and Rust toolchains alone, since only you know which of those you still need.
