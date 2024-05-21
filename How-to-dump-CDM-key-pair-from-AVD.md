# Requirement
* PC with Android Studio + Android SDK + Python 3 installed

# Guide
1. Create Android 13.0(Google APIs) AVD

    *Do not select Google play*

    ![Screenshot_20240521_050024](https://github.com/FoxRefire/wvg/assets/155989196/5470412a-1088-4bda-bf15-20779bccf7c3)

    ![Screenshot_20240521_050043](https://github.com/FoxRefire/wvg/assets/155989196/ce77bb4c-c157-4649-8cdc-cd26c6bfcb89)

    ![Screenshot_20240521_061941](https://github.com/FoxRefire/wvg/assets/155989196/06e0caa1-6ccf-4139-bdaf-6db342b2617f)

    ![Screenshot_20240521_064649](https://github.com/FoxRefire/wvg/assets/155989196/ed6f695b-bd4f-4484-a4b0-03bc24f8bc3f)

    ![Screenshot_20240521_064739](https://github.com/FoxRefire/wvg/assets/155989196/c5b17608-fd50-4805-af31-49b2284a08ee)

    ![Screenshot_20240521_133537](https://github.com/FoxRefire/wvg/assets/155989196/c0f83eff-7ce1-4d0e-b083-761767afd31d)

2. Download latest frida server

    [Frida](https://github.com/frida/frida/releases)

    There are many links, but select "frida-server-xx.x.x-android-x86_64.xz".
    
    ![Screenshot_20240521_123105](https://github.com/FoxRefire/wvg/assets/155989196/8a30be9a-d977-4555-95e7-02c0e7a3f74b)

3. Extract frida-server's archive

    ![Screenshot_20240521_123748](https://github.com/FoxRefire/wvg/assets/155989196/0357cda0-b406-45fd-9cf1-ea769c4ecb1e)

4. Rename the file "frida-server-xx.x.x-android-x86_64" to "frida-server".

    ![Screenshot_20240521_124308](https://github.com/FoxRefire/wvg/assets/155989196/f04c31f2-b6dc-4de2-8e11-f2e3ea6862a4)

5. Download or clone Keydive onto your PC.

    [Keydive](https://github.com/hyugogirubato/KeyDive/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc)

6. Open AVD

    ![Screenshot_20240521_133824](https://github.com/FoxRefire/wvg/assets/155989196/926c7b63-929d-4495-865c-026bd9fbd4f6)


7. Run following commands on your terminal

    ```
    adb root
    adb push frida-server /data/local/tmp
    adb shell "chmod +x /data/local/tmp/frida-server"
    adb shell "/data/local/tmp/frida-server -D &"
    python keydive.py
    ```

    ![Screenshot_20240521_130858](https://github.com/FoxRefire/wvg/assets/155989196/af66c7b5-9b79-478d-ac23-f7a260426ae6)

8. Play any Widevine-protected video on AVD
    * [Bitmovin Demo](https://bitmovin.com/demos/drm)
    * [Dash.js Demo](https://reference.dashif.org/dash.js/latest/samples/drm/widevine.html)

   *) It does not matter even if Chrome is black outed at this time. CDM will be dumped when either URL is typed in the URL bar.
9. At device/xxxxxx/private_keys/xxxxxx/xxxxxxx directory, you will find dumped CDM key pair.

    ![Screenshot_20240521_132047](https://github.com/FoxRefire/wvg/assets/155989196/240ed2bd-4f13-4147-91b5-66c3ccca2b0e)
