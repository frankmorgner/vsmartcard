# Remote Smart Card Reader

> **Use an Android phone as contact-less smart card reader**
> **License:** GPL version 3
> **Tested Platforms:** Android, CyanogenMod

Allow a host computer to use the smartphone's NFC hardware as contact-less
smartcard reader. On the host computer a special smart card driver,
[vpcd](http://frankmorgner.github.io/vsmartcard/virtualsmartcard/README.html),
must be installed. The app establishes a connection to vpcd over the network
when a contact-less card is detected.

![Remote Smart Card Reader used to access a contact-less card](doc/tikz-ce55fa00e38973c00fdf255926bb46304226f2dc.svg)

The Remote Smart Card Reader has the following dependencies:

- NFC hardware built into the smartphone
- Android 4.4 "KitKat" or CyanogenMod 11 (or newer)
- permissions for a data connection (communication with vpcd) and for using
  NFC (communication to the card); scanning the configuration via QR code
  requires permission to access the camera
- [vpcd](http://frankmorgner.github.io/vsmartcard/virtualsmartcard/README.html) installed on the host computer

For remotely accessing a traditional smart card reader on one computer from an
other computer, the [virtual smart card](http://frankmorgner.github.io/vsmartcard/virtualsmartcard/README.html) in relay mode can be used:

![Virtual Smart Card used in relay mode to remotely access a card](doc/tikz-f675fc9e85a93771428d0790db395907b3f662fe.svg)
<!-- missing include relay-note.txt -->

## Supported Card Technologies and PC/SC APDU Interface

### ISO 14443-4 (ISO-DEP)

Standard ISO/IEC 7816-4 APDUs are exchanged transparently via Android's
`IsoDep` interface. ATR generation follows PC/SC Part 3 Section 3.1.3.2.3.

### JIS X 6319-4 / FeliCa (NFC-F)

FeliCa cards do not natively use ISO/IEC 7816-4 APDUs. `remote-reader`
therefore exposes a PC/SC-style APDU interface combining PC/SC Part 3 Storage
Card commands, Sony PaSoRi PC/SC extensions, and direct frame pass-through:

| APDU / Command | Specification / Origin | Description |
|---|---|---|
| `FF CA 00 00 00` | PC/SC Part 3 Section 3.2.2.1.3 | **GET DATA (UID)**: Returns card UID (8-byte IDm for FeliCa), followed by `90 00`. |
| `FF CA 01 00 00` | Sony PaSoRi PC/SC extension | **GET DATA (PMm)**: Returns the 8-byte FeliCa PMm, followed by `90 00`. |
| `FF CA 02 00 00` | `remote-reader` extension | **GET DATA (System Code)**: Returns the 2-byte FeliCa System Code, followed by `90 00`. |
| `FF A4 00 01 02 [SC]` | Sony PaSoRi PC/SC extension | **SELECT SERVICE**: Selects active 16-bit FeliCa Service Code (little-endian) for subsequent read/update. |
| `FF B0 P1 P2 Le` | PC/SC Part 3 Section 3.2.2.1.8 / Sony PaSoRi PC/SC extension | **READ BINARY**: Reads 16-byte FeliCa block(s) at block number `(P1 << 8) \| P2` from the active service via FeliCa *Read Without Encryption* (`0x06`), followed by `90 00`. |
| `FF D6 P1 P2 Lc Data` | PC/SC Part 3 Section 3.2.2.1.9 / Sony PaSoRi PC/SC extension | **UPDATE BINARY**: Writes a 16-byte FeliCa block at block number `(P1 << 8) \| P2` to active service via FeliCa *Write Without Encryption* (`0x08`), returning `90 00`. |
| `FF 00 00 00 Lc [Data]` | ACS ACR122U Direct Transmit convention | **DIRECT TRANSMIT**: Strips 5-byte ACR122U pseudo-APDU header and forwards encapsulated FeliCa packet to `NfcF.transceive()`, followed by `90 00`. |
| `[LEN] [CMD] ...` | Native FeliCa packet format (JIS X 6319-4 Section 6.2) | **RAW PACKET**: Accepts native FeliCa packet beginning with length byte (`LEN == apdu.length`, JIS X 6319-4) and forwards it directly to `NfcF.transceive()`. |

References:

- [PC/SC Workgroup Part 3 Rev 2.01.09: Requirements for PC-Connected Interface Devices](https://pcscworkgroup.com/Download/Specifications/pcsc3_v2.01.09.pdf)
- [PC/SC Workgroup Part 3 Supplemental Document for Contactless ICCs](https://pcscworkgroup.com/Download/Specifications/pcsc3_v2.01.09_sup.pdf)
- [ACS ACR122U Application Programming Interface (API) V2.04](https://www.acs.com.hk/download-manual/419/API-ACR122U-2.04.pdf), Section 6.1 "Direct Transmit" and Section 7.3 FeliCa example
- Sony Corporation, *SDK for NFC User's Manual - PC/SC Edition (Lite)* (Doc No. M579-J02), Section 3.2.6 "Proprietary/Extended Commands" (defines `FF CA 01 00 00` for PMm and `FF A4 00 01 02 [SC]` / `FF B0` for FeliCa service selection and unencrypted block access on Sony PaSoRi readers; see practical usage in [4d-plugin-scard](https://github.com/miyako/4d-plugin-scard) and [OpenSC with Sony PaSoRi](https://qiita.com/gebo/items/cb2dd393170767852fb3))

## Download and Install

The Remote Smart Card Reader is available on [F-Droid](https://f-droid.org/repository/browse/?fdid=com.vsmartcard.remotesmartcardreader.app).

<!-- qr code generated via http://www.qrcode-monkey.de -->
<!-- icon generated via https://romannurik.github.io/AndroidAssetStudio/icons-launcher.html#foreground.type=clipart&foreground.space.trim=0&foreground.space.pad=0.25&foreground.clipart=res%2Fclipart%2Ficons%2Fnotification_tap_and_play.svg&foreColor=fdd017%2C0&crop=0&backgroundShape=hrect&backColor=ffffff%2C100&effects=shadow -->

[![Remote Smart Card Reader on F-Droid](doc/remote-reader-qrcode.png)](https://f-droid.org/repository/browse/?fdid=com.vsmartcard.remotesmartcardreader.app)

To manually compile the app you need to fetch the sources:

```sh
git clone https://github.com/frankmorgner/vsmartcard.git
```

We use [Android Studio](http://developer.android.com/sdk/installing/studio.html) to build and deploy the application. Use
`File --> Open` to select `vsmartcard/remote-reader`.
Attach your smartphone and choose `Run --> Run 'app'`.

On the host system, where the smart card at the phone's NFC interface is relayed to,
vpcd needs to be installed. It can be installed on Windows and Unix. On the
host computer, `vpcd-config` prints a QR code to configure the Remote
Smart Card Reader. Scan the configuration with the bar code scanner of your
choice.

## Question

Do you have questions, suggestions or contributions? Feedback of any kind is
more than welcome! Please use our [project trackers](https://github.com/frankmorgner/vsmartcard/issues).
