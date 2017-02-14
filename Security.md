## Android Security Patches

### Background

Android receives security patches on a monthly basis. These patches are summarized in a [monthly security bulletin](https://source.android.com/security/bulletin/index.html) and released via either AOSP patches for open-source components, or binary updates for closed-source components.

There are mainly three kinds of security updates from Android:

0. Platform patches
0. Kernel patches
0. Blob updates

### Policy

Maru OS pulls these security patches from upstream according to the following policy:

**For devices that still receive official security updates**, Maru OS will merge in all security updates.

**For devices that have had their official security update periods expire**, Maru OS will still merge in the latest platform patches as usual, provided they have been made available upstream for branches that still support the device. Trivial kernel patches may still be updated, but cannot be guaranteed due to potential backporting issues. And of course, closed-source blobs cannot be updated unless the vendor makes them available...which is almost certainly not the case for devices out of their support period.

Here's a summary table:

| Device | Last Official Security Update | Receives platform patches? | Receives kernel patches? | Receives blob updates? |
| --- | --- | --- | --- | --- |
| Nexus 7 (2013) | [August 5, 2016](https://android.googlesource.com/platform/build/+/android-6.0.1_r59/core/version_defaults.mk#106) | YES | NO* | NO |
| Nexus 5 | [October 5, 2016](https://android.googlesource.com/platform/build/+/android-6.0.1_r77/core/version_defaults.mk#108) | YES | NO* | NO |

\* Possibly for trivial patches that can be easily backported, but no guarantees.

### Checking your device's patch level

To check your device's patch level, go to `Settings > About phone > Android security patch level`. 

Please keep in mind that the patch string must be evaluated in terms of the device policy above. That is, if your Nexus 5 shows "January 5, 2017" as the patch level, be aware that it is *not* guaranteed to have kernel patches or blob updates past it's last upstream security update on October 5, 2016. Another way of saying this is, Nexus 5 has all platform security patches up through January 5, 2017, but only has kernel and blob patches up through October 5, 2016.

## References

* [Nexus Support Schedule](https://support.google.com/pixelphone/answer/4457705#pixel_phones&nexus_devices)