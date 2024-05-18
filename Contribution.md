# Before contributions
Thank you for considering contributing to this project.

First, please read this documentation to understand overview of Widevine and this extension's concept.

Please submit a PR or submit the diff in Issues/VH.

# What kind of contributions can I made?

## Submit Schemes
If you find a website where this extension does not work, you can contribute to this project by submitting a scheme.

Some websites do not send or receive challenge or license raw data directly, but instead encode it in Base64 or append JSON data, so the general Widevine scheme cannot retrieve the keys properly.

See [How to add custom license scheme yourself](https://github.com/FoxRefire/wvg/wiki/How-to-add-custom-license-scheme-yourself) for more informations

## Submit configs

The extension employs a mechanism that allows easy and non-redundant management of conditions for automatically selecting appropriate license URLs/schemes and dealing with websites that use one-time tokens, by describing them in config files.

See [Config files](https://github.com/FoxRefire/wvg/wiki/Config-files) for more informations

## Improve UI

Add CSS to the extension to improve the form design.

I am a programmer, not a designer, so I would prefer something that requires as little CSS changes as possible when the interface is changed.

## Provide extended support for legacy versions

The legacy version is not actively maintained as I am currently focused on developing a new version.
Please let me know if anyone continues to maintain the legacy version.
