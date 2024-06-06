* ### I got `n0suchd3v1c3f113:r3adth3fuck1ngma2ua1`

  This error occurs due to you are stupid

  See [Pre-setup](https://github.com/FoxRefire/wvg/wiki/Getting-started#pre-setup) and [How to dump CDM key pair](https://github.com/FoxRefire/wvg/wiki/How-to-dump-CDM-key-pair) for more informations.

* ### I got `sch3m3n0t6upp0rt:y0ucanr3qu3st0rsu6mit`

  This error is basically due to the fact that the extension does not support the license scheme of the license server.

  This document also includes instructions on how to create your own scheme file and how to request one.

  See [How to add custom license scheme yourself](https://github.com/FoxRefire/wvg/wiki/How-to-add-custom-license-scheme-yourself) and [How to request custom license scheme](https://github.com/FoxRefire/wvg/wiki/How-to-request-custom-license-scheme) for more informations

  This error may also occur due to the following reasons:

  * Wrong license URL selected
  * License server requires one time token --> [Add License Blocking rule](https://github.com/FoxRefire/wvg/wiki/Config-files#license-block-rules)
  * Scheme file broken --> [Bug report](https://github.com/FoxRefire/wvg/wiki/How-to-bug-report)
 
* ### Cursor rotates forever and never ends

  This can occur for a variety of reasons.

  Please read this documentation carefully and open a bug report if it is not obviously your own fault.

  See [How to bug report](https://github.com/FoxRefire/wvg/wiki/How-to-bug-report) for more informations

* ### How to get Android L3 CDM?

  See [How to dump CDM key pair](https://github.com/FoxRefire/wvg/wiki/How-to-dump-CDM-key-pair)

* ### How can I decrypt content using key obtained from this extension

  Do not decrypt content, it violates law.

* ### Why dev didn't reuse ChromeCDM extension's code?

  It was much easier to create the code from scratch than to decipher this shitty verbose and obfuscated bullshit.

* ### VdoCipher and Amazon not working

  Use CDM dumped from physical device.

* ### I want the license URL to be automatically selected

  Edit `selectRules.conf`

  See [Config files](https://github.com/FoxRefire/wvg/wiki/Config-files#auto-select-rules) for more informations

* ### License server requires One time token

  Edit `blockRules.conf`

  See [Config files](https://github.com/FoxRefire/wvg/wiki/Config-files#license-block-rules) for more informations

* ### Is it safe to use a remote CDM operated by a third party?

  Yes! Remote CDM only handles CDM processes such as challenge, key generation, etc. Requests to the license server are made from the client side.

  Therefore, there is no concern that server operator illegally obtain sensitive information by MITM attack.

  However, the server operator can obtain metadata such as the user's IP address, Useragent. Also please note that unofficial versions may use non-secure methods

* ### I am using an old script that is incompatible with Pywidevine. Does this extension cause dependency conflicts?

  No, this extension will not cause compatibility issues because Pyodide will run Python inside the browser sandbox.

* ### Why dev NOT going to implement a feature to assist with decryption and downloading?

  To avoid legal risk. Do not decrypt content using keys obtained from this extension if you don't have right.