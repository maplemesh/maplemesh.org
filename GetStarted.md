---
title: Get Started
layout: page
---

# How to Join MapleMesh

*A Beginner’s Guide to Connecting to the Local MeshCore Network*

## What is MapleMesh?

MapleMesh is a community communication network built using LoRa (long range, low power radios, called "nodes") and [MeshCore](https://meshcore.co.uk), an open-source project that lets small radios send text messages and GPS information without cell towers or Wi-Fi.

In MeshCore, **companion nodes** (personal handheld or pocket radios paired with your phone or computer) communicate through **repeaters**—dedicated, elevated nodes placed on towers, rooftops, or trees that forward messages across the mesh. Personal companion nodes don't retransmit every packet, which keeps the network fast and preserves battery life.

## What is LoRa?

LoRa is the wireless technology this network uses. It’s designed to send small amounts of data—like text messages—while using very little power.

Think of it as walkie-talkies for data. Instead of voice, LoRa carries text and (sometimes) location information.

## Prerequisites

Before you can connect to MapleMesh, you’ll need:

1. **A MeshCore-capable radio device**
   - This is a small, consumer-purchasable device that contains a LoRa radio chip and can run the MeshCore software.
   - Several ready-to-use and kit-based options are listed later in this guide.

2. **A smartphone or computer for a companion radio**
   - Use the free MeshCore app or web tools to set up a companion and send and receive messages. Standalone handhelds like the ThinkNode M9 have their own screen and keyboard.
     - [MeshCore on Google Play (Android)](https://play.google.com/store/apps/details?id=com.liamcottle.meshcore.android)
     - [MeshCore on the App Store (iOS)](https://apps.apple.com/us/app/meshcore/id6742717904)

3. **Basic radio settings**
   - Select the built-in **USA/Canada (Recommended)** preset (`910.525 MHz`, `62.5 kHz` bandwidth, `SF7`, `CR5`).
   - Check the [MapleMesh Discord](https://discord.gg/dNZ9Fpm9Yr) for any local updates or channel info.

4. **A power source**
   - Assembled handhelds usually include a rechargeable battery. Check what’s included if you buy a bare board or kit.

## Step-by-Step Setup

1. **Get a MeshCore Device**
   Pick one of the hardware options below (see "Hardware Choices"). Make sure you choose the 915 MHz / US version.

2. **Install or Confirm MeshCore Software**
   - If your device needs MeshCore, select its exact model in the [MeshCore Web Flasher](https://flasher.meshcore.io/) or the [Mesh America Device Configurator](https://meshamerica.com/device-configurator/). For a personal radio, choose **Companion Bluetooth** for phone use or **Companion USB** for computer use where supported. Use **Repeater** firmware for a dedicated relay.

3. **Connect Your Device**
   - Pair your radio using the MeshCore mobile app (Android or iOS) via Bluetooth, or connect by USB to your computer.
   - The app will recognize your device and let you configure your name and radio settings.
   - On a standalone handheld, set your name and radio settings on the device.
   - For a dedicated repeater, connect by USB and use the [MeshCore Web Config Tool](https://config.meshcore.io/) to configure it. Use a companion or standalone handheld for the connection test below.

4. **Apply the Regional Radio Preset**
   <div class="callout" markdown="1">
   In the radio settings, choose **USA/Canada (Recommended)** or the **USA** preset, depending on your client. Check that it sets `910.525 MHz`, `62.5 kHz` BW, `SF7`, and `CR5` to match the local mesh.
   </div>

5. **Test Your Connection**
   - Send an advert and try sending a message on the public channel.
   - If you’re in range of a MapleMesh repeater (or another local repeater), your message will hop into the network.
   - Walk around or step outside if you don't see any repeaters from indoors.

## Hardware Choices

*From bare boards and kits to assembled radios and ready-to-use MeshCore handhelds.*

Choose **US915**, **915 MHz**, or **902–928 MHz** when the seller offers a band choice. If there’s a firmware choice, order the **MeshCore** edition. Prices are approximate in USD as of December 2026, before tax and shipping.

<div class="table-wrap" markdown="1">

| Device | Approx. price | Good for | What setup takes |
| --- | --- | --- | --- |
| Heltec WiFi LoRa 32 V4.3.1 ([R2](https://heltec.org/project/wifi-lora-32-v4-r2) or [R8](https://heltec.org/project/wifi-lora-32-v4)) | $19–27 | An inexpensive DIY companion or repeater board with USB-C and a built-in screen. | Match the MeshCore firmware to your board variant. Add a case and a battery for portable use. |
| [RAK WisBlock Starter Kit (RAK4631)](https://store.rokland.com/products/rak-wireless-wisblock-meshtastic-starter-kit) | $35 | A low-power modular companion or solar repeater build. | Assemble the kit and replace Meshtastic with the RAK4631 MeshCore build. Supply your own enclosure and battery. |
| [Heltec Mesh Node T096](https://heltec.org/project/t096) | $31–34 | A compact DIY repeater board with low idle draw and battery and solar inputs. | Flash the T096 Repeater build and supply a weatherproof enclosure and power system for outdoor use. |
| [RAK WisMesh High Power Booster Starter Kit](https://store.rakwireless.com/products/meshtastic-1w-lora-booster-kit-rak3401) | $39–50 | A modular repeater build with a separate radio amplifier. | Assemble, supply power and an enclosure, and flash the RAK3401 + RAK13302 Repeater build. RAK lists about 280 mW for the U.S. certified configuration. |
| [Heltec Mesh Node T1](https://heltec.org/project/mesh-node-t1) | $40 | A card-sized phone companion with GPS, a small screen, and an IP65 case. | Flash the T1 Companion Bluetooth build and pair it with the app. |
| [Seeed SenseCAP MeshTracker X1 for MeshCore](https://www.seeedstudio.com/SenseCAP-MeshTracker-X1-for-Meshcore-p-7047.html) | $50 | A slim phone companion with USB-C charging, dual-band GPS, and an IP66 case. | Buy the MeshCore edition and pair it with the app. |
| [RAK WisMesh Pocket V3](https://store.rokland.com/products/wismesh-pocket-v3-ip67-waterproof-all-in-one-meshtastic-node-with-gps) | $80–85 | A handheld phone companion with a screen, GPS, an external antenna, and an IP67 case. | Ships with Meshtastic from Rokland. Flash RAK4631 Companion Bluetooth using [MeshCore v1.19.0](https://blog.meshcore.io/2026/12/03/release-1-19-0) or later for display support. |
| [Heltec MeshTower V2](https://heltec.org/project/meshtower) | $109–129 | An assembled outdoor repeater with a solar panel, batteries, and an IP66 enclosure. | Flash the MeshTower V2 Repeater build before mounting it. |
| [Spec5 MiniTrekker MKII](https://specfive.com/products/spec5-minitrekker-mkii) | $75–80 | A compact phone companion with GPS, a screen, and an external antenna. | Order the MeshCore firmware option. Choose the nRF52 edition for longer battery life. |
| [Elecrow ThinkNode M9 for MeshCore](https://www.elecrow.com/thinknode-m9-meshcore-communication-terminal-with-full-keyboard-2-4inch-lcd-esp32-s3-lr1110-gps-2300mah.html) | $70–75 | Standalone messaging with a physical keyboard, a color screen, and GPS. | Order the MeshCore 915 MHz version and set the local preset on the handheld. Wi-Fi features such as automatic map downloads require a paid unlock. |

</div>

## Quick Tips

- **Height matters!** Getting an antenna even a few feet higher can sometimes make a huge difference in range.
- **Line of sight matters:** devices work best when not blocked by buildings or hills. If you're inside a building, don't be surprised if your range is cut in half or worse.
- **Antennas make a difference:** the right antenna for the right situation makes a big difference in range.
- **Grow the network:** more companion nodes mean a more active local community, and well-placed solar **repeaters** extend coverage for everyone.

### Other Relevant Documentation

- [MeshCore Website](https://meshcore.co.uk)
- [MeshCore Documentation](https://docs.meshcore.io)
- [MeshCore on GitHub](https://github.com/meshcore-dev/MeshCore)
- [Mesh America Device Configurator](https://meshamerica.com/device-configurator/)
- [MapleMesh Discord](https://discord.gg/dNZ9Fpm9Yr) (for local help and repeater info)
