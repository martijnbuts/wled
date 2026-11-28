# WLED nightly for the Waveshare ESP32-S3-RS485-WLED, with microphone

📖 **[Guide](docs/GUIDE.md)** · 📄 **[Guide as PDF](docs/Guide-WLED-microphone-Waveshare-ESP32-S3-RS485.pdf)** (long code lines wrap in the PDF; copy code from the online guide)

WLED nightly firmware for the [Waveshare ESP32-S3-RS485-WLED](https://www.waveshare.com/esp32-s3-rs485-wled.htm), with support for the board's **ES7210 microphone ADC** in WLED's audioreactive module. Stock WLED has no ES7210 driver, so sound-reactive effects do not work on this board out of the box.

> **Status:** compiles cleanly, not yet tested on real hardware. Feedback welcome via Issues.

## What's in this build

| Item | Setting |
| --- | --- |
| WLED | main @ `5e852a8` (26 Nov 2026), version 17.0.0-dev, ESP-IDF 5 |
| Module | ESP32-S3-WROOM-1-N16R8: 16 MB flash, 8 MB octal PSRAM, native USB |
| LED outputs | GPIO2 and GPIO16 (5 V level-shifted), 30 LEDs each by default |
| Strip power (VOUT) | GPIO6, active high, set as WLED relay pin |
| Microphone | ES7210 on I2C 0x40 (SDA 15, SCL 14), I2S MCLK 7, BCLK 9, WS 45, SD 10 |
| Audioreactive | enabled by default, type `ES7210` |
| Button | BOOT (GPIO0) |
| RS485 / DMX input | RX 18, TX 17, DE 21 (enable in *Config → Sync Interfaces*) |

## Files

| Path | What |
| --- | --- |
| `firmware/*_FACTORY.bin` | Full image for the first flash over USB, at offset `0x0` |
| `firmware/*_OTA.bin` | Update via *Config → Security & Updates → Manual OTA update* |
| `firmware/SHA256SUMS.txt` | Checksums |
| `patches/audioreactive_es7210.patch` | Adds the `ES7210Source` class and type 7 to `usermods/audioreactive_v1` |
| `build/platformio_override.ini` | PlatformIO environment `waveshare_esp32s3_rs485_wled` |
| `docs/` | Guide (Markdown + PDF) and overview sketch |

## Quick start

```bash
pip install esptool
esptool --chip esp32s3 --port <serial-port> write-flash 0x0 firmware/WLED_nightly_5e852a8_Waveshare_ESP32-S3-RS485_mic_FACTORY.bin
```

Then join the `WLED-AP` Wi-Fi network (password `wled1234`) and open `http://4.3.2.1`. See the [guide](docs/GUIDE.md) for the full setup.

## Sources

- Pin assignments from Waveshare's example code: [waveshareteam/ESP32-S3-RS485-WLED](https://github.com/waveshareteam/ESP32-S3-RS485-WLED)
- ES7210 register sequence follows Espressif's `esp_codec_dev` driver (slave mode)
- [WLED](https://github.com/wled/WLED)

## License

WLED and this patch are licensed under the [EUPL v1.2 or later](LICENSE).
