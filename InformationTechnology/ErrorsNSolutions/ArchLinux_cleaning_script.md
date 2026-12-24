# Arch Linux System cleanup script

**Date: 2026-12-24**

**Source**: [claude.ai]()

Yes. This script detects your GPU and finds drivers for hardware you don't have. By default it **only reports**, and nothing is removed until you run it with `--apply`.

```bash
cat > ~/arch-clean.sh << 'EOF'
#!/usr/bin/env bash
gpu=$(lspci -nn | grep -E '\[03[0-9a-f]{2}\]')
if ! grep -qE '\[(10de|1002|8086):' <<< "$gpu"; then
  echo "No NVIDIA/AMD/Intel GPU detected, stopping."; exit 1
fi
echo "Detected GPU(s):"; echo "$gpu"

pkgs=()
grep -q '\[10de:' <<< "$gpu" || pkgs+=(nvidia nvidia-dkms nvidia-open nvidia-open-dkms
  nvidia-lts nvidia-utils lib32-nvidia-utils nvidia-settings opencl-nvidia cuda
  libva-nvidia-driver vulkan-nouveau xf86-video-nouveau)
grep -q '\[1002:' <<< "$gpu" || pkgs+=(xf86-video-amdgpu xf86-video-ati
  vulkan-radeon lib32-vulkan-radeon rocm-opencl-runtime)
grep -q '\[8086:' <<< "$gpu" || pkgs+=(xf86-video-intel intel-media-driver
  libva-intel-driver vulkan-intel lib32-vulkan-intel intel-compute-runtime)

found=()
for p in "${pkgs[@]}"; do
  pacman -Qq 2>/dev/null | grep -qx "$p" && found+=("$p")
done

echo; echo "Drivers for absent GPUs: ${found[*]:-none}"
echo "Orphans:"; pacman -Qtdq || echo none

[[ $1 == --apply ]] || { echo; echo "Report only. Use --apply to remove."; exit; }

# One at a time, so you can refuse any of them
for p in "${found[@]}"; do sudo pacman -Rns "$p"; done
mapfile -t orphans < <(pacman -Qtdq)
(( ${#orphans[@]} )) && sudo pacman -Rns "${orphans[@]}"
df -h /
EOF
bash ~/arch-clean.sh
```

Check the report, then run:

```bash
bash ~/arch-clean.sh --apply
```

Read each pacman list before pressing `y`. If you use an external GPU, plug it in first so it gets detected. If pacman says a package is required by another, leave it installed.

The script doesn't touch firmware, kernels or apps, because hardware detection can't tell what you need there. It also won't remove Resolve, so use the earlier script for that.
