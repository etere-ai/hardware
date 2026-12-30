<p align="center"><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/banner.png" alt="Receivers and radios for Etere.AI"></p>

# Receivers and radios

Which hardware works with [Etere.AI](https://etereai.com) and [Etere Bridge](https://etereai.com/resources/#bridge), which is
being built, and what is missing to add one.

**[Ask for a device](https://github.com/etere-ai/hardware/issues/new?template=device.yml)** ·
**[Tell us how a test went](https://github.com/etere-ai/hardware/issues/new?template=test-report.yml)** ·
**[Add a device: what we need](docs/adding-a-device.md)** ·
**[Join the beta](https://etereai.com/beta/)**

<p align="center">
<a href="https://apps.apple.com/app/id6829725463"><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/app-store.svg" width="144" alt="Download on the App Store"></a>
&nbsp;
<a href="https://play.google.com/store/apps/details?id=com.andreapiani.etere"><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/google-play.png" width="161" alt="Get it on Google Play"></a>
</p>

## Where things stand

*Updated on 30 December 2026.* "Tried" means on a real device, on a desk, by us or by somebody who wrote to us. If it says
"not yet" and you own one, you are the person we are looking for.

| Device | How it connects | State | Tried |
|---|---|---|---|
| Public web receivers: KiwiSDR, OpenWebRX, UberSDR, SpyServer | Internet | In the app | Yes |
| <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/icom.png" height="27" alt="Icom"><br>Icom IC-705, Icom IC-R8600, QRP Labs QMX, (tr)uSDX, Lab599 TX-500 and the others in [Hamlib's list](https://github.com/Hamlib/Hamlib/wiki/Supported-Radios) | Through Hamlib | In the app | Not yet |
| RTL-SDR sticks | Network, rtl_tcp<br><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/android.svg" height="16" alt="Android"> USB on Android, with the free app SDR driver | In the app from 3.3.4 on iPhone and iPad; Mac version with Apple for review<br><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/android.svg" height="16" alt="Android"> In the Android app from 3.0.5 | Not yet |
| KiwiSDR, Web-888 on your own network | Network, by address | In the app from 3.3.4 on iPhone and iPad; Mac version with Apple for review | Not yet |
| SunSDR | Network, TCI | In the app from 3.3.4 on iPhone and iPad; Mac version with Apple for review | Not yet |
| ATS-Mini and other SI4732 pocket radios with [its firmware](https://github.com/esp32-si4732/ats-mini) | Wi-Fi or Bluetooth, [how](https://etereai.com/ats-mini/) | In the app from 3.3.4 on iPhone and iPad; Mac version with Apple for review | Simulated radio over Wi-Fi only |
| <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/airspy.png" height="27" alt="Airspy"><br>RTL-SDR sticks, Airspy HF+ | USB on the Mac, through [Etere Bridge](https://github.com/etere-ai/etere-bridge) | Beta, [download](https://github.com/etere-ai/etere-bridge/releases) | Simulated receiver only |
| <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/lilygo.png" height="27" alt="LILYGO"><br>[Etere Dial on a LILYGO T-Embed](https://github.com/etere-ai/etere-diy/tree/main/hardware/embed), nothing to build | USB on the Mac<br><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/android.svg" height="16" alt="Android"> USB on Android | <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/espressif.svg" height="16" alt="Espressif"> Firmware out, [write it from the page](https://etereai.com/hardware/diy/)<br><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/android.svg" height="16" alt="Android"> In the Android app from 3.0.5 | Simulated only |
| <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/elecrow.png" height="27" alt="Elecrow"><br>[Etere Dial on an Elecrow CrowPanel Rotary 1.28"](https://github.com/etere-ai/etere-diy/tree/main/hardware/rotary), nothing to build | USB on the Mac<br><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/android.svg" height="16" alt="Android"> USB on Android | <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/espressif.svg" height="16" alt="Espressif"> Firmware out, [write it from the page](https://etereai.com/hardware/diy/)<br><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/android.svg" height="16" alt="Android"> In the Android app from 3.0.5 | Simulated only |
| [Etere Knob, Dial and SDR](https://github.com/etere-ai/etere-diy), which you build with an ESP32 | USB on the Mac<br><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/android.svg" height="16" alt="Android"> USB on Android | <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/espressif.svg" height="16" alt="Espressif"> Plans, circuit boards and firmware out, [read more](https://etereai.com/hardware/diy/)<br><img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/android.svg" height="16" alt="Android"> In the Android app from 3.0.5 | Simulated only |
| <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/airspy.png" height="27" alt="Airspy"><br>Airspy HF+, Airspy Mini | USB on the Mac | Being built | Simulated receiver only |
| <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/icom.png" height="27" alt="Icom"><br>Icom radios, without Hamlib | Network | In the app from 3.3.4 on iPhone and iPad; Mac version with Apple for review | Not yet |
| <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/icom.png" height="27" alt="Icom"> <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/xiegu.png" height="27" alt="Xiegu"><br>Icom, Xiegu, Yaesu, Kenwood, Elecraft, QRP Labs and (tr)uSDX radios, without Hamlib | USB cable on the Mac | Mac version with Apple for review | Not yet |
| <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/xiegu.png" height="27" alt="Xiegu"><br>Xiegu X6200, X6100 and G90 | <img src="https://raw.githubusercontent.com/etere-ai/hardware/main/docs/logos/android.svg" height="16" alt="Android"> USB cable on Android | In the Android app from 3.0.5 | Not yet |
| Hermes-Lite 2, ANAN | Network, OpenHPSDR | In the app from 3.3.4 on iPhone and iPad; Mac version with Apple for review | Not yet |
| HydraSDR RFOne | USB on the Mac | Planned | |
| Antenna rotators | | Planned | |
| RigExpert Fobos, Microtelecom Perseus, ELAD | USB on the Mac | We are looking into it | |

All of it is for listening.

## Your device is not here

1. Look in the [issues](https://github.com/etere-ai/hardware/issues): if somebody asked already, add a 👍. We start from what
   people really own.
2. Otherwise [ask for it](https://github.com/etere-ai/hardware/issues/new?template=device.yml). A link to the protocol is worth
   ten requests.

**You make it?** Read [what we look for](https://etereai.com/hardware-makers/) and write to us there.

## Licence

The text of this repository is [CC0](LICENSE): copy it freely. Names and logos belong to their
owners.

<sub>Apple, the Apple logo and App Store are trademarks of Apple Inc. Google Play and the Google Play logo are trademarks of Google LLC. The Android robot is
reproduced or modified from work created and shared by Google and used according to terms described in the Creative Commons 3.0 Attribution License.</sub>
