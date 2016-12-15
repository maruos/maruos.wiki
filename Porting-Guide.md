Interesting in porting Maru OS to a new device? This guide will help walk you through the basic flow.

**This is a work in progress!**

## First Steps

* Read the [[Developer-Guide]] to get familiar with the build process.
* Announce your desired port on @chevdroid's [device port thread](https://groups.google.com/forum/#!topic/maru-os-dev/YufKu3w2xkQ). Make sure to check if anyone else has already signed up for your device so you can share knowledge and work together. @chevdroid will add you to the list with your device so everyone knows who's working on what.
* Create a porting thread for your device where you can ask questions during the porting process and share knowledge. Here are some example threads:
  * [Nexus 7](https://groups.google.com/forum/#!topic/maru-os-dev/zdT_qHydRXA)
  * [LG G4 (H815)](https://groups.google.com/forum/#!topic/maru-os-dev/-K_lysxngD4%5B126-150%5D)
  * [Nexus 6P](https://groups.google.com/forum/#!topic/maru-os-dev/3KxiW2ZVlQU)
  * [Xperia Z3 Compact](https://groups.google.com/forum/#!topic/maru-os-dev/tjJvMHP-_OI)

## Known Porting Issues

### Container login failures

Kernels before 3.15, especially 3.10, cause PAM errors that prevent user authentication in secondary namespaces--even with correct credentials! This is known to affect the Nexus 5X and Nexus 6P. Note that this *does not* affect the 3.4 kernel for the Nexus 5 or Nexus 7.

**Fix**: apply this backported 3.15 kernel patch https://github.com/maruos/android_kernel_msm/commit/86406af61755852d74d23b051d4327565528a506

Related threads:
* https://groups.google.com/d/msg/maru-os-dev/-K_lysxngD4/1qtkeMgYCwAJ
* https://groups.google.com/d/msg/maru-os-dev/3KxiW2ZVlQU/8X7fyd5HBgAJ

More info:
* https://github.com/docker/docker/issues/5899
* https://github.com/sequenceiq/docker-pam

### Issues building platform_external_lxc on arm64

master fails to build on arm64 devices.

**Workaround**: use branch [arm64-workaround](https://github.com/maruos/platform_external_lxc/tree/arm64-workaround) and do an explicit `mmma external/lxc && make snod` to build

Related threads:
* https://groups.google.com/d/msg/maru-os-dev/3KxiW2ZVlQU/8Am-1wmoBQAJ

### No desktop output on HDMI screen with arm64 devices (https://github.com/maruos/blueprints/issues/5)

If porting to an arm64 device and you are using the prebuilt armhf desktop container image, note that mclient (graphics bridge for the desktop) will crash. This is because mclient is only packaged as an armhf 32-bit binary and it has issues dealing with a 64-bit mflinger.

**Fix**: Please build an arm64 desktop container with the master branch of https://github.com/maruos/blueprints and use that for your builds:

    $ ./build.sh -n jessie -- -a arm64

Related threads:
* https://groups.google.com/d/msg/maru-os-dev/-K_lysxngD4/FERf_ZGjCwAJ