# SM6125 common device tree

Shared device configuration for Xiaomi ginkgo/willow devices. This tree is derived from the public LineageOS SM6125 device tree; existing upstream copyright and contribution history remain in place.

## Android 17 ginkgo and willow integration

- The current source selects [lianggii/flop_trinket-mi_kernel](https://github.com/lianggii/flop_trinket-mi_kernel/tree/ginkgo-android17), based on Floppy commit `8c65533b9f9cbda79f8d35ff13832b0f08ed268b`. Local kernel changes are published in commit `966f5ab`; torch strength is still unverified on-device.
- The current project list is recorded in the ginkgo device tree's `manifests/lightningos-ginkgo.xml` and `manifests/mistos-ginkgo.xml`.
- The generated ginkgo DTB is stored as `prebuilt/dtb/ginkgo.dtb.gz`; the device-tree helper restores the uncompressed `ginkgo.dtb` required by the board config and verifies SHA-256 `c13b37372f6cb4e32b1b4f7b22deba695d34ea7a9ea0d1e27d2cc0cc2286a552`. This is a build input, not kernel source code.
- Lunaris Dolby effects are registered in the common audio effects configuration. The packaging adjustment is in [lianggii/android_hardware_dolby](https://github.com/lianggii/android_hardware_dolby/tree/lianggii-build-fix), commit `94ade92`, based on Meow-prjkt branch `lineage-23.2` at `153903a0706d38ac1e31d2cbfe487cfd56749391`.
- The camera HAL policy additions grant access to the graphics/LED sysfs labels used by this device integration. They do not establish that the XiaomiParts torch-strength slider works; the previous test showed the UI but no reliable brightness change.

## Attribution

The common tree retains its original LineageOS notices and contributor history. Dolby and Floppy remain independently maintained upstream projects; the lianggii forks preserve their upstream history and identify the local commits. See the ginkgo device README for the full source and credit list.
