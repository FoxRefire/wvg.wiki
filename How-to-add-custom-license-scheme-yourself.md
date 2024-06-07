# Requirements

* Basic level of network skill

* Basic level of Python skill (Especially about Pywidevine)

# Guide

**1\.** 

Check the contents of the request/response to the license server

**2\.**

Create a python scheme file according to the reference described below.

Scheme files are located in python/schemes.

The scheme file should only describe the part that handles the license acquisition and will eventually be concatenated and executed as pre.py+SCHEME.py+after.py.

**3\.**

Edit popup.html to allow the added scheme file to run.

**4\.**

Edit the Config files as needed.

See [Config files](https://github.com/FoxRefire/wvg/wiki/Config-files) for more informations

**5\.**

After you've created new license scheme, consider opening PR to improve this project!

See [Contribution](https://github.com/FoxRefire/wvg/wiki/Contribution) for more informations

# References of scheme file

[*licUrl*](https://github.com/FoxRefire/wvg/blob/next/popup.js#L17): License URL as String

[*licHeaders*](https://github.com/FoxRefire/wvg/blob/next/popup.js#L18): Headers as JSON string, you can use it directly in scheme as object as it [automatically converted into JSON object in pre.py](https://github.com/FoxRefire/wvg/blob/next/python/pre.py#L90)

[*licBody*](https://github.com/FoxRefire/wvg/blob/next/popup.js#L19): Request payloads of License server as Base64 String. Use loadBody() API to able to load it in scheme.

[*corsFetch()*](https://github.com/FoxRefire/wvg/blob/next/python/pre.py#L47): Use this method instead of pyfetch if the license server requires that the Origin header be set to the original domain. 

[*loadBody()*](https://github.com/FoxRefire/wvg/blob/next/python/pre.py#L67): Loads Base64 encoded requestBody into scheme

[*challenge*](https://github.com/FoxRefire/wvg/blob/next/python/pre.py#L88): License challenge as bytes

[*licence*](https://github.com/FoxRefire/wvg/blob/next/python/after.py#L3): Set the acquired license into this variable and it will be automatically parsed by pywidevine.