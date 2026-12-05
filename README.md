# TWRP Device Tree for oplus ossi

This tree was generated from a stock Android 14
Unisoc `vendor_boot` image. Build it with the `twrp-14.1`
source branch and lunch target `twrp_ossi-ap2a-eng`.

The stock DTB, first-stage fstab, kernel modules, recovery fstab, and ueventd
configuration are retained under `recovery/root` and copied to `vendor_ramdisk`.
The generated image is `vendor_boot.img`; keep the stock `boot.img` in place.