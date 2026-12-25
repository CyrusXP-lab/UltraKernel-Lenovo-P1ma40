# 🚀 Ultra-Optimized 3.18.100 Kernel for Lenovo Vibe P1m (`P1ma40` / `P1m`)

[![Device](https://shields.io)]()
[![SoC](https://shields.io)]()
[![Kernel](https://shields.io)]()
[![Flash](https://shields.io)]()

The most stable, upstreamed, and universal custom kernel zip for the **Lenovo Vibe P1m (`P1ma40` / `p1m`)**. Built on the **Linux 3.18.100** upstreamed source (far ahead of the laggy stock `3.18.19` kernel), packaged with a universal `magiskboot` ramdisk-preserving installer.

---

## ✨ Why This is the Best Kernel for Lenovo P1ma40
- **Upstreamed Linux `3.18.100` Base:** Massive improvements in memory management, scheduler responsiveness, and thermal stability over stock `3.18.19`.
- **Universal ROM Compatibility:** Works seamlessly across `3.18.x` Custom ROMs (LineageOS, Resurrection Remix, AOSP, DotOS, etc.) without replacing the ROM's native ramdisk.
- **100% Magisk & Root Safe:** Unpacks and repacks your existing `boot.img` on the fly using `magiskboot`, keeping Magisk root intact.
- **Zero Partition Errors:** Directly targets the MT6735P boot block (`/dev/block/platform/mtk-msdc.0/11230000.msdc0/by-name/boot`) so it flashes cleanly in any TWRP / PitchBlack recovery.

---

## 📥 Download
Download the latest flashable zip from the **[Releases](../../releases)** section or directly from the repository files:
- **`UltraKernel-3.18.100-Lenovo-P1ma40-Universal.zip`**

---

## 🛠️ How to Flash (TWRP / Custom Recovery)
1. Download **`UltraKernel-3.18.100-Lenovo-P1ma40-Universal.zip`** to your phone.
2. Reboot into **TWRP / Custom Recovery**.
3. Go to **Backup** and take a quick backup of your **`Boot`** partition (recommended).
4. Go to **Install**, select **`UltraKernel-3.18.100-Lenovo-P1ma40-Universal.zip`**, and swipe to flash.
5. Tap **Reboot System**.

---

## 🙏 Credits & Acknowledgments
- **TheRangingBeast** — For the `3.18.100` upstreamed kernel source for MT6735P / P1ma40.
- **topjohnwu** — For `magiskboot` binary used in the universal flasher.
- **osm0sis** — For AnyKernel3 concepts and tools.

## 💬 Support & Discussion
- **XDA Forums Thread:** [Lenovo Vibe P1m UltraKernel Thread](https://xdaforums.com/t/kernel-3-18-100-p1ma40-universal-ultra-optimized-kernel-for-lenovo-vibe-p1m.4814687/)

## 💬 Support & Discussion
- **XDA Thread:** [UltraKernel Thread](https://xdaforums.com/t/kernel-3-18-100-p1ma40-universal-ultra-optimized-kernel-for-lenovo-vibe-p1m.4814687/)
