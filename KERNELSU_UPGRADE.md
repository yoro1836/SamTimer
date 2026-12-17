# KernelSU v3.3.2 upgrade — ElinATimer / SamTimer

Branch: `ksu-v3.3.2` · base commit: `8cb22cc9539b16695dd0e30553407236606d5e2a` (master)

## 1. Integration model (before)

| Component | Location | Before |
| --- | --- | --- |
| KernelSU source | — | **Not vendored**, no submodule, no kernel source tree |
| Manager APK | — | **Not vendored**; external KernelSU-Next manager `com.rifsxd.ksunext` required |
| Kernel-side + ksud | `app/src/main/jniLibs/arm64-v8a/libksud.so` | Prebuilt KernelSU-Next 3.4.2 (`3.4.2 (uapi: 5)`), embedded `android14-6.1_kernelsu.ko` (KDP/no-patch-text lineage), sha256 `679504dd4e104dc1a296ed4ec795b5a5f3e808c2bd345a7ecfa201b40f1dca1d` |
| Manager package passed to late-load | `app/src/main/cpp/timer.c` (2 call sites + comments) and `README.md` | `com.rifsxd.ksunext` |
| Build | `app/build.gradle.kts`, `.github/workflows/ci.yml` | Gradle `assembleDebug`; `libksud.so` copied as a prebuilt, unverified |

## 2. Upstream v3.3.2 provenance (`https://github.com/tiann/KernelSU`, tag `v3.3.2`, commit `fdd2012b811825045f757d6dc502707558f140f7`)

| Asset | sha256 | Use in fork |
| --- | --- | --- |
| `ksud-aarch64-linux-android` (6,976,520 B) | `6f8bea8ebd31517fa78b0f49855d2eec1505d4bc9891fc1e565d760a3d12833c` | **Replaced** `app/src/main/jniLibs/arm64-v8a/libksud.so`; reports `3.3.2 (uapi: 7)` and embeds `android14-6.1_kernelsu.ko` |
| `KernelSU_v3.3.2_32767-release.apk` (14,877,611 B) | `6ec8cf9be90b88328e9298702b43be42c1d12f8843c34dddf8de6bee38115790` | Not vendored by fork; install on device as `me.weishu.kernelsu` (replaces external KernelSU-Next manager) |
| `lkm-aarch64-android14-6.1_kernelsu.ko` (484,200 B) | `47bca54a1312e160545e526aad6a76fe0f8e6748cc155cbdcae0344a22d4c10d` | Standalone release LKM; the matching module is embedded inside `ksud-aarch64-linux-android` (built with `pack_lkm: true`). LKM strings: `welcome to KernelSU version 32767, package name me.weishu.kernelsu` |

The fork vendors no KernelSU source and no submodule, so no rebase/cherry-pick
applies; the binary artifact was replaced after SHA-256 verification against
the GitHub release digest, and the fork-side kernel/ksud callers were patched
to the v3.3.2 UAPI/package contract.

## 3. v3.3.2 kernel-side checks

- UAPI: `uapi/supercall.h` line 16 `KERNEL_SU_UAPI_VERSION = 7`; release `ksud` reports `3.3.2 (uapi: 7)`; embedded LKM is from the same v3.3.2 tag. UAPI 7 adds UID policy snapshots/change notifications; `ksu_get_info_cmd` stays `{version, flags, features, uapi_version}` and matches `verify_kernelsu_control()` in `timer.c`.
- `fix func change in 6.19+` — commit `e9ef3540a` (PR #3917): `kernel/preinit/preinit.c` uses `EMPTY_VMA_FLAGS` for `shmem_file_setup` on `LINUX_VERSION_CODE >= 6.19`; target kernel is 6.1.162 so no conflict.
- `Handle execveat selinux_setup exec on Android 17 QPR3` — commit `96770dfb8` (PR #3911): `kernel/hook/syscall_event_bridge.c` accepts PID 1 `execveat` unless `AT_EMPTY_PATH`; present in v3.3.2 tag.
- `su_mount_ns: move ksys_unshare to ksyscall` — commit `0f58f12c2` (PR #3916): `kernel/infra/su_mount_ns.c` uses `ksyscall(unshare, CLONE_NEWNS)` / `ksyscall(setns, ...)`; present in v3.3.2 tag.
- Late-load hardening in v3.3.2: `4fa3fc726` (disable ksud execve hook in late-load mode), `2a8722f45` (switch to init mount namespace during late-load), `5984b158f` (resolve non-exported selinux symbols via kallsyms), `9041b5402` (require AVC `LOAD_POLICY` for sepolicy patching).
- Timing side-channel: issue #3938 "Mitigate selinux_hide timing side-channel exposure" is closed; the `selinux_hide` parsing/aligned-policy fixes (`db6263d3b` #3936, `ca3466597` #3981, `28db74f6f` #3964) are in the tag. No v3.3.2 commit references a timing-side-channel CVE by name.
- CVE-2026-43499 is a mainline `rtmutex: Use waiter::task instead of current in remove_waiter()` fix, **not a KernelSU late-load/LKM CVE**. It is out of scope for the KernelSU v3.3.2 swap; it must be carried by the target kernel tree if applicable. UAPI 7 / ksud-LKM matching is still validated above.

## 4. Changes on `ksu-v3.3.2`

| Group | Files | Change |
| --- | --- | --- |
| Manager artifact | `README.md` | No APK vendored; requirement updated to official `KernelSU_v3.3.2_32767-release.apk` (`me.weishu.kernelsu`) + recorded SHA-256 |
| Kernel source / ksud | `app/src/main/jniLibs/arm64-v8a/libksud.so` | Replaced with upstream `ksud-aarch64-linux-android` v3.3.2 (UAPI 7, embedded `android14-6.1` LKM) |
| ksud caller | `app/src/main/cpp/timer.c` | `late-load --package-name` changed `com.rifsxd.ksunext` → `me.weishu.kernelsu` (2 sites); comments aligned to v3.3.2 CLI (`--kmi` auto-detect, no `--ephemeral`); KSU control comment updated to `version=32767 flags=0x5 uapi=7` |
| Build scripts | `.github/workflows/ci.yml`, `app/build.gradle.kts` | CI hash/string/package-name verification step before Gradle build; pinned ksud sha256 comment in Gradle |
| Version bumps | `app/build.gradle.kts` | `versionCode` 2 → 3, `versionName` 1.1 → 1.2 |
| Docs | `README.md`, `KERNELSU_UPGRADE.md` | Lineage/manager/UAPI updates, compatibility warning, provenance, rollback |

## 5. Compatibility gate — status

- Build gate: executed by GitHub Actions workflow `CI` (`.github/workflows/ci.yml`) on branch `ksu-v3.3.2` — `./gradlew assembleDebug` with NDK 27.2.12479018, SDK 34.
- Device context: ASKS v10.3 (20260911), ADP v3.6 (20260911), SMR Oct-2026 R1, SPL 2026-10-05, kernel 6.1.162-android14-11 (KMI `android14-6.1`), SM-S921N Exynos 2400. The post-October-2026 syscall/SELinux hooks in v3.3.2 (`execveat` `AT_EMPTY_PATH` guard, `ksyscall` wrappers, preinit `EMPTY_VMA_FLAGS`) do not collide with the v3.3.2 tag itself; device-level verification is still required.
- **Not yet passed / blocking for merge:** device smoke test (manager opens, kernel version reported, `su` works, one system module mounts/metamodule). Upstream 3.3.2 is a lineage switch from KernelSU-Next 3.4.2 (UAPI 5) and does not include the Samsung `ksud-next-generic-kdp` no-patch-text delta; the lkm-image bootstrap performs live text patching, which the previous README notes panics on Exynos 2400. Treat this branch as experimental until the smoke test passes on device.

## 6. Verification commands

```sh
# upstream asset hashes (already executed locally)
sha256sum upstream-assets/KernelSU_v3.3.2_32767-release.apk \
          upstream-assets/ksud-aarch64-linux-android \
          upstream-assets/lkm-aarch64-android14-6.1_kernelsu.ko

# bundled ksud hash + version/KMI/package markers
printf '%s  %s\n' \
  6f8bea8ebd31517fa78b0f49855d2eec1505d4bc9891fc1e565d760a3d12833c \
  app/src/main/jniLibs/arm64-v8a/libksud.so | sha256sum -c -
grep -aq '3.3.2 (uapi: 7)' app/src/main/jniLibs/arm64-v8a/libksud.so
grep -aq 'android14-6.1_kernelsu.ko' app/src/main/jniLibs/arm64-v8a/libksud.so

# fork callers pinned to the upstream manager package
grep -rn 'me.weishu.kernelsu' app/src/main/cpp/timer.c
! grep -rn 'com.rifsxd.ksunext' app/src/main/cpp app/src/main/java

# upstream tag provenance
git -C upstream-ksu rev-parse HEAD   # fdd2012b811825045f757d6dc502707558f140f7
git -C upstream-ksu describe --tags --exact-match HEAD   # v3.3.2
```

Device gate (manual, on SM-S921N): install `KernelSU_v3.3.2_32767-release.apk` (`me.weishu.kernelsu`), sideload the built debug APK, run Root now, then confirm `/proc/modules` contains `kernelsu`, manager shows kernel version, `su` grants root, one module mounts, and dmesg has no `Oops`/`BUG:`.

## 7. Rollback

```sh
# local backup taken before replacement:
#   backup/ksu-v3.3.2-rollback/libksud.so   (sha256 679504dd4e104dc1a296ed4ec795b5a5f3e808c2bd345a7ecfa201b40f1dca1d)

# git-level rollback of the branch
git checkout master
git branch -D ksu-v3.3.2
# or, on the branch:
git revert <upgrade-commit>
# or restore just the artifact from the base commit:
git checkout 8cb22cc9539b16695dd0e30553407236606d5e2a -- \
  app/src/main/jniLibs/arm64-v8a/libksud.so
sha256sum app/src/main/jniLibs/arm64-v8a/libksud.so   # expect 679504dd...
```

Device rollback: uninstall `me.weishu.kernelsu` v3.3.2, reinstall KernelSU-Next manager (`com.rifsxd.ksunext`), install the previously built SamTimer APK (versionCode 2 / 1.1). Root is per-boot; reboot clears the loaded LKM.

## 8. SHA-256 manifest of replaced binaries

```
6f8bea8ebd31517fa78b0f49855d2eec1505d4bc9891fc1e565d760a3d12833c  app/src/main/jniLibs/arm64-v8a/libksud.so   (new: ksud-aarch64-linux-android, v3.3.2)
679504dd4e104dc1a296ed4ec795b5a5f3e808c2bd345a7ecfa201b40f1dca1d  backup/ksu-v3.3.2-rollback/libksud.so       (old: KernelSU-Next 3.4.2, uapi 5)
6ec8cf9be90b88328e9298702b43be42c1d12f8843c34dddf8de6bee38115790  KernelSU_v3.3.2_32767-release.apk            (manager APK, verified, not committed)
47bca54a1312e160545e526aad6a76fe0f8e6748cc155cbdcae0344a22d4c10d  lkm-aarch64-android14-6.1_kernelsu.ko        (standalone LKM asset, verified, not committed)
```
