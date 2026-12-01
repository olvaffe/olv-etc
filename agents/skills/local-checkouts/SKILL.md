---
name: local-checkouts
description: >-
  Navigates local source checkouts and reference specs when present on this machine:
  Android platform & Kleaf kernels (~/android: Android Desktop boards, HALs, runtime firmware services);
  ChromiumOS/ChromeOS (CrOS) & AP/EC/GSC firmware (~/chromiumos: Ti50-NT, gsc-utils, hdctools/servo, Zephyr EC, coreboot, depthcharge, vboot, avb, TF-A, Portage overlays/ebuilds/eclasses);
  upstream Linux kernel (~/projects/linux: DRM panthor/msm/xe/i915/amdgpu/mediatek/rockchip, mm/shmem, dma-buf, IOMMU, arm64 DTs);
  upstream Mesa 3D (~/projects/mesa: Vulkan runtime, WSI, SPIR-V/NIR, PanVK, Turnip, ANV, RADV, Gallium/EGL/GL);
  Khronos Vulkan spec & vk.xml (~/projects/Vulkan-Docs: VUIDs, pNext, extensions, formats, sync, SPIR-V);
  use whenever working on, cross-referencing, looking up symbols, hardware behavior, or spec rules, or resolving a test device / DUT or board/variant codename in these local trees.
---

# Local Checkouts & Reference Specs

Read **only** the `references/<name>.md` file(s) needed for the current task (located alongside this `SKILL.md`), and only when the corresponding local path is present on this machine.

## Global Guardrails

- **Check availability first (if present):** The entire `local-checkouts` directory is symlinked on every machine, so all `references/*.md` files exist even when a local tree does not (e.g., `~/android` or `~/chromiumos`). Verify a path exists before using it; if absent, skip that reference rather than failing or requesting `/permissions`.
- **Cross-project read-only:** When launched from another workspace, treat external checkouts strictly as **read-only** unless explicitly asked to modify them (`~/projects/Vulkan-Docs` is always read-only). For single git repos (`~/projects/linux`, `~/projects/mesa`), run `git -C <path> status -sb` first to see the active branch or local WIP changes.
- **Repo-local AI customizations:** Before editing, committing, or drafting review comments in a checkout, check and obey its repo-local `AGENTS.md` / `GEMINI.md` and `.agents/` instructions (auto-discovery runs on file reads/edits, not on shell-only commands).
- **Expand `~` & access permissions:** Always expand `~` to the user's literal home directory when calling `read_file`. If reading an existing local tree from another workspace prompts or is blocked, ask the user to grant `read_file(<expanded_path>)` in `/permissions`.
- **Scoped searches only:** Never scan build, output, or prebuilt directories (`out/`, `out-*/`, `bazel-*`, `prebuilts/`, `chroot/`, or uppercase Kbuild `O=<DIR>` dirs). Always scope `git -C <repo_or_subrepo> grep -n '<pattern>' -- <subpaths>`.
- **Private-repo hygiene:** Never copy code or configs from internal/private repos (e.g., ChromiumOS `internal_full.xml`) into public upstream repositories.

## Checkout Index

| Reference | Local Path (if present) | Scope |
| :--- | :--- | :--- |
| [android.md](./references/android.md) | `~/android/{main,android*}` | Android platform, Desktop boards, graphics/display HALs, runtime firmware services, Kleaf kernels |
| [chromeos.md](./references/chromeos.md) | `~/chromiumos` | Ti50-NT GSC, `gsc-utils`, `hdctools`/servo, Zephyr EC, `coreboot`, `depthcharge`, `vboot`, `avb`, TF-A, Portage ebuilds/eclasses, CrOS Mesa/minigbm/crosvm |
| [linux.md](./references/linux.md) | `~/projects/linux` | Upstream Linux DRM (`panthor` >>> `msm` > `xe`/`i915` > `amdgpu`/`mediatek`/`rockchip`), `mm/shmem`, `dma-buf`, IOMMU, arm64 DTs |
| [mesa.md](./references/mesa.md) | `~/projects/mesa` | Upstream Mesa 3D Vulkan (`vk_*` runtime, WSI, SPIR-V/NIR, PanVK, Turnip, ANV, RADV) and Gallium/EGL/OpenGL |
| [vulkan.md](./references/vulkan.md) | `~/projects/Vulkan-Docs` | Khronos Vulkan spec & `xml/vk.xml` (semantics, `pNext` chains, VUIDs, extensions, features, limits, formats, sync, SPIR-V) |

## Common Cross-Stack Pairings

- **Typical test device / DUT stacks** (confirm which stack applies rather than assuming a CrOS kernel or CrOS firmware):
  - **CrOS fw + upstream kernel**: `chromeos.md` (AP/EC/GSC fw) + `linux.md`.
  - **CrOS fw + Android kernel**: `chromeos.md` (AP/EC/GSC fw) + `android.md` (plus `linux.md` for upstream comparison).
  - **Non-CrOS fw + upstream kernel**: `linux.md` (do not assume `chromeos.md` firmware).
  - **CrOS fw + CrOS kernel** (rare): `chromeos.md` only when ChromeOS OS/kernel is explicitly targeted.
- **Arm Mali (`panthor` / PanVK) stack:** `vulkan.md` + `mesa.md` + `linux.md`.
- **Qualcomm Adreno (`msm` / Turnip) stack:** `vulkan.md` + `mesa.md` + `linux.md`.
- **Intel (`xe`/`i915` / ANV) & AMD (`amdgpu` / RADV) stacks:** `vulkan.md` + `mesa.md` + `linux.md`.
- **Downstream vs. upstream kernels:** Use `linux.md` for mainline; use `android.md` (`~/android/android*`) or `chromeos.md` (`~/chromiumos/src/third_party/kernel/`) for downstream vendor/backport trees.

## Resolving an Unknown Device / Board Codename

Test devices may be named by either a **reference board / program** (`<program>`) or a **follower / variant** (`<board>`). When given an unfamiliar device codename `<name>`, resolve `<name>` → `<program>` and SoC across whichever local trees are present before guessing the hardware stack (check CrOS/Android first and prefer whole-word matches to avoid substring collisions with unrelated upstream boards):

- **CrOS firmware (`~/chromiumos`):**
  - `git -C ~/chromiumos/src/third_party/coreboot grep -ilw '<name>' -- 'src/mainboard/google/**/Kconfig.name'` → `src/mainboard/google/<program>/`
  - `git -C ~/chromiumos/src/platform/depthcharge ls-files '*<name>*'` → `src/board/<program>/<name>.c`
  - `git -C ~/chromiumos/src/platform/ec ls-files '*<name>*'` → `zephyr/program/<program>/<name>/`
- **Android (`~/android/main`):** Check `device/google/desktop/<name>/BoardConfig.mk` and follow its included parent `<ref_board>/BoardConfig.mk` (see `android.md`).
- **Upstream Linux (`~/projects/linux`):** `git -C ~/projects/linux ls-files 'arch/arm64/boot/dts/*/*<name>*'`.

Matching inside `~/chromiumos` only identifies the board/firmware family—still apply the test-device stack rules above rather than assuming a CrOS kernel.
