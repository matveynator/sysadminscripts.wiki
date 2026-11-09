```
#!/usr/bin/env bash
# Debian 11 (Bullseye) — controlled installation of a fixed 5.10 kernel.
# CVE-2026-98432; third-party DSI mirror of Freexian ELTS packages.
# Never runs a distribution upgrade, deletes old kernels or reboots.
set -Eeuo pipefail
umask 077

MIRROR='https://deb.dsi.tecnico.ulisboa.pt/extended-lts'
KEY_URL='https://deb.dsi.tecnico.ulisboa.pt/key'
# DSI archive signing key (verify fingerprint against a second trusted channel).
KEY_FPR='717FBCC0378D542FFA3C458F8C80932645A3368D'
TARGET='linux-image-5.10.0-47-amd64'
TARGET_VERSION='5.10.272-1'
TARGET_RELEASE='5.10.0-47-amd64'
KEYRING='/usr/share/keyrings/dsi-bullseye-cve98432.gpg'
SOURCE='/etc/apt/sources.list.d/zz-temporary-dsi-bullseye-cve98432.list'
PIN='/etc/apt/preferences.d/zz-temporary-dsi-bullseye-cve98432.pref'
WORK=''
CREATED_SOURCE=0
CREATED_PIN=0
CREATED_KEY=0

say() { printf '\n== %s ==\n' "$*"; }
die() { printf 'ERROR: %s\n' "$*" >&2; exit 1; }
cleanup() {
  # Keep the third-party repository disabled outside the installation window.
  (( CREATED_SOURCE == 0 )) || rm -f -- "$SOURCE"
  (( CREATED_PIN == 0 )) || rm -f -- "$PIN"
  (( CREATED_KEY == 0 )) || rm -f -- "$KEYRING"
  if [[ -n "$WORK" && -d "$WORK" ]]; then
    printf '\nAudit directory retained: %s\n' "$WORK"
  fi
}
trap cleanup EXIT

mode="${1:---check}"
case "$mode" in
  --check|--install) ;;
  *) echo "Usage: bash $0 [--check | --install]"; exit 2 ;;
esac

[[ "$(id -u)" -eq 0 ]] || die 'Run as root.'
[[ -r /etc/os-release ]] || die 'Missing /etc/os-release.'
# shellcheck disable=SC1091
. /etc/os-release
[[ "${ID:-}" == debian && "${VERSION_ID:-}" == 11 ]] || die 'Only Debian 11 (Bullseye) is supported.'
[[ "$(dpkg --print-architecture)" == amd64 ]] || die 'Only amd64 is supported.'
if command -v systemd-detect-virt >/dev/null 2>&1; then
  if systemd-detect-virt --container --quiet 2>/dev/null; then
    die 'Detected a container: upgrade the HOST kernel, not the container.'
  fi
fi

say 'SYSTEM'
echo "OS: ${PRETTY_NAME:-Debian 11}"
echo "Running: $(uname -r)"
echo "Target: $TARGET / $TARGET_VERSION"
echo 'Installed kernels:'
dpkg-query -W -f='${db:Status-Abbrev} ${Package} ${Version}\n' 'linux-image*' 2>/dev/null \
  | awk '$1=="ii" {print}' || true
printf 'Target installed: '
if [[ "$(dpkg-query -W -f='${Status} ${Version}' "$TARGET" 2>/dev/null || :)" == "install ok installed $TARGET_VERSION" ]]; then
  echo 'YES'
else
  echo 'NO'
fi
if [[ "$(uname -r)" == "$TARGET_RELEASE" ]]; then
  say 'ALREADY RUNNING TARGET KERNEL'
  echo 'No installation is needed. Verify the CVE status in your audit tool.'
  exit 0
fi
[[ "$mode" == --install ]] || {
  echo
  echo "Read-only check complete. To prepare/install: bash $0 --install"
  exit 0
}

# Do not silently install the wrong flavour on an unusual/custom kernel.
[[ "$(uname -r)" =~ ^5\.10\.0-[0-9]+-amd64$ ]] || \
  die 'Unexpected running kernel flavour; manual kernel/boot review required.'
for cmd in gpg dpkg-query dpkg apt-get apt-cache awk grep df findmnt \
           update-initramfs update-grub mktemp; do
  command -v "$cmd" >/dev/null 2>&1 || die "Missing required command: $cmd"
done
command -v curl >/dev/null 2>&1 || command -v wget >/dev/null 2>&1 || \
  die 'Install curl or wget using trusted existing sources first.'
[[ -t 0 ]] || die 'Interactive terminal required for safety confirmation.'
[[ ! -e "$SOURCE" && ! -e "$KEYRING" && ! -e "$PIN" ]] || \
  die 'Temporary repository files already exist. Check them manually first.'

if [[ -d /sys/firmware/efi ]]; then
  command -v mokutil >/dev/null 2>&1 || \
    die 'UEFI detected but mokutil missing; Secure Boot status is unknown.'
  mokutil --sb-state || die 'Cannot read Secure Boot state.'
  mokutil --sb-state | grep -qi 'SecureBoot disabled' || \
    die 'Secure Boot enabled or unknown. Kernel signing trust must be checked manually.'
fi

# Block nonstandard DKMS environments: kernel replacement may break vital modules.
if dpkg-query -W -f='${Status}' dkms 2>/dev/null | grep -qx 'install ok installed'; then
  if command -v dkms >/dev/null 2>&1 && [[ -n "$(dkms status 2>/dev/null)" ]]; then
    dkms status
    die 'DKMS modules detected. Check and install matching headers/modules manually.'
  fi
fi

# A separately mounted /boot must not be silently left unmounted.
for path in /boot /boot/efi; do
  if [[ -f /etc/fstab ]] && awk -v p="$path" '$1 !~ /^#/ && $2==p {found=1} END {exit !found}' /etc/fstab; then
    mountpoint -q "$path" || die "$path is in /etc/fstab but not mounted."
  fi
done
[[ -d /boot/grub && -f /boot/grub/grub.cfg ]] || \
  die 'GRUB configuration not found; bootloader requires manual review.'
# Older running kernel may already have been removed; require at least one
# *installed* fallback kernel with a GRUB entry instead of failing blindly.
fallback_found=0
for old_kernel in /boot/vmlinuz-5.10.0-*-amd64; do
  [[ -s "$old_kernel" ]] || continue
  old_release="${old_kernel#/boot/vmlinuz-}"
  if grep -Fq "vmlinuz-$old_release" /boot/grub/grub.cfg; then
    fallback_found=1
    break
  fi
done
(( fallback_found == 1 )) || \
  die 'No bootable fallback 5.10 kernel entry found in /boot/grub/grub.cfg.'
if [[ ! -s "/boot/vmlinuz-$(uname -r)" ]]; then
  echo "WARNING: Running kernel image is no longer in /boot; fallback is $old_release."
fi
[[ -n "$(findmnt -n -o SOURCE /)" ]] || die 'Cannot identify root mount.'

free_boot_kb="$(df -Pk /boot | awk 'END{print $4}')"
free_root_kb="$(df -Pk / | awk 'END{print $4}')"
[[ "$free_boot_kb" =~ ^[0-9]+$ && "$free_root_kb" =~ ^[0-9]+$ ]] || \
  die 'Cannot determine filesystem free space.'
if [[ "$(stat -c '%d' /)" == "$(stat -c '%d' /boot)" ]]; then
  (( free_root_kb >= 650000 )) || die 'Less than ~650 MB available on root+/boot filesystem.'
else
  (( free_boot_kb >= 180000 )) || die 'Less than ~180 MB available in /boot.'
  (( free_root_kb >= 450000 )) || die 'Less than ~450 MB available on /.'
fi

broken="$(dpkg --audit 2>&1 || :)"
[[ -z "$broken" ]] || die "dpkg has incomplete packages; repair them first:\n$broken"

say 'BACKUP / AUDIT'
WORK="$(mktemp -d /root/deb11-cve98432.XXXXXXXX)"
cp -a /etc/apt "$WORK/apt-before"
cp -a /etc/default/grub "$WORK/grub-default-before"
cp -a /boot/grub/grub.cfg "$WORK/grub.cfg-before"
if [[ -d /etc/initramfs-tools ]]; then cp -a /etc/initramfs-tools "$WORK/initramfs-before"; fi
if [[ -d /etc/mdadm ]]; then cp -a /etc/mdadm "$WORK/mdadm-before"; fi
uname -a > "$WORK/uname-before.txt"
mount > "$WORK/mounts-before.txt"
dpkg-query -W > "$WORK/packages-before.txt"
echo "Backup: $WORK (does not contain a full disk image)"

say 'VERIFY DSI ARCHIVE KEY'
mkdir -m 700 "$WORK/gnupg"
if command -v curl >/dev/null 2>&1; then
  curl --fail --silent --show-error --location --proto '=https' --tlsv1.2 \
       --connect-timeout 15 --max-time 90 "$KEY_URL" -o "$WORK/key.asc" || \
       die 'Key download failed.'
else
  wget --https-only --timeout=30 -O "$WORK/key.asc" "$KEY_URL" || \
       die 'Key download failed.'
fi
export GNUPGHOME="$WORK/gnupg"
gpg --batch --quiet --no-default-keyring --keyring "$WORK/imported.gpg" \
    --import "$WORK/key.asc" || die 'Cannot import repository public key.'
gpg --batch --no-default-keyring --keyring "$WORK/imported.gpg" \
    --fingerprint --with-colons \
  | awk -F: '$1=="fpr"{print $10}' > "$WORK/fingerprints.txt"
grep -Fxq "$KEY_FPR" "$WORK/fingerprints.txt" || \
  die "Expected DSI fingerprint not found: $KEY_FPR"
echo "Verified pinned fingerprint: $KEY_FPR"
gpg --batch --quiet --no-default-keyring --keyring "$WORK/imported.gpg" \
    --export "$KEY_FPR" > "$WORK/verified-key.gpg"
[[ -s "$WORK/verified-key.gpg" ]] || die 'GPG key export failed.'
install -m 0644 "$WORK/verified-key.gpg" "$KEYRING"
CREATED_KEY=1

# Keep trust limited to this source; never use trusted=yes / AllowUnauthenticated.
cat > "$SOURCE" <<EOF
# Temporary, removed automatically on exit.
deb [arch=amd64 signed-by=$KEYRING] $MIRROR bullseye-lts main
EOF
CREATED_SOURCE=1
cat > "$PIN" <<'EOF'
# Avoid automatic upgrades of unrelated packages from the third-party mirror.
Package: *
Pin: release o=DSI,n=bullseye-lts
Pin-Priority: 1
EOF
CREATED_PIN=1

say 'UPDATE AUTHENTICATED APT INDEXES'
apt-get update -o APT::Update::Error-Mode=any || \
  die 'APT index update failed; no packages installed (fix sources first).'

# Select EXACT version from the verified third-party mirror, not an unrelated repo.
apt-cache madison "$TARGET" | tee "$WORK/apt-madison.txt"
awk -F '|' -v want="$TARGET_VERSION" -v host='deb.dsi.tecnico.ulisboa.pt' \
  '{gsub(/^[ \t]+|[ \t]+$/, "", $2); if ($2==want) {if (index($3,host)>0) found=1; else other=1}} END {exit !(found && !other)}' \
  "$WORK/apt-madison.txt" || \
  die "Exact kernel $TARGET_VERSION is not indexed from DSI. Refusing installation."
apt-cache policy "$TARGET" | tee "$WORK/apt-policy.txt"

say 'SIMULATE EXACT INSTALLATION'
apt-get -s --no-install-recommends install "$TARGET=$TARGET_VERSION" \
  | tee "$WORK/simulation.txt" || die 'APT simulation failed.'
if grep -Eq '^(Remv|Purg) ' "$WORK/simulation.txt"; then
  die 'APT simulation would REMOVE packages. Refusing installation.'
fi
# This conservative policy intentionally refuses dependency upgrades outside linux-*.
if awk '$1=="Inst" && $2 !~ /^linux-/ {bad=1; print "Unexpected package change:",$0} END{exit !bad}' \
       "$WORK/simulation.txt"; then
  die 'APT simulation modifies non-kernel packages; review manually.'
fi

say 'REVIEW BEFORE INSTALLATION'
echo "Current: $(uname -r)"
echo "Install: $TARGET=$TARGET_VERSION"
echo 'No existing kernel package will be explicitly removed.'
echo 'The third-party source, pin and key will be removed when script exits.'
echo 'Reboot will NOT be performed.'
echo "Audit: $WORK"
read -r -p "Type INSTALL $TARGET_RELEASE to proceed: " confirmation
[[ "$confirmation" == "INSTALL $TARGET_RELEASE" ]] || die 'Cancelled: no package installation performed.'

say 'INSTALL ONLY THE REQUESTED KERNEL'
apt-get --no-install-recommends --no-remove install "$TARGET=$TARGET_VERSION" || \
  die 'APT install failed. Do NOT reboot; use the previous kernel and review dpkg/apt logs.'

say 'REBUILD INITRAMFS AND GRUB'
update-initramfs -u -k "$TARGET_RELEASE" || die 'initramfs rebuild failed: DO NOT REBOOT.'
update-grub || die 'update-grub failed: DO NOT REBOOT.'
[[ -s "/boot/vmlinuz-$TARGET_RELEASE" ]] || die 'New vmlinuz missing: DO NOT REBOOT.'
[[ -s "/boot/initrd.img-$TARGET_RELEASE" ]] || die 'New initrd missing: DO NOT REBOOT.'
grep -Fq "vmlinuz-$TARGET_RELEASE" /boot/grub/grub.cfg || \
  die 'Kernel not found in generated GRUB menu: DO NOT REBOOT.'
[[ "$(dpkg-query -W -f='${Status} ${Version}' "$TARGET" 2>/dev/null)" == \
  "install ok installed $TARGET_VERSION" ]] || die 'Package not fully installed.'

say 'INSTALLATION SUCCESSFUL — NO AUTOMATIC REBOOT'
echo "Installed: $TARGET=$TARGET_VERSION"
echo "Running now: $(uname -r) (unchanged until reboot)"
echo "Kernel and initrd exist; GRUB menu has $TARGET_RELEASE."
echo 'Verify bootloader default, disks/RAID/LUKS, and out-of-band console before reboot.'
echo 'Keep old kernels until the new one has booted and storage/network are verified.'
echo 'After a planned reboot: uname -r; test mounts, networking and services.'
```