```
#!/usr/bin/env bash
# Debian 11 Bullseye amd64: install and verify Linux 5.10.272-1 (CVE-2026-98432).
# v7: Optional --ignore-raid-errors for kernel operations; RAID remains visibly unsafe.
# Install/verify/report boot readiness + Debian reboot-required flag (NO AUTO REBOOT).
# DSI /key contains multiple public keys; select ONLY pinned primary fingerprint.
# Verify repo InRelease with that pinned key before APT operations.
# Third-party DSI mirror; NOT an official Debian security repository.
# No dist-upgrade, kernel removal, GRUB_DEFAULT change or automatic reboot.
set -Eeuo pipefail
umask 077

TARGET_K='5.10.0-47-amd64'
TARGET_P="linux-image-${TARGET_K}"
TARGET_V='5.10.272-1'
MIRROR='https://deb.dsi.tecnico.ulisboa.pt/extended-lts'
KEY_URL='https://deb.dsi.tecnico.ulisboa.pt/key'
KEY_FPR='717FBCC0378D542FFA3C458F8C80932645A3368D'
SOURCE='/etc/apt/sources.list.d/zz-dsi-cve98432-temporary.list'
KEYRING='/usr/share/keyrings/dsi-cve98432-temporary.gpg'
PIN='/etc/apt/preferences.d/zz-dsi-cve98432-temporary.pref'
AUDIT=''
TEMP_LIST=''
BOOT_READY='NOT CHECKED'
RAID_RESULT='NOT CHECKED'
IGNORE_RAID_ERRORS=0
RAID_ISSUES=()
MADE_SOURCE=0
MADE_PIN=0
MADE_KEY=0

msg() { printf '\n== %s ==\n' "$*"; }
ok()  { printf '[OK] %s\n' "$*"; }
warn(){ printf '[WARN] %s\n' "$*" >&2; }
die() { printf '[FAIL] %s\n' "$*" >&2; exit 1; }
cleanup() {
  (( MADE_SOURCE == 0 )) || rm -f -- "$SOURCE" || :
  (( MADE_PIN == 0 )) || rm -f -- "$PIN" || :
  (( MADE_KEY == 0 )) || rm -f -- "$KEYRING" || :
  [[ -z "$TEMP_LIST" ]] || rm -f -- "$TEMP_LIST" || :
  [[ -z "$AUDIT" ]] || printf '\nAudit directory: %s\n' "$AUDIT"
}

# The EXIT trap only prints a report. It NEVER schedules or performs a reboot.
finish() {
  local rc="$1"
  trap - EXIT
  cleanup
  show_report "$rc"
  exit "$rc"
}
trap 'finish $?' EXIT

usage() {
  echo "Usage: bash $0 [--check | --verify | --install] [--ignore-raid-errors]" >&2
}
MODE='--install'
MODE_SET=0
for arg in "$@"; do
  case "$arg" in
    --check|--verify|--install)
      (( MODE_SET == 0 )) || { usage; exit 2; }
      MODE="$arg"
      MODE_SET=1
      ;;
    --ignore-raid-errors) IGNORE_RAID_ERRORS=1 ;;
    -h|--help) usage; exit 0 ;;
    *) usage; exit 2 ;;
  esac
done
if (( IGNORE_RAID_ERRORS )); then
  warn 'RAID safety override is enabled: degraded/busy/unknown arrays will NOT block the kernel operation; this does NOT mean reboot is safe.'
fi

need() { command -v "$1" >/dev/null 2>&1 || die "Required program absent: $1"; }
installed_target() {
  [[ "$(dpkg-query -W -f='${Status} ${Version}' "$TARGET_P" 2>/dev/null || :)" == "install ok installed $TARGET_V" ]]
}

# Stop before creating the standard flag if unattended-upgrades could
# convert it into an unattended reboot. Does not modify this system policy.
check_no_auto_reboot() {
  local setting
  command -v apt-config >/dev/null 2>&1 || return 0
  setting="$(apt-config dump 2>/dev/null | awk -F'"' '/^Unattended-Upgrade::Automatic-Reboot[[:space:]]/ {print tolower($2); exit}' || :)"
  case "$setting" in
    true|1|yes) die 'Unattended-Upgrade::Automatic-Reboot is enabled. Disable automatic reboot via your production policy first; no kernel/reboot flag changes made.' ;;
    *) : ;;
  esac
}

# /boot or EFI mount must not be accidentally absent; otherwise an update
# could write files to a shadow directory and later fail to boot.
check_boot_mounts() {
  local path
  for path in /boot /boot/efi; do
    if [[ -f /etc/fstab ]] && awk -v p="$path" '$1 !~ /^#/ && $2==p {found=1} END {exit !found}' /etc/fstab; then
      mountpoint -q "$path" || die "$path exists in fstab but is NOT MOUNTED. DO NOT REBOOT."
    fi
  done
}

# Standard Debian Policy reboot signal (only when fixed target is installed
# but not running). --check and --verify are read-only.
mark_reboot_required() {
  check_no_auto_reboot
  installed_target || return 0
  [[ "$(uname -r)" == "$TARGET_K" ]] && return 0
  mkdir -p /run
  touch /run/reboot-required
  if ! { [[ -r /run/reboot-required.pkgs ]] && grep -Fxq "$TARGET_P" /run/reboot-required.pkgs; }; then
    printf '%s\n' "$TARGET_P" >> /run/reboot-required.pkgs
  fi
  ok 'Created/confirmed /run/reboot-required (no reboot will be performed)'
}

# Running CVE estimate from the *running package*, never the latest package.
running_cve() {
  local r="$(uname -r)" p="linux-image-$(uname -r)" v
  v="$(dpkg-query -W -f='${Status} ${Version}' "$p" 2>/dev/null || :)"
  [[ "$v" == 'install ok installed '* ]] || { echo 'CHECK MANUALLY (running kernel package not installed)'; return; }
  v="${v#install ok installed }"
  if [[ "$r" == "$TARGET_K" && "$v" == "$TARGET_V" ]]; then
    echo 'FIXED (5.10.272-1 is running)'
  elif [[ "$v" =~ ^5\.10\.[0-9]+ ]] ; then
    if dpkg --compare-versions "$v" ge '5.10.272-1'; then
      echo "FIXED/CHECK VENDOR (running package $v)"
    else
      echo "VULNERABLE (running package $v predates 5.10.272-1)"
    fi
  else
    echo 'CHECK MANUALLY (running kernel is custom or package unknown)'
  fi
}

show_report() {
  local exit_rc="$1" run_kernel="$(uname -r)" run_ver installed_label reboot_label flag_label
  run_ver="$(dpkg-query -W -f='${Version}' "linux-image-$run_kernel" 2>/dev/null || :)"
  if installed_target; then installed_label="YES: $TARGET_K / $TARGET_V"; else installed_label='NO'; fi
  if installed_target && [[ "$run_kernel" != "$TARGET_K" ]]; then
    reboot_label='YES — fixed kernel installed but NOT running'
  elif installed_target && [[ "$run_kernel" == "$TARGET_K" ]]; then
    reboot_label='NO — fixed kernel already running'
  else
    reboot_label='KERNEL UPDATE NEEDED FIRST'
  fi
  if [[ -e /run/reboot-required ]]; then flag_label='PRESENT'; else flag_label='ABSENT'; fi
  echo
  echo '============================================================'
  echo ' DEBIAN 11 / CVE-2026-98432 — FINAL REPORT'
  echo '============================================================'
  printf 'Running kernel     : %s (package %s)\n' "$run_kernel" "${run_ver:-unknown}"
  printf 'Running CVE status : %s\n' "$(running_cve)"
  printf 'Fixed kernel       : %s\n' "$installed_label"
  printf 'Reboot needed      : %s\n' "$reboot_label"
  printf 'Reboot flag        : %s (/run/reboot-required)\n' "$flag_label"
  if installed_target && [[ "$run_kernel" != "$TARGET_K" && "$flag_label" == 'ABSENT' ]]; then
    echo 'Reboot notice      : REQUIRED by kernel comparison even without a flag'
  fi
  printf 'MD RAID            : %s\n' "$RAID_RESULT"
  if (( IGNORE_RAID_ERRORS )); then
    echo 'RAID override      : ENABLED (--ignore-raid-errors)'
  fi
  printf 'Boot readiness     : %s\n' "$BOOT_READY"
  local meta_v
  meta_v="$(dpkg-query -W -f='${Version}' linux-image-amd64 2>/dev/null || :)"
  if [[ -n "$meta_v" && "$meta_v" != "$TARGET_V" ]]; then
    printf 'Kernel meta-package: %s (older/different than target; not updated)\n' "$meta_v"
  fi
  if (( exit_rc != 0 )); then
    echo 'RESULT             : FAILED / INCOMPLETE — DO NOT REBOOT ON THIS BASIS'
  elif (( ${#RAID_ISSUES[@]} > 0 )); then
    echo 'RESULT             : KERNEL OPERATION FINISHED WITH RAID WARNINGS — REBOOT SAFETY NOT CONFIRMED'
  elif [[ "$BOOT_READY" == 'PASS' && "$run_kernel" == "$TARGET_K" ]]; then
    echo 'RESULT             : FIXED AND RUNNING'
  elif [[ "$BOOT_READY" == 'PASS' ]]; then
    echo 'RESULT             : FIXED KERNEL READY; REBOOT ONLY IN MAINTENANCE WINDOW'
  elif [[ "$MODE" == '--check' ]] && ! installed_target; then
    echo 'RESULT             : FIXED KERNEL NOT INSTALLED; RUN --install'
  else
    echo 'RESULT             : INSPECTION ONLY / NOT BOOT-VERIFIED'
  fi
  echo 'Automatic reboot   : DISABLED — NEVER performed by this script'
  echo '============================================================'
}

# RAID health problems are fatal by default. With --ignore-raid-errors they
# remain visible as warnings, but do not block installation or verification.
# This option must NOT bypass checks of boot-critical RAID support in initramfs.
raid_problem() {
  local reason="$1"
  RAID_ISSUES+=("$reason")
  if (( IGNORE_RAID_ERRORS )); then
    warn "$reason — ignored for kernel operation; DO NOT assume reboot is safe"
  else
    die "$reason"
  fi
}

check_md_health() {
  local m mdstate d raid_n active_n
  RAID_ISSUES=()
  msg 'MD RAID HEALTH'
  if [[ ! -r /proc/mdstat ]]; then
    RAID_RESULT='UNKNOWN — /proc/mdstat unreadable'
    raid_problem 'Cannot inspect MD RAID health.'
    return 0
  fi
  if ! grep -Eq '^md[^ ]*[[:space:]]*:' /proc/mdstat; then
    RAID_RESULT='NO ACTIVE MD RAID ARRAYS'
    ok 'No active md arrays'
    return 0
  fi
  cat /proc/mdstat
  # [UU] = healthy, [U_] or [_U] = degraded; numeric [2/1] also degraded.
  if grep -Eq '\[[U_]*_[U_]*\]' /proc/mdstat ||
     awk 'match($0, /\[[0-9]+\/[0-9]+\]/) {s=substr($0,RSTART+1,RLENGTH-2); split(s,a,"/"); if(a[1]!=a[2]) bad=1} END{exit !bad}' /proc/mdstat; then
    RAID_RESULT='DEGRADED / MISSING MEMBER'
    raid_problem 'A degraded MD RAID array was detected.'
  fi
  if grep -Eiq '(resync|recovery|reshape|check =|repair =|recover =)' /proc/mdstat; then
    RAID_RESULT='BUSY — synchronization/recovery in progress'
    raid_problem 'MD RAID synchronization/recovery/check in progress.'
  fi
  if command -v mdadm >/dev/null 2>&1; then
    while read -r m; do
      [[ -n "$m" ]] || continue
      d="$(mdadm --detail "/dev/$m" 2>/dev/null || :)"
      if [[ -z "$d" ]]; then
        RAID_RESULT="UNKNOWN: mdadm --detail /dev/$m failed"
        raid_problem "Could not confirm MD RAID health for /dev/$m."
        continue
      fi
      mdstate="$(awk -F: '/^[[:space:]]*State[[:space:]]*:/ {print $2; exit}' <<< "$d")"
      printf 'RAID /dev/%s:%s\n' "$m" "$mdstate"
      if grep -Eiq 'degrad|fail|recover|resync|reshape|inactive' <<< "$mdstate"; then
        RAID_RESULT='DEGRADED / NOT QUIESCENT'
        raid_problem "Unhealthy RAID array /dev/$m: $mdstate"
      fi
      # For redundant arrays, compare Raid Devices vs Active Devices.
      raid_n="$(awk -F: '/^[[:space:]]*Raid Devices[[:space:]]*:/ {gsub(/ /,"",$2);print $2;exit}' <<< "$d")"
      active_n="$(awk -F: '/^[[:space:]]*Active Devices[[:space:]]*:/ {gsub(/ /,"",$2);print $2;exit}' <<< "$d")"
      if [[ "$raid_n" =~ ^[0-9]+$ && "$active_n" =~ ^[0-9]+$ ]] && (( active_n < raid_n )); then
        RAID_RESULT='DEGRADED / NOT ALL RAID DEVICES ACTIVE'
        raid_problem "MD RAID /dev/$m has $active_n active of $raid_n required devices."
      fi
    done < <(awk '/^md[^ ]*[[:space:]]*:/ {print $1}' /proc/mdstat)
  else
    warn 'mdadm command absent; checked kernel /proc/mdstat only'
  fi
  if (( ${#RAID_ISSUES[@]} > 0 )); then
    RAID_RESULT="WARNINGS IGNORED (${#RAID_ISSUES[@]} RAID health issue(s))"
    warn 'RAID check completed with overridden issues; a reboot could lose access to disks or filesystems.'
  else
    RAID_RESULT='HEALTHY (active arrays, no degradation detected)'
    ok "$RAID_RESULT"
  fi
}

# Physical NIC driver presence (warnings only: interface naming/network policy
# and firmware behaviour cannot be proven without a real reboot).
check_nic_drivers() {
  local path nic module missing=0
  msg 'PHYSICAL NIC DRIVER CHECK'
  if ! command -v modinfo >/dev/null 2>&1; then
    warn 'modinfo unavailable; cannot validate network modules'
    return 0
  fi
  for path in /sys/class/net/*; do
    [[ -e "$path/device" ]] || continue
    nic="${path##*/}"
    if [[ ! -e "$path/device/driver/module" ]]; then
      warn "NIC $nic: driver module not identifiable (possibly built-in)"
      continue
    fi
    module="$(basename "$(readlink -f "$path/device/driver/module")")"
    if modinfo -k "$TARGET_K" "$module" >/dev/null 2>&1; then
      ok "NIC $nic: $module is available for $TARGET_K"
    else
      warn "NIC $nic: cannot find $module for target kernel"
      missing=1
    fi
  done
  (( missing == 0 )) || die 'NIC driver missing for target kernel. DO NOT REBOOT.'
}

# Verify a root filesystem support module: either built into kernel or present in initramfs.
check_fs_support() {
  local config="$1" module="$2" label="$3"
  if [[ -r "/boot/config-$TARGET_K" ]] &&
     grep -Eq "^CONFIG_${config}=y$" "/boot/config-$TARGET_K"; then
    ok "$label filesystem driver built into kernel"
  elif grep -Eq "(^|/)${module}\\.ko(\\.[^/]*)?$" "$TEMP_LIST"; then
    ok "$label filesystem driver present in initramfs"
  else
    die "$label filesystem driver not confirmed in initramfs or kernel config. DO NOT REBOOT."
  fi
}

verify_boot() {
  BOOT_READY='FAIL / INCOMPLETE'
  msg 'VERIFY INSTALLED KERNEL AND BOOT READINESS'
  check_md_health
  installed_target || die "$TARGET_P=$TARGET_V not fully installed"
  local kernel_file="/boot/vmlinuz-$TARGET_K"
  local initrd="/boot/initrd.img-$TARGET_K"
  [[ -s "$kernel_file" ]] || die "Missing $kernel_file"
  [[ -s "$initrd" ]] || die "Missing $initrd"
  [[ -d "/lib/modules/$TARGET_K" ]] || die "Missing /lib/modules/$TARGET_K"
  [[ -s "/boot/config-$TARGET_K" ]] || die "Missing /boot/config-$TARGET_K"
  ok "Kernel image, initramfs, config and module directory exist"
  need lsinitramfs
  TEMP_LIST="$(mktemp /tmp/cve98432-initrd.XXXXXXXX)"
  lsinitramfs "$initrd" > "$TEMP_LIST" || die 'Cannot read initramfs contents. DO NOT REBOOT.'
  [[ -s "$TEMP_LIST" ]] || die 'Initramfs appears empty.'
  ok 'Initramfs is readable'

  local root_src root_type chain root_fs
  root_src="$(findmnt -n -o SOURCE / || :)"
  root_fs="$(findmnt -n -o FSTYPE / || :)"
  [[ -n "$root_src" && -n "$root_fs" ]] || die 'Unable to identify root filesystem'
  chain="$(lsblk -n -r -s -o TYPE "$root_src" 2>/dev/null || :)"
  printf 'Root: %s (%s)\nDevice chain types:\n%s\n' "$root_src" "$root_fs" "$chain"

  case "$root_fs" in
    ext4) check_fs_support EXT4_FS ext4 ext4 ;;
    xfs) check_fs_support XFS_FS xfs XFS ;;
    btrfs) check_fs_support BTRFS_FS btrfs Btrfs ;;
    *) die "Unsupported root filesystem $root_fs: boot compatibility requires manual review. DO NOT REBOOT." ;;
  esac

  if grep -Eq '^lvm$' <<< "$chain"; then
    if grep -Eq '(^|/)(lvm|lvm.static)$' "$TEMP_LIST"; then
      ok 'LVM command included in initramfs'
    else
      die 'Root uses LVM / device mapper, but lvm binary is absent from initramfs. DO NOT REBOOT.'
    fi
    if grep -Eq '^CONFIG_BLK_DEV_DM=y$' "/boot/config-$TARGET_K" ||
       grep -Eq '(^|/)dm-mod\.ko(\.[^/]*)?$' "$TEMP_LIST"; then
      ok 'Device mapper driver present / built in'
    else
      die 'Device mapper kernel driver not confirmed. DO NOT REBOOT.'
    fi
  fi
  if [[ "$root_src" == /dev/mapper/* ]] && [[ -z "$chain" ]]; then
    die 'Mapped root storage device could not be resolved by lsblk. DO NOT REBOOT.'
  fi
  if grep -Eq '^raid[0-9]*$|^md$' <<< "$chain"; then
    if grep -Eq '(^|/)mdadm$|(^|/)mdadm\.conf$' "$TEMP_LIST"; then
      ok 'RAID/mdadm support present in initramfs'
    else
      die 'Root is on MD RAID but initramfs has no identifiable mdadm support. DO NOT REBOOT.'
    fi
  fi
  if grep -Eq '^crypt$' <<< "$chain"; then
    if grep -Eq '(^|/)(cryptsetup|cryptroot)$|(^|/)cryptroot/' "$TEMP_LIST"; then
      ok 'LUKS/cryptroot utilities present in initramfs'
    else
      die 'Root uses encryption but cryptroot/cryptsetup not found in initramfs. DO NOT REBOOT.'
    fi
  fi
  if [[ -s /etc/crypttab ]] && grep -Eq '^[[:space:]]*[^#[:space:]]' /etc/crypttab; then
    warn '/etc/crypttab has entries: check encrypted volumes after boot (even if not root)'
  fi
  rm -f -- "$TEMP_LIST"; TEMP_LIST=''

  [[ -s /boot/grub/grub.cfg ]] || die '/boot/grub/grub.cfg missing or empty. DO NOT REBOOT.'
  local grub_def first_entry first_kernel first_initrd env_entries
  grub_def="$(grep -hE '^[[:space:]]*GRUB_DEFAULT=' /etc/default/grub /etc/default/grub.d/*.cfg 2>/dev/null | tail -n1 | sed 's/^[^=]*=//' | tr -d '\047\042[:space:]' || :)"
  [[ -n "$grub_def" ]] || grub_def=0
  printf 'GRUB_DEFAULT (from config): %s\n' "$grub_def"
  [[ "$grub_def" == 0 ]] || die 'GRUB_DEFAULT is not 0; cannot confirm that first menu entry boots. DO NOT REBOOT.'
  first_entry="$(awk '/^(menuentry|submenu) / {print; exit}' /boot/grub/grub.cfg)"
  [[ "$first_entry" == menuentry* ]] || die 'First GRUB entry is not a kernel entry. DO NOT REBOOT.'
  first_kernel="$(awk '
    /^menuentry / && !in_first {in_first=1; next}
    in_first && /^}/ {exit}
    in_first && /^[[:space:]]*linux(efi)?[[:space:]]/ {print $2; exit}
  ' /boot/grub/grub.cfg)"
  first_initrd="$(awk '
    /^menuentry / && !in_first {in_first=1; next}
    in_first && /^}/ {exit}
    in_first && /^[[:space:]]*initrd(efi)?[[:space:]]/ {print $2; exit}
  ' /boot/grub/grub.cfg)"
  printf 'First entry: %s\n' "$first_entry"
  printf 'First Linux: %s\nFirst initrd: %s\n' "$first_kernel" "$first_initrd"
  [[ "$first_kernel" == *"vmlinuz-$TARGET_K" ]] || die 'First GRUB entry does not boot target kernel. DO NOT REBOOT.'
  [[ "$first_initrd" == *"initrd.img-$TARGET_K"* ]] || die 'First GRUB entry lacks target initramfs. DO NOT REBOOT.'
  ok 'GRUB_DEFAULT=0 selects first menu entry, which uses requested kernel and initramfs'

  if command -v grub-editenv >/dev/null 2>&1; then
    env_entries="$(grub-editenv list 2>/dev/null || :)"
    if grep -Eq '^next_entry=' <<< "$env_entries"; then
      die 'GRUB has a pending grub-reboot next_entry override. DO NOT REBOOT until reviewed.'
    fi
  fi
  local fallback=0 old rel
  for old in /boot/vmlinuz-5.10.0-*-amd64; do
    [[ -s "$old" ]] || continue
    rel="${old#/boot/vmlinuz-}"
    [[ "$rel" == "$TARGET_K" ]] && continue
    if grep -Fq "vmlinuz-$rel" /boot/grub/grub.cfg &&
       [[ "$(dpkg-query -W -f='${Status}' "linux-image-$rel" 2>/dev/null || :)" == 'install ok installed' ]]; then
      printf 'Fallback: %s\n' "$rel"
      fallback=1
      break
    fi
  done
  (( fallback == 1 )) || die 'No other installed kernel with GRUB menu entry confirmed. DO NOT REBOOT.'
  ok 'Older kernel available for GRUB fallback'

  if [[ -d /sys/firmware/efi ]]; then
    need mokutil
    local sb
    sb="$(mokutil --sb-state 2>&1 || :)"
    printf 'Secure Boot: %s\n' "$sb"
    grep -qi 'SecureBoot disabled' <<< "$sb" || die 'Secure Boot enabled/unknown: boot trust not validated. DO NOT REBOOT.'
  fi
  if command -v dkms >/dev/null 2>&1 && [[ -n "$(dkms status 2>/dev/null || :)" ]]; then
    dkms status
    if ! dkms status 2>/dev/null | grep -Fq ", $TARGET_K, "; then
      die 'DKMS modules exist but none are reported built for target kernel. DO NOT REBOOT.'
    fi
    warn 'DKMS modules detected: verify ALL required modules rebuilt for target kernel.'
  fi
  check_nic_drivers
  echo "Running kernel: $(uname -r)"
  if [[ "$(uname -r)" == "$TARGET_K" ]]; then
    ok 'Target kernel is already running (CVE-fixed version installed)'
  else
    warn "Target kernel is installed and selected in GRUB, but $(uname -r) is still running"
  fi
  warn 'Checks cannot prove firmware boots this GRUB instance or guarantee remote network availability.'
  warn 'For remote storage hosts, confirm out-of-band console, root device, RAID health, and maintenance window before reboot.'
  BOOT_READY='PASS'
  msg 'BOOT READINESS CHECKS PASSED (NO AUTOMATIC REBOOT)'
}

need dpkg-query; need findmnt; need lsblk; need awk; need grep
[[ "$(id -u)" == 0 ]] || die 'Run as root.'
[[ -r /etc/os-release ]] || die 'Missing /etc/os-release.'
# shellcheck disable=SC1091
. /etc/os-release
[[ "${ID:-}" == debian && "${VERSION_ID:-}" == 11 ]] || die 'Only Debian 11 is supported.'
[[ "$(dpkg --print-architecture)" == amd64 ]] || die 'Only amd64 is supported.'
if command -v systemd-detect-virt >/dev/null 2>&1 &&
   systemd-detect-virt --container --quiet 2>/dev/null; then
  die 'Detected container: install kernel on the physical LXC host instead.'
fi

msg 'SYSTEM'
printf 'OS: %s\nRunning: %s\nTarget: %s=%s\n' "${PRETTY_NAME:-Debian 11}" "$(uname -r)" "$TARGET_P" "$TARGET_V"
printf 'Installed kernels:\n'
dpkg-query -W -f='${db:Status-Abbrev} ${Package} ${Version}\n' 'linux-image*' 2>/dev/null | grep '^ii ' || :
if installed_target; then
  ok 'Fixed kernel package already installed; no repository changes needed.'
  if [[ "$MODE" == '--install' ]]; then
    check_boot_mounts
    mark_reboot_required
  fi
  verify_boot
  exit 0
fi

if [[ "$MODE" == --verify ]]; then
  die 'Target kernel not yet installed; use --install.'
fi
if [[ "$MODE" == --check ]]; then
  check_md_health
  echo 'Target kernel not installed. Read-only check complete. Use --install to install CVE fix.'
  exit 0
fi

# New installation only: thorough preflight and controlled third-party APT access.
msg 'PREINSTALL SAFETY CHECKS'
check_no_auto_reboot
check_md_health
check_boot_mounts
[[ "$(uname -r)" =~ ^5\.10\.0-[0-9]+-amd64$ ]] || die 'Running kernel is not standard Debian 11 amd64 5.10: manual review required.'
for p in gpg gpgv apt-get apt-cache update-initramfs update-grub mktemp mountpoint df stat lsinitramfs; do need "$p"; done
command -v curl >/dev/null 2>&1 || command -v wget >/dev/null 2>&1 || die 'curl or wget required'
[[ -d /boot/grub && -s /boot/grub/grub.cfg ]] || die 'Existing GRUB configuration not found; manual review required'
if [[ -d /sys/firmware/efi ]]; then
  need mokutil
  mokutil --sb-state | grep -qi 'SecureBoot disabled' || die 'Secure Boot enabled/unknown: refusal to install an unverified kernel trust chain'
fi
if command -v dkms >/dev/null 2>&1 && [[ -n "$(dkms status 2>/dev/null || :)" ]]; then
  dkms status
  warn 'DKMS modules present: installation may proceed, but verify modules before reboot'
fi
for path in /boot /boot/efi; do
  if [[ -f /etc/fstab ]] && awk -v p="$path" '$1 !~ /^#/ && $2==p {found=1} END {exit !found}' /etc/fstab; then
    mountpoint -q "$path" || die "$path listed in fstab but not mounted"
  fi
done
broken="$(dpkg --audit 2>&1 || :)"
[[ -z "$broken" ]] || die "dpkg has unfinished packages:\n$broken"
free_boot="$(df -Pk /boot | awk 'END{print $4}')"
free_root="$(df -Pk / | awk 'END{print $4}')"
[[ "$free_boot" =~ ^[0-9]+$ && "$free_root" =~ ^[0-9]+$ ]] || die 'Could not measure free space'
if [[ "$(stat -c %d /boot)" == "$(stat -c %d /)" ]]; then
  (( free_root > 650000 )) || die 'Insufficient root+/boot free space (need at least ~650 MB)'
else
  (( free_boot > 180000 && free_root > 450000 )) || die 'Insufficient space on /boot or /'
fi
old_fallback=0
for f in /boot/vmlinuz-5.10.0-*-amd64; do
  [[ -s "$f" ]] || continue
  if grep -Fq "vmlinuz-${f#/boot/vmlinuz-}" /boot/grub/grub.cfg; then old_fallback=1; break; fi
done
(( old_fallback == 1 )) || die 'No bootable existing 5.10 kernel found in GRUB config'

msg 'SAVE CONFIGURATION / AUDIT'
AUDIT="$(mktemp -d /root/deb11-kernel-cve98432.XXXXXXXX)"
cp -a /etc/apt "$AUDIT/apt-before" # root-only audit may contain APT credentials
cp -a /etc/default/grub "$AUDIT/grub-default-before"
cp -a /boot/grub/grub.cfg "$AUDIT/grub.cfg-before"
[[ ! -d /etc/initramfs-tools ]] || cp -a /etc/initramfs-tools "$AUDIT/initramfs-before"
[[ ! -d /etc/mdadm ]] || cp -a /etc/mdadm "$AUDIT/mdadm-before"
uname -a > "$AUDIT/kernel-before.txt"
findmnt -R > "$AUDIT/mounts-before.txt" || :
lsblk -f > "$AUDIT/blockdevices-before.txt" || :
cat /proc/mdstat > "$AUDIT/mdstat-before.txt" 2>/dev/null || :
dpkg-query -W > "$AUDIT/packages-before.txt"
echo "Audit: $AUDIT (not a full data/RAID backup)"

msg 'VERIFY ARCHIVE KEY FINGERPRINT'
mkdir -m 700 "$AUDIT/gnupg"
if command -v curl >/dev/null 2>&1; then
  curl --fail --silent --show-error --location --proto '=https' --tlsv1.2 \
       --connect-timeout 15 --max-time 90 "$KEY_URL" -o "$AUDIT/key.asc" || die 'Key download failed'
else
  wget --https-only --timeout=30 -O "$AUDIT/key.asc" "$KEY_URL" || die 'Key download failed'
fi
export GNUPGHOME="$AUDIT/gnupg"
gpg --batch --quiet --no-default-keyring --keyring "$AUDIT/import.gpg" --import "$AUDIT/key.asc" || die 'Cannot import DSI key'
# The /key URL currently publishes MULTIPLE primary OpenPGP keys.
# Treat the expected, independently pinned fingerprint as an allow-list.
mapfile -t downloaded_fprs < <(gpg --batch --no-default-keyring --keyring "$AUDIT/import.gpg" --with-colons --fingerprint | awk -F: '$1=="pub"{want=1;next} $1=="fpr"&&want{print $10;want=0}')
printf 'Primary fingerprints in downloaded key bundle:\n'
printf '  %s\n' "${downloaded_fprs[@]}"
printf '%s\n' "${downloaded_fprs[@]}" | grep -Fxq "$KEY_FPR" || die 'Pinned DSI signing fingerprint absent from the downloaded key bundle; refusing to trust an unknown key'
# Export *only* the pinned key; never add every downloaded key to APT.
gpg --batch --quiet --no-default-keyring --keyring "$AUDIT/import.gpg" --export "$KEY_FPR" > "$AUDIT/key.gpg"
[[ -s "$AUDIT/key.gpg" ]] || die 'Pinned key export failed'
mapfile -t exported_fprs < <(gpg --batch --show-keys --with-colons "$AUDIT/key.gpg" 2>/dev/null | awk -F: '$1=="pub"{want=1;next} $1=="fpr"&&want{print $10;want=0}')
[[ "${#exported_fprs[@]}" -eq 1 && "${exported_fprs[0]}" == "$KEY_FPR" ]] || die 'Exported keyring does not contain exactly the pinned key'
ok "Selected exactly one trusted DSI archive key: $KEY_FPR"

msg 'VERIFY SIGNED REPOSITORY INDEX USING PINNED KEY'
INRELEASE_URL="$MIRROR/dists/bullseye-lts/InRelease"
if command -v curl >/dev/null 2>&1; then
  curl --fail --silent --show-error --location --proto '=https' --tlsv1.2 \
       --connect-timeout 15 --max-time 90 "$INRELEASE_URL" -o "$AUDIT/InRelease" || die 'Failed to download InRelease; no APT changes made'
else
  wget --https-only --timeout=30 -O "$AUDIT/InRelease" "$INRELEASE_URL" || die 'Failed to download InRelease; no APT changes made'
fi
[[ -s "$AUDIT/InRelease" ]] || die 'Downloaded InRelease empty'
gpgv --keyring "$AUDIT/key.gpg" "$AUDIT/InRelease" || die 'InRelease is NOT signed by pinned DSI key. Do not import another key without independent verification.'
grep -Eq '^Suite: bullseye-lts$|^Codename: bullseye-lts$' "$AUDIT/InRelease" || die 'Signed InRelease does not declare expected bullseye-lts suite/codename'
ok 'bullseye-lts InRelease cryptographically verified with pinned DSI key'

# Detect any existing references to this URL; never create duplicate Signed-By lines.
# Debian deb822 .sources syntax is rejected for manual review instead of silently edited.
mapfile -t dsi_refs < <(grep -RIlF "$MIRROR" /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null || :)
if (( ${#dsi_refs[@]} == 0 )); then
  [[ ! -e "$SOURCE" && ! -e "$PIN" && ! -e "$KEYRING" ]] || die 'Previous temporary DSI configuration already exists'
  install -m 0644 "$AUDIT/key.gpg" "$KEYRING"
  MADE_KEY=1
  printf 'deb [arch=amd64 signed-by=%s] %s bullseye-lts main\n' "$KEYRING" "$MIRROR" > "$SOURCE"
  MADE_SOURCE=1
  ok 'Added temporary scoped DSI source'
elif (( ${#dsi_refs[@]} == 1 )); then
  existing_file="${dsi_refs[0]}"
  [[ "$existing_file" != *.sources ]] || die 'DSI appears in a .sources file; review existing deb822 Signed-By configuration manually'
  mapfile -t dsi_lines < <(grep -E "^[[:space:]]*deb[[:space:]]" "$existing_file" | grep -F "$MIRROR" | grep -F 'bullseye-lts' || :)
  [[ "${#dsi_lines[@]}" -eq 1 ]] || die 'Existing DSI source is disabled, duplicated or uses an unexpected suite; review manually'
  signedby="$(sed -nE 's/.*signed-by=([^] ]+).*/\1/p' <<< "${dsi_lines[0]}")"
  [[ "$signedby" == /* && -r "$signedby" ]] || die 'Existing DSI source lacks readable, scoped Signed-By keyring'
  mapfile -t existing_fprs < <(gpg --batch --show-keys --with-colons "$signedby" 2>/dev/null | awk -F: '$1=="pub"{want=1;next} $1=="fpr"&&want{print $10;want=0}')
  printf '%s\n' "${existing_fprs[@]}" | grep -Fxq "$KEY_FPR" || die 'Existing DSI source keyring does not contain the pinned DSI key'
  if (( ${#existing_fprs[@]} > 1 )); then
    warn "Existing $signedby trusts additional keys; InRelease was separately verified with ONLY pinned key. Review existing trust configuration."
  fi
  ok "Reusing existing DSI source and keyring: $signedby"
else
  die 'DSI mirror is referenced in multiple APT source files. Remove duplicate sources manually first.'
fi
[[ ! -e "$PIN" ]] || die "Unexpected existing APT pin: $PIN"
cat > "$PIN" <<'EOF'
# Limit third-party repo preference; exact version installation is still explicit.
Package: *
Pin: origin deb.dsi.tecnico.ulisboa.pt
Pin-Priority: 1
EOF
MADE_PIN=1

msg 'AUTHENTICATED APT UPDATE'
apt-get update || die 'APT update failed, no kernel package installed'
apt-cache policy "$TARGET_P" | tee "$AUDIT/target-policy.txt"
apt-cache madison "$TARGET_P" | tee "$AUDIT/madison.txt"
awk -F '|' -v v="$TARGET_V" -v host='deb.dsi.tecnico.ulisboa.pt' '
  {gsub(/^[ \t]+|[ \t]+$/, "", $2); if($2==v && index($3,host)>0) hit=1}
  END {exit !hit}
' "$AUDIT/madison.txt" || die 'Exact target package/version was not found in authenticated DSI APT indexes'

msg 'APT INSTALLATION SIMULATION'
apt-get -s --no-install-recommends install "$TARGET_P=$TARGET_V" | tee "$AUDIT/simulation.txt" || die 'APT simulation failed'
if grep -Eq '^(Remv|Purg) ' "$AUDIT/simulation.txt"; then
  die 'APT would remove packages; installation refused'
fi
if awk '$1=="Inst" && $2 !~ /^linux-/ {print "Unexpected install/update: " $0; bad=1} END{exit !bad}' "$AUDIT/simulation.txt"; then
  die 'APT wants to install/update non-kernel packages; manual review required'
fi
printf '\nDebian 11 amd64 verified; installing selected kernel automatically.\n'
printf 'No distribution upgrade, no kernel removal, no automatic reboot.\n'

msg 'INSTALL KERNEL'
DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=l APT_LISTCHANGES_FRONTEND=none apt-get -y --no-install-recommends --no-remove install "$TARGET_P=$TARGET_V" || die 'APT installation failed; DO NOT REBOOT'
installed_target || die 'Target package does not show install ok installed'
mark_reboot_required

msg 'ENSURE INITRAMFS AND UPDATE GRUB'
if [[ -s "/boot/initrd.img-$TARGET_K" ]]; then
  update-initramfs -u -k "$TARGET_K" || die 'Initramfs update failed; DO NOT REBOOT'
else
  update-initramfs -c -k "$TARGET_K" || die 'Initramfs creation failed; DO NOT REBOOT'
fi
update-grub || die 'GRUB regeneration failed; DO NOT REBOOT'
verify_boot
msg 'INSTALLATION COMPLETE — REBOOT MANUALLY ONLY AFTER CONSOLE/RAID CHECK'
echo "After planned reboot: uname -r (expected $TARGET_K); systemctl --failed; findmnt -R; cat /proc/mdstat"
```