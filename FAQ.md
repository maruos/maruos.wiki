#### Is Maru an app or does it replace my current Android OS?

Maru is firmware for your device, so yes, it will replace your existing Android OS. It’s a bit more complicated to install than an app. Your device will need to factory reset so please back-up any personal data beforehand!

#### Which devices are officially supported?

Only the Nexus 5 at the moment. Both D820 and D821 models with 16GB or 32GB storage are supported.

#### Do you plan to support any other devices?

Yeah! Nexus devices will be given first priority. Non-Nexus devices will be primarily community-driven ports off of the open source project.

Keep in mind that Maru currently requires hardware HDMI support via either [SlimPort](http://us.slimportconnect.com/slimport-supported-devices/) or [MHL](http://www.mhltech.org/devices.aspx) for displaying the desktop, so devices that do not support these standards will have to wait until Maru offers a workaround.

#### Which cable should I use to connect my Nexus 5 to an HDMI screen?

We officially support the [Cable Matters Micro USB SlimPort to HDMI 6 Foot Cable](http://www.amazon.com/gp/product/B00HFYLR4M/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B00HFYLR4M&linkCode=as2&tag=mo01cd-20&linkId=ABZV5LCAP2VW42KC)*. It’s important that the cable offers a dongle for charging your device simultaneously since desktop workloads are more taxing on your device’s battery.

#### Can I charge my device while plugged in to a monitor?

Yes! We highly encourage you to keep your device charged when using Maru Desktop as your battery usage will increase. Make sure you use a Slimport cable with a USB charging dongle. We officially support the [Cable Matters Micro USB SlimPort to HDMI 6 Foot Cable](http://www.amazon.com/gp/product/B00HFYLR4M/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B00HFYLR4M&linkCode=as2&tag=mo01cd-20&linkId=ABZV5LCAP2VW42KC)*.

#### How do I prevent my HDMI display from blanking every time my device sleeps?

Make sure that your device is connected to power so that it enters Daydream mode when your screen times out--this will keep your HDMI display powered on while the device displays a clock screensaver. See [[above|FAQ#can-i-charge-my-device-while-plugged-in-to-a-monitor]].

#### Which bluetooth keyboard/mouse should I use with Maru?

Any Android-compatible bluetooth keyboard or mouse should work with Maru, but you can find a list of our officially supported accessories [here](http://maruos.com/#/hardware). You can also find an unofficial list of accessories that have been tested by users [here](https://groups.google.com/forum/#!topic/maru-os/KucsM6gVUL4).

#### My cursor seems to be lagging on Maru Desktop?

The very first time you pair up a bluetooth mouse you may see the cursor start to lag. Just toggle Bluetooth off and on again in your device's Settings app to restore smooth cursor movement (you only have to do this the very first time you pair a new mouse). This issue appears to plague most Nexus devices. 

#### Which apps are included in Maru OS out of the box?

The following Android apps are included for a minimal smartphone environment: Browser, Calculator, Calendar, Camera, Clock, Contacts, Downloads, Email, Gallery, Music, Phone, Messaging, Settings. You can install the Play Store to add more apps as needed.

The desktop ships with essential productivity tools like LibreOffice (sheets, docs, presentation), Terminal, Iceweasel (based on Firefox), and more. You can use `apt-get` on the desktop to install more apps.

Please note that the set of default apps may change for new versions of Maru OS.

#### How much extra space will Maru use on my device relative to standard Android?

Maru uses about 2GB more space than stock AOSP out of the box. However, this number is likely smaller if measured relative to your device's factory image (typically filled with pre-installed apps) since Maru ships only the bare minimum set of Android apps.

#### I encrypted my device and now Maru Desktop fails to start! What's going on?

There is a known issue ([#17](https://github.com/maruos/maruos/issues/17)) with starting up Maru Desktop while encryption is enabled. Please disable encryption if you would like to still use desktop mode until this is fixed.

#### What is Maru Desktop based on?

Debian 8 Jessie and Xfce.

#### What is the default sudo password in Maru Desktop?

maru

#### Is Maru open source?

Yes! Maru has been open-sourced under The Maru OS Project. If you're interested in poking around, check out the [[Developer Guide]].

#### The outer edges of Maru Desktop do not show up on my TV...how can I fix it?

For historical reasons, TVs frequently use something called overscan that can cause the outer edge of a video source to appear cut-off. Try changing your TV's overscan settings until you see the entire desktop UI.

#### How can I get access to the Play store on Maru OS?

Maru OS does not include the Play store out of the box. If you would like to restore access to the Play store, please see [this forum guide](https://groups.google.com/d/msg/maru-os/S8PUEqqK10M/NMI9LFUyAQAJ).

#### How can I verify that my Maru OS image hasn't been corrupted or tampered with?

Please use [my PGP public key](https://gist.github.com/pdsouza/27dae49b3cbb03179ca24a6e05bfd66e) to verify the checksums `asc` file included with the release and compare the hashes with your download.

---
\**These are Amazon affiliate links. If you would like to support The Maru OS Project, please use them when purchasing accessories.*