# Linux 7.3.0 for Google Pixel 1 (`sailfish`)

Mainline `android-mainline` (**Linux 7.3.0**) kernel bring-up for the original Google Pixel (`sailfish`, Snapdragon 821 / MSM8996 Pro, Adreno 530), running Android 17 QPR3 (`DP11.261016.003`, `api: 37/37.2`) and targeting Android 18 GSIs.

This tree ports every hardware driver, fix, and tuning patch from [sailfish-linux-6.18](https://github.com/SavoryBanana/sailfish-linux-6.18) onto `android-mainline` (`7.3.0`).

## Working Hardware

- **Display:** Samsung EA8064TG 1080p AMOLED (`mdp5` + hardware DRM VBLANK VSYNC, 300 MHz `max_clk` clamp)
- **GPU:** Adreno 530 (`a5xx` Freedreno/Turnip, 510 MHz OPP, runtime PM kept active for TZ stability, tuned devfreq)
- **Video (`qcom-venus`):** Hardware decode (`/dev/video6`) and H.264 encode (`/dev/video7`) with zero-copy Codec2 AIDL V3 HAL
- **Cameras (`camss`):** Rear Sony IMX378 + LC898212XD VCM autofocus and front IMX179 (`/dev/video0`–`video5`)
- **Audio:** WCD9335 + TFA9891 speaker amp (`apq8096` sound card), mic, BT A2DP, and Q6Voice cellular call audio
- **Touch:** Synaptics S3708AR (`rmi4_f12` `data1`-only read for smooth 60 Hz fling/scrolling)
- **Connectivity:** Wi-Fi, Bluetooth, IPA v2.5 (`ipa_v2`) cellular modem data, GNSS, NFC (PN551)
- **Biometrics & Security:** FPC1020 fingerprint, TrustZone `/dev/qseecom` compat shim, hardware Gatekeeper
- **Power & Peripherals:** PMI8994 SPMI charging (`qcom_smbb`), haptics (`qcom-spmi-haptics`), camera flash/torch (`leds-qcom-pmi8994-flash`), thermals, USB gadget ADB

## Key `7.3.0`-Specific Fixes

- **Android 17 QPR3 BPF compatibility:**
  - `kernel/bpf/btf.c`: fallback program context type lookup for builds without `CONFIG_DEBUG_INFO_BTF`.
  - `kernel/sys.c`: reports `6.12.75-sailfish-7.3-bpfcompat` only when `comm == "netbpfload"` to bridge the `api=3722` version-matrix gap in `netd@funcs.o` (`uname -r` and `/proc/version` still report `7.3.0`). Can be dropped once on Android 18 (`api >= 3800`).
  - `CONFIG_BPF_EVENTS=y` and `CONFIG_IKCONFIG_PROC=y` enabled (required by `libmeminfo.so` `gpuMem.bpf` and `android_os_Debug_isVmapStack`).
- **qcom-venus 36-bit DMA fallback:** falls back to `DMA_BIT_MASK(36)` in `venus/core.c` when `dma_set_mask_and_coherent()` rejects the default mask with `-EIO` under `iommu.passthrough=1`.
- **SMMU domain overrides:** wires `msm8996_smmu_impl` onto `msm8996-smmu-v2` so display gets identity mapping while `venus` and `camss` keep `IOMMU_DOMAIN_DMA`.
- **ARMv8.0 Kryo tuning:** built with `KCFLAGS="-mtune=kryo"`, `ARM64_VA_BITS_39=y`, `LTO_CLANG_THIN=y`, `CPU_IDLE_GOV_TEO=y`, `LRU_GEN_ENABLED=y`, and `ARM64_MTE`/`ARM64_LSUI` disabled to fit comfortably under the 32 MiB `boot` partition limit (`33,521,664` bytes with `initramfs`).

## Build

```bash
make ARCH=arm64 LLVM=1 sailfish_defconfig
make ARCH=arm64 LLVM=1 KCFLAGS="-mtune=kryo" -j$(nproc) Image
```

Append the compiled DTB (`arch/arm64/boot/dts/qcom/msm8996pro-google-sailfish.dtb`) and pack with `tools/sailfish/mkbootimg.py`:

```bash
python3 tools/sailfish/mkbootimg.py \
  --kernel out/Image-dtb-7.3 \
  --ramdisk out/initramfs.cpio.gz \
  --base 0x80000000 \
  --kernel_offset 0x00080000 \
  --ramdisk_offset 0x02800000 \
  --tags_offset 0x02600000 \
  --pagesize 4096 \
  --cmdline "console=ramoops0 androidboot.hardware=sailfish androidboot.debuggable=1 androidboot.selinux=permissive androidboot.veritymode=disabled root=/dev/ram0 rw rdinit=/init init=/init clk_ignore_unused pd_ignore_unused firmware_class.path=/tools/firmware iommu.passthrough=1 audit=0 kpti=off drm_kms_helper.poll=0" \
  -o out/boot-7.3.img
```

Test-boot safely before flashing:

```bash
adb -d reboot bootloader
fastboot boot out/boot-7.3.img
```
