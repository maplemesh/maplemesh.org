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

2. **A smartphone or computer**
   - You’ll use this to set up your device and send/receive messages through the free MeshCore app or web tools:
     - [MeshCore on Google Play (Android)](https://play.google.com/store/apps/details?id=com.liamcottle.meshcore.android)
     - [MeshCore on the App Store (iOS)](https://apps.apple.com/us/app/meshcore/id6742717904)

3. **Basic radio settings**
   - Select the built-in **USA/Canada (Recommended)** preset (`910.525 MHz`, `62.5 kHz` bandwidth, `SF7`, `CR5`).
   - Check the [MapleMesh Discord](https://discord.gg/dNZ9Fpm9Yr) for any local updates or channel info.

4. **A power source**
   - Most devices include a rechargeable battery or can run from USB power.

## Step-by-Step Setup

1. **Get a MeshCore Device**
   Pick one of the hardware options below (see "Hardware Choices"). Make sure you choose the 915 MHz / US version.

2. **Install or Confirm MeshCore Software**
   - Some devices come with MeshCore already installed, while others ship with Meshtastic and can be easily reflashed.
   - If yours needs MeshCore, flash **Companion** firmware (Bluetooth for phone use, or USB for computer use) using the official [MeshCore Web Flasher](https://flasher.meshcore.co.uk) or the [Mesh America Device Configurator](https://meshamerica.com/device-configurator/), which also supports popular community firmware variants.

3. **Connect Your Device**
   - Pair your radio using the MeshCore mobile app (Android or iOS) via Bluetooth, or connect by USB to your computer.
   - The app will recognize your device and let you configure your name and radio settings.

4. **Apply the Regional Radio Preset**
   <div class="callout" markdown="1">
   In the app's radio settings, choose **USA/Canada (Recommended)** (`910.525 MHz`, `62.5 kHz` BW, `SF7`, `CR5`) so your radio matches the local Pacific Northwest MeshCore network.
   </div>

5. **Test Your Connection**
   - From the app, send an advert and try sending a message on the public channel.
   - If you’re in range of a MapleMesh repeater (or another local repeater), your message will hop into the network.
   - Walk around or step outside if you don't see any repeaters from indoors.

## Hardware Choices

*(Lowest Cost & Most DIY → Highest Cost & Easiest to Use)*

Here are common options you can buy online. Prices vary by seller, and many boards ship with Meshtastic but work great once flashed to MeshCore:

<div class="table-wrap" markdown="1">

| Device | Approx. Price | Summary | Pros | Cons |
| --- | --- | --- | --- | --- |
| [Heltec LoRa32 V4](https://heltec.org/project/wifi-lora-32-v4) | ~$20–30 | Popular board with built-in screen and USB-C; a common go-to for both companions and repeaters (the older [Heltec LoRa32 V3](https://heltec.org/project/wifi-lora-32-v3/) is also supported). | Affordable, widely supported, easy to flash. | Needs a case/enclosure and battery for portable use. |
| [RAK WisBlock Starter Kit](https://store.rokland.com/products/rak-wireless-wisblock-meshtastic-starter-kit) | ~$20–30 | Modular kit with base + nRF52840 LoRa module (sold pre-flashed with Meshtastic; easily reflashed to MeshCore). | Very power-efficient, flexible for hobbyists and solar builds. | Requires assembly and flashing. |
| **Slim Pocket Companions** — e.g., Seeed SenseCAP T1000-E or [Heltec T1](https://heltec.org/project/t1) | ~$35–50 | Credit-card-sized or compact pocket radios with built-in battery and weather resistance. | Ready for everyday carry, long battery life. | Compact internal antennas have slightly less range than external whips. |
| [Heltec T096](https://heltec.org/project/t096) | ~$30–45 | Affordable high-power nRF52840-based hardware popular for repeater builders. | High transmit power with low idle draw. | Aimed more at DIY/fixed repeater deployments than beginners. |
| [WisMesh Pocket v2 All-in-One](https://store.rokland.com/products/wismesh-pocket) | ~$90 | Handheld with screen, external antenna, GPS, and battery. | Plug-and-play form factor, user-friendly. | More expensive. |
| [Spec5 Trekker Delta](https://specfive.com/products/spec5-trekker-delta) | ~$145 | Rugged outdoor handheld, built for field use. | Weather-resistant, longer battery life. | Pricier. |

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
