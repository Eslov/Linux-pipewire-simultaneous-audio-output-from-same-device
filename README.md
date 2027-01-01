# Linux-pipewire-simultaneous-audio-output-from-same-device
What i did to get SPDIF and headphone out from the same soundcard

I always use SPDIF and headphone out as separate devices for audio control. But since moving to Linux (Cachy_os) I've had a hard time figuring out how to do it. Windows just allows it to be done so i had to do some digging.
AI was used to help me sift though my config to find a correct settings.
Thanks to https://github.com/Ramen-LadyHKG/linux-guide-split-audio-ports-multiplesinks-for-headphone-and-hdmi for the general idea of what to do.

# S/PDIF and headphones as separate outputs on the Sound BlasterX AE-5 Plus (Linux)

Use PipeWire's **Pro Audio** profile to get two sinks, one analog and one S/PDIF, without editing system files.

> **Status:** headphone output works with this setup. Simultaneous S/PDIF + headphone playback and persistence after reboot have **not been confirmed yet**.

## Applies to

- Creative Sound BlasterX AE-5 Plus (`1102:0012`, CA0132 codec, `snd_hda_intel`)
- PipeWire, with `pactl`, `amixer` and `alsactl` available

This does **not** make speakers and headphones play different audio. The card selects one of them with `Output Select`.

Guides that rely on the `indep_hp` hint, such as [linux-guide-split-audio-ports](https://github.com/luisbocanegra/linux-guide-split-audio-ports), target different hardware and were not used here.

## 1. Find your card name

```bash
pactl list short cards
```

The examples use `alsa_card.pci-0000_08_00.0`. Replace the PCI address with yours, here and in the sink names below.

## 2. Switch to Pro Audio

```bash
pactl set-card-profile alsa_card.pci-0000_08_00.0 pro-audio
pactl list short sinks
```

| Sink ending | Output |
| --- | --- |
| `pro-output-0` | Analog (headphones) |
| `pro-output-1` | S/PDIF |

## 3. Set the mixer

Pro Audio leaves hardware controls to you. **Take your headphones off first** and lower your app volume.

```bash
amixer -c Creative sset 'HP/Speaker Auto Detect' off
amixer -c Creative sset 'Output Select' Headphone
amixer -c Creative sset 'Front' 90 unmute
```

`Front` at 90 is 0 dB. Higher values boost the signal (99 is about +9 dB) and can distort.

## 4. Test both outputs

This plays to both sinks at the same time:

```bash
paplay -d alsa_output.pci-0000_08_00.0.pro-output-0 /usr/share/sounds/alsa/Front_Center.wav &
paplay -d alsa_output.pci-0000_08_00.0.pro-output-1 /usr/share/sounds/alsa/Front_Center.wav &
wait
```

Assign apps to each output in the **Playback** tab of `pavucontrol`.

## 5. Save

```bash
sudo alsactl store
```

This saves the mixer settings. After a reboot, check that the Pro Audio profile is still selected too.

## Troubleshooting

**No headphone sound:** check that `Front` shows `[on]`.

```bash
amixer -c Creative sget 'Front'
```

**Too quiet:** raise `Master` gradually.

```bash
amixer -c Creative sset 'Master' 85
```

**List all controls:**

```bash
amixer -c Creative scontents
```

## Undo

Switch back to the digital stereo profile (use whichever profile you had before):

```bash
pactl set-card-profile alsa_card.pci-0000_08_00.0 output:iec958-stereo
```

This makes it work but after rebooting it resets. So it needs to run these command on boot or login.

Just make a simple script and tell your system to load it on boot or login


AI was used to summarize what i did . Do not take this guide as an answer.
