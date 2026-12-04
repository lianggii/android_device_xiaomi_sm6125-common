# SM6125 common device tree

Shared device configuration for Xiaomi ginkgo/willow devices. This tree is derived from the public LineageOS SM6125 device tree; existing upstream copyright and contribution history remain in place.

## LightningOS 1.1 ginkgo build integration

- The build selects FlopKernel-Series' public `floppy-unity` kernel source. The 4 Dec 2026 LightningOS outputs used commit `8c65533b9f9cbda79f8d35ff13832b0f08ed268b`.
- The exact project list and pinned kernel revision are recorded in the ginkgo device tree's `manifests/lightningos-ginkgo.xml`.
- The generated ginkgo DTB is stored as `prebuilt/dtb/ginkgo.dtb.gz`; the device-tree helper restores the uncompressed `ginkgo.dtb` required by the board config and verifies SHA-256 `c13b37372f6cb4e32b1b4f7b22deba695d34ea7a9ea0d1e27d2cc0cc2286a552`. This is a build input, not kernel source code.
- Lunaris Dolby effects are registered in the common audio effects configuration. The Dolby source remains [Meow-prjkt/android_hardware_dolby](https://github.com/Meow-prjkt/android_hardware_dolby), branch `lineage-23.2`, commit `153903a0706d38ac1e31d2cbfe487cfd56749391`.
- The camera HAL policy additions grant access to the graphics/LED sysfs labels used by this device integration. They do not establish that the XiaomiParts torch-strength slider works; the previous test showed the UI but no reliable brightness change.

## Attribution

The common tree retains its original LineageOS notices and contributor history. Dolby and Floppy remain independently maintained upstream projects. See the ginkgo device README for the full source and credit list.
