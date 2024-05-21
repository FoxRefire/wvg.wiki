# Requirement
* PC with Android Studio + Android SDK + Python 3 installed

# Guide
1. Create Android 13.0(Google APIs) AVD

    *Do not select Google play*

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

6. Run following commands on your terminal

    ```
    adb root
    adb push frida-server /data/local/tmp
    adb shell "chmod +x /data/local/tmp/frida-server"
    adb shell "/data/local/tmp/frida-server -D &"
    python keydive.py
    ```

    ![Screenshot_20240521_130858](https://github.com/FoxRefire/wvg/assets/155989196/af66c7b5-9b79-478d-ac23-f7a260426ae6)
