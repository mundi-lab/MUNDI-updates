# Third-party notices — MUNDI 1.0.0-beta.1

PØND and HIDA contain statically linked third-party components. Copyright remains with their respective holders. In particular, Arduino-ESP32 includes code under **LGPL-2.1-or-later**, and Adafruit NeoPixel is covered by **LGPL-3.0-or-later**. The corresponding library sources and relocatable application objects are provided for relinking. The separate MUNDI application terms do not restrict rights granted by those licenses.

| Component | Exact source/version | License / notices |
|---|---|---|
| Arduino ESP32 core and Arduino libraries | [3.3.8](https://github.com/espressif/arduino-esp32/tree/3.3.8) | LGPL-2.1-or-later, Apache-2.0 and other per-file terms. See `licenses/Arduino-ESP32-LGPL-2.1.md` and included source headers. |
| Adafruit NeoPixel | 1.16.0, [upstream](https://github.com/adafruit/Adafruit_NeoPixel) | LGPL-3.0-or-later. See original `COPYING` and `licenses/LGPL-3.0.txt`, `licenses/GPL-3.0.txt`. |
| GFX Library for Arduino | 1.7.0, [upstream](https://github.com/moononournation/Arduino_GFX) | BSD license and individual source notices. Original `license.txt` included. |
| Espressif IoT Development Framework / ESP32-S3 SDK | [ESP-IDF v5.5.4, commit 735507283d](https://github.com/espressif/esp-idf/tree/735507283d); [Arduino lib-builder](https://github.com/espressif/esp32-arduino-lib-builder/tree/14a0af9) | Apache-2.0 plus bundled component licenses. See `licenses/ESP-IDF-LICENSE.txt` and `licenses/ESP-IDF-COPYRIGHT.rst`. |
| Espressif Wi-Fi binary libraries | [ESP Wi-Fi stack](https://github.com/espressif/esp32-wifi-lib), [ESP-IDF submodules](https://github.com/espressif/esp-idf/tree/735507283d) | Apache-2.0; see SDK notices, including BSD net80211 and other third-party code. |
| FreeRTOS | ESP-IDF 735507283d, `components/freertos/FreeRTOS-Kernel` | MIT. |
| lwIP | [fd432e4ee2cfb7f7f1c7eb7227e0173412e7b84e](https://github.com/espressif/esp-lwip/tree/fd432e4ee2cfb7f7f1c7eb7227e0173412e7b84e) | BSD. |
| Mbed TLS | [ffb280bb63c78bfec1e1ab55040671768c85c923](https://github.com/espressif/mbedtls/tree/ffb280bb63c78bfec1e1ab55040671768c85c923) | Apache-2.0 / applicable alternative license, see exact upstream license. |
| cJSON | [c859b25da02955fef659d658b8f324b5cde87be3](https://github.com/DaveGamble/cJSON/tree/c859b25da02955fef659d658b8f324b5cde87be3) | MIT. |
| protobuf-c | [abc67a11c6db271bedbb9f58be85d6f4e2ea8389](https://github.com/protobuf-c/protobuf-c/tree/abc67a11c6db271bedbb9f58be85d6f4e2ea8389) | BSD license. |
| TLSF | [2867f6883a12920b1969ff9624c0ab0e4185c2ce](https://github.com/espressif/tlsf/tree/2867f6883a12920b1969ff9624c0ab0e4185c2ce) | BSD-3-Clause, Copyright (c) 2006-2016 Matthew Conte. Header and BSD text provided. |
| wpa_supplicant / hostapd, net80211, HTTP parser, newlib | ESP-IDF version above | See ESP-IDF notices and included relevant licenses. |
| mDNS | [1.11.0](https://components.espressif.com/components/espressif/mdns/versions/1.11.0) | Apache-2.0. |
| Network provisioning | [1.0.2](https://components.espressif.com/components/espressif/network_provisioning/versions/1.0.2) | Apache-2.0. |
| ESP diagnostics | [1.2.1](https://components.espressif.com/components/espressif/esp_diagnostics/versions/1.2.1) | See [ESP Insights upstream](https://github.com/espressif/esp-insights) and license. |
| GCC runtime / libstdc++ / newlib | Espressif xtensa toolchain 2601, GCC 14.2.0 | See bundled original toolchain notices and GCC runtime library exception. |
| ESP Web Tools (website only) | [Version 10](https://github.com/esphome/esp-web-tools) | Separate upstream installer project, loaded via external module. |

`sdk-versions.txt` is the supplier's version manifest; `pond/linked-archives.txt` and `hida/linked-archives.txt` identify archive members pulled in by the linker. The archives include both Espressif and third-party code. The upstream source repositories and Espressif package manager offer the matching SDK and toolchain. Exact corresponding Arduino and NeoPixel sources used for relinking are in this kit, together with the original library source headers. `source-provenance.json` records supplier archive checksums. `licenses/upstream-provenance.json` records retrieved notices and revisions.

The vendor SDK is installed separately using the exact board package. For components licensed under a different license, refer to individual source files and the applicable upstream terms.
