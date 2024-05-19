# Requirements
* Rooted android device by Magisk or KernelSU _(If you don't know how to Root your phone, refer to the [XDA Forum](https://xdaforums.com/), etc.)_
* PC with Android SDK and Python 3 installed

# Guide
1. Download the following two Magisk modules on your phone
    * [MagiskFrida](https://github.com/ViRb3/magisk-frida/releases)
    * [liboemcryptodisabler](https://github.com/hzy132/liboemcryptodisabler/releases)

2. Open Magisk/KernelSU app and install these modules

    ![1000001658](https://github.com/FoxRefire/wvg/assets/155989196/b168ed08-55d5-497b-ba34-3033ceee0ebd)

3. Reboot your device

4. Download or clone Keydive onto your PC.
    * [Keydive](https://github.com/hyugogirubato/KeyDive/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc)

5. Run this command on your terminal
    ```
    python keydive.py
    ```
    ![Screenshot_20240520_025042](https://github.com/FoxRefire/wvg/assets/155989196/ac4df055-42bd-485f-b07d-248eb0d56bf1)

6. Play any Widevine-protected video on your phone
    * [Bitmovin Demo](https://bitmovin.com/demos/drm)
    * [Dash.js Demo](https://reference.dashif.org/dash.js/latest/samples/drm/widevine.html)

7. At device/xxxxxx/private_keys/xxxxxx/xxxxxxx directory, you will find dumped CDM key pair.

    ![Screenshot_20240520_025715](https://github.com/FoxRefire/wvg/assets/155989196/fd635de4-4984-4e52-a374-ef3f87fb3425)