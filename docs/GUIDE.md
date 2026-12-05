# WLED with microphone on the Waveshare ESP32-S3-RS485-WLED

28 November 2026 · Martijn Buts

## What you build

You flash the latest WLED firmware (nightly, version 17.0.0-dev) onto the Waveshare ESP32-S3-RS485-WLED, so your LED strips react to sound through the board's built-in microphones. Stock WLED does not support this board's ES7210 microphone chip. This build adds that support to WLED's sound-reactive module (audioreactive). All board pins are preset, so after flashing you only configure your strips.

**Note:** the firmware compiles, but has not yet been tested on a real board. See the table under *Pitfalls* if something does not work.

![Overview: the ES7210 feeds sound into WLED, which drives both LED outputs](overview.png)

The microphones go through the ES7210 into WLED; WLED drives both strip outputs and switches their power with GPIO6.

This guide is written for the Waveshare ESP32-S3-RS485-WLED (SKU 35580, module ESP32-S3-WROOM-1-N16R8) and WLED main commit `5e852a8` of 26 November 2026.

## What you need

| Part | Requirement | Why |
| --- | --- | --- |
| Waveshare ESP32-S3-RS485-WLED | SKU 35580 | The pin layout in this firmware is specific to this board |
| USB-C data cable | Supports data, not charge-only | First flash goes over the board's native USB |
| Computer with Chrome or Edge, or Python 3 | Chrome/Edge for a web flasher, or `esptool` 5.x | To write the factory image |
| Power supply | 5–24 V, matching your strip's voltage; total output max 8 A | VOUT follows the input voltage |
| Addressable LED strip | WS2812B, SK6812, WS2811 or similar | WLED drives the two data outputs |
| Firmware files | From the `firmware/` folder of this repo | `..._FACTORY.bin` for the first flash, `..._OTA.bin` for updates |

Replace the values between `< >` with your own, for example `<serial-port>`.

Already running WLED on this board? Make a backup first: *Config → Security & Updates → Backup presets* and *Backup configuration*.

## Step 1: Flash the firmware

The first time, you write the factory image over USB; it contains the bootloader, the partition table (9 MB for WLED's file system) and WLED. Later updates go over Wi-Fi with the OTA file.

**Option A: in the browser (Chrome or Edge)**

1. Connect the board to your computer with the USB-C cable.
2. Open [web.esphome.io](https://web.esphome.io) and click **Connect**. Pick the board's serial port.
3. Click **Install**, choose `WLED_nightly_<version>_Waveshare_ESP32-S3-RS485_mic_FACTORY.bin` and confirm.
4. When it says the install is done, press the board's **RESET** button.

**Option B: with esptool**

```bash
pip install esptool
esptool --chip esp32s3 --port <serial-port> erase-flash
esptool --chip esp32s3 --port <serial-port> write-flash 0x0 WLED_nightly_<version>_Waveshare_ESP32-S3-RS485_mic_FACTORY.bin
```

`erase-flash` wipes everything, including old WLED settings. Leave it out to try to keep them, but a different partition layout can still lose your presets.

Is no serial port listed? Hold **BOOT**, press and release **RESET**, then release **BOOT**. The board now waits in download mode.

**Later updates** go without a cable: *Config → Security & Updates → Manual OTA update*, choose `..._mic_OTA.bin` and click **Update!**

**Check:** after the reset a Wi-Fi network called `WLED-AP` appears (password `wled1234`).

## Step 2: Set up Wi-Fi and the LED outputs

This step puts the board on your network and tells WLED which strips hang on which output. The two outputs and the power switch are preset; you only fill in strip type and length.

1. Join the `WLED-AP` network with your phone or laptop and open `http://4.3.2.1`.
2. Go to *Config → WiFi Setup*, enter `<your-wifi-name>` and `<your-wifi-password>`, and click **Save & Connect**.
3. Find the board's new address in your router or the WLED app and open `http://<wled-ip>`.
4. Go to *Config → LED Preferences*. Two outputs are already there:

| Output | GPIO | Default |
| --- | --- | --- |
| LED 1 | 2 | 30 LEDs, WS281x |
| LED 2 | 16 | 30 LEDs, WS281x |

5. Set per output the **LED type**, **Length** and **Color Order** of your strip. Remove output 2 if you only use one strip.
6. Under **Relay GPIO** you see `6` with *Active high* ticked. Leave this as it is: GPIO6 switches the power on the strip terminals (VOUT).
7. Set **Maximum Current** to what your power supply can deliver, at most 8000 mA.
8. Click **Save**.

**Check:** turn the light on in the WLED main screen. The strip lights up; when you turn WLED off, VOUT is switched off too.

## Step 3: Check the microphone

The microphone is switched on and fully configured in this build; this step checks that sound arrives. The ES7210 runs as I2S slave: the ESP32 provides the clocks, and WLED configures the chip over I2C at boot.

| Signal | GPIO |
| --- | --- |
| I2S MCLK | 7 |
| I2S BCLK (SCK) | 9 |
| I2S WS (LRCK) | 45 |
| I2S data from microphone (SD) | 10 |
| I2C SDA | 15 |
| I2C SCL | 14 |

1. Go to *Config → Usermods*. Check that **SDA** is `15` and **SCL** is `14` under *Global I2C GPIOs*.
2. Under **AudioReactive**, check that **Enabled** is ticked and that **Type** is `ES7210`, with the pins from the table above.
3. Click **Save** and restart the board via *Config → Security & Updates →* **Reboot**.
4. In the main screen, pick an effect with the ♪ icon, for example **Gravimeter** or **Freqwave**.
5. Make some noise near the board, or play music.

Too sensitive, or not sensitive enough? Adjust **Squelch** (noise threshold) and **Gain** under *Usermods → AudioReactive*, or set **AGC** to *Normal*.

**Check:** on the *Info* page (ⓘ icon) the AudioReactive line shows a changing input level when you talk or clap, and the ♪ effects move with the sound.

## Step 4 (optional): Receive DMX over RS485

The board's isolated RS485 port can feed WLED with DMX from a lighting desk. DMX input is built into this firmware but not switched on, because it needs three pins.

1. Connect the DMX source to the **A+** and **B-** screw terminals.
2. Go to *Config → Sync Interfaces* and scroll to **Wired DMX Input Pins**.
3. Fill in: **DMX RX** `18`, **DMX TX** `17`, **DMX Enable** `21`.
4. Set **Receive UDP realtime** or the DMX mode and start address to match your desk, and click **Save**.
5. Restart the board.

Pin 21 is the RS485 direction pin (DE/RTS) in Waveshare's own example code.

**Check:** move a fader on your desk; WLED switches to realtime mode and the strip follows.

## Step 5 (optional): Build a newer nightly yourself

You only need this step for a newer WLED version than the files in `firmware/`. The ES7210 support is one patch to the audioreactive module; the board settings live in one PlatformIO file.

1. Install Python 3, Git and Node.js, then PlatformIO: `pip install -r requirements.txt` from the WLED folder (step 2 below) installs the right version.
2. Get WLED and this repo, and apply the patch:

```bash
git clone https://github.com/wled/WLED.git
git clone https://github.com/<github-user>/<repo-name>.git board
cd WLED
git apply ../board/patches/audioreactive_es7210.patch
cp ../board/build/platformio_override.ini .
pip install -r requirements.txt
npm ci
pio run -e waveshare_esp32s3_rs485_wled
```

3. The OTA file is now in `build_output/release/`. Make a factory image from it:

```bash
B=.pio/build/waveshare_esp32s3_rs485_wled
esptool --chip esp32s3 merge-bin -o WLED_FACTORY.bin --flash-mode keep --flash-freq keep --flash-size keep \
  0x0 $B/bootloader.bin 0x8000 $B/partitions.bin \
  0xe000 ~/.platformio/packages/framework-arduinoespressif32/tools/partitions/boot_app0.bin \
  0x10000 $B/firmware.bin
```

Does `git apply` fail on a newer WLED? Then the audioreactive code has changed; apply the patch by hand with `git apply --3way`.

**Check:** the build ends with `[SUCCESS]`, and `strings $B/firmware.bin | grep ES7210` prints at least one line.

## Testing

| Test | How | Good if |
| --- | --- | --- |
| Firmware boots | Press **RESET** after flashing | The `WLED-AP` network appears |
| Version | *Info* page (ⓘ) | Version 17.0.0-dev, build `Waveshare_ESP32-S3-RS485-WLED` |
| PSRAM | *Info* page | Free PSRAM about 8 MB |
| Strip power | Turn WLED on and off | The strip lights up and goes dark; VOUT follows |
| Both outputs | Strip on GPIO2 and on GPIO16 | Both strips show the effect |
| Microphone | ♪ effect, clap or play music | The effect moves with the sound; *Info* shows a changing input level |
| Button | Press **BOOT** briefly | WLED toggles on and off |
| OTA update | Upload `..._mic_OTA.bin` via *Manual OTA update* | Board restarts, settings kept |

## Pitfalls

| Problem | Cause | Solution |
| --- | --- | --- |
| Strip stays dark, WLED shows it as on | GPIO6 switches VOUT; relay pin missing in an older config | *LED Preferences*: **Relay GPIO** `6`, *Active high* ticked |
| No serial port on the computer | Charge-only cable, or board not in download mode | Use a data cable; hold **BOOT**, tap **RESET**, release **BOOT** |
| Presets gone after the first flash | The factory image brings a new partition table | Restore your backup via *Config → Security & Updates* |
| ♪ effects do nothing | Audioreactive off, or I2C pins not set | *Usermods*: **Enabled** ticked, SDA `15`, SCL `14`, type `ES7210`, then reboot |
| Input level stays near zero | WLED reads microphone 1 (left I2S slot); the schematic is not public, so this may be the wrong input | Build with `-D ES7210_USE_RIGHT` to use microphone 2 |
| Effects jump on background noise | Gain too high for the room | Raise **Squelch**, lower **Gain**, or set **AGC** to *Normal* |
| `git apply` fails | Newer WLED changed the audioreactive code | `git apply --3way`, or port the `ES7210Source` class by hand |
| Boot loop with `ets_loader.c 78` in the serial log | Factory image merged with `--flash-mode qio`; the ESP32-S3 ROM cannot load a QIO bootloader header | Use a factory image merged with `--flash-mode keep` (fixed on 5 December 2026) |
| OTA upload refused | File too big for the old partition layout | Flash the factory image once over USB |

Sound coming from another WLED device works too: set **Type** to *None - network receive only* and use *Audio Sync* in the AudioReactive settings.
