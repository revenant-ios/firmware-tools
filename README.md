# firmware-tools

`revenant-firmware` decrypts the FileVault root filesystem images of iOS 2 to 9 with CommonCrypto, unwraps the wkms
key of iOS 18's Apple Encrypted Archives with CryptoKit's HPKE for the system's `aea` to decrypt, and decodes an IMG3 or IM4P
kernelcache: it decrypts the DATA element or the IM4P payload with AES-CBC and unpacks the complzss container, checked by its Adler-32,
into the kernel's Mach-O file.

    revenant-firmware filevault IMAGE HEXKEY OUTPUT
    revenant-firmware aea-key ARCHIVE
    revenant-firmware kernelcache IMAGE HEXKEY HEXIV OUTPUT

It is a project of its own, with no package and no code from [revenant](https://github.com/revenant-ios/revenant):

    xmake f -m release
    xmake build
    xmake test

[revenant](https://github.com/revenant-ios/revenant) builds this repository at a pinned commit through its package
[`firmware-tools`](https://github.com/revenant-ios/revenant/tree/main/packages/f/firmware-tools), and the package
[`iphoneos-firmware`](https://github.com/revenant-ios/revenant/tree/main/packages/i/iphoneos-firmware) takes the tool as a host tool.
