# Masa Muda Projects - Display Firmware

Official firmware updates (`.bin` files) for Masa Muda Projects displays.

> **Download only the file for your display.** A display refuses firmware made for a different
> product, but flashing the wrong file still wastes your time.

| Your display | File to download |
| --- | --- |
| Display Juken (Juken / aRacer ECU) | `display-juken-vX.X.X.bin` |
| Display Honda (Honda K-Line) | `display-honda-vX.X.X.bin` |

## 📥 1. Download the firmware

1. Open the [Releases](../../releases) page (the newest release is at the top).
2. Pick the latest release for your display (`display-juken-…` or `display-honda-…`).
3. Under **Assets**, tap the `.bin` file to download it to your phone or computer.

Download it **before** the next step: the display's WiFi has no internet.

## ⚙️ 2. Install it on the display (WiFi)

1. Switch the ignition off. Hold the display's button, switch the ignition on, and keep holding
   until the screen shows **AP Mode: MasaMudaDisplay** and **IP: 192.168.4.1**.
2. On your phone or computer, join the WiFi network **MasaMudaDisplay**.
3. Open a browser and go to **http://192.168.4.1**. The page shows the version installed now.
4. Under **Firmware Update**, choose the `.bin` you downloaded and tap **Flash Firmware**.
5. Keep the ignition on until the page reports success. The display restarts by itself.

## ❓ Troubleshooting

- **The page won't open:** check your phone is still joined to *MasaMudaDisplay* (some phones
  leave a WiFi without internet). Turn mobile data off and try again.
- **"WRONG FIRMWARE":** the file is for a different display. Download the one for your display.
- **"NOT RECOGNIZED / CONTACT YOUR SELLER":** this display is not a genuine Masa Muda product.
  Contact the seller you bought it from, and give them the ID shown on the screen.
- **The update stopped halfway:** do it again. The display keeps its old firmware until a new
  one has been written completely.
