# Introduction

This wiki page lists the tests and issues done with the TNM provided to me by XGIM by 04/23/2026 [te36@AVSforum].

# Issues reported to XGIMI

The following is the list of issues reported to XGIMI. They are detailled below in their own sections.

1. Main reporter: Tim (xfsbiker...): "blocking" artefacts

1. BUG/Major: In non-game mode, small details on edges get de-colorized to grey/black, looks like a bug in the YUV 4:2:2 processing. Happens for both HDR/SDR and any HDMI input signal, as well as for Media Player (File Manager) built into TNM.

1. BUG/Major: Serial ports do no get power even though RS232 feature is configured. Hence a normal RS232/USB adapter will not work to power on the Titan - it requires power from USB.

1. BUG/Feature?: Fan Noise at lower brightnesses is louder than necessary.

1. BUG/Minor:System display of temperature is not working well.

1. BUG/Feature?: WiFi AP mode does not work

1. BUG/Feature?: Custom Boot Logo upload does not work

## Blocking artefacts

Post for new pattern and results from [xfsbikerhcjcx](https://www.avsforum.com/posts/64599338/)

[DaGamePimp](https://www.avsforum.com/posts/64599659/) pattern visible paused on H20.

Old pattern [[https://www.youtube.com/watch?v=28z6u6D30MA]] insights following (from [xfsbikerhcjcx](https://www.avsforum.com/posts/64599444/):

[DaGamePimp](https://www.avsforum.com/posts/64599408/) problem seems to be present on H20 during motion. Does not show visual evidence except for clean image.

[xfsbikerhcjcx](https://www.avsforum.com/posts/64599439/) VMax also show minor artefacts during motion, but not when paused.

## Decolorization in non-game mode

TNM does turn colored edge-pixels of larger objects into black or grey. This is a severe bug of video signal processing. It happens in SDR and HDR, resolution independent. It does nothappen in Game Mode, but only non-game mode. Speculation is that it is a bug in the conversion of input video signal into YUV422 which seems to be used for internal processing (whereas game mode converts to RGB444). Details in AVSforum posts:

Disovery of problem without understanding yet:
[[See https://www.avsforum.com/posts/64583797/]]

Analysis:
[[https://www.avsforum.com/posts/64584777/]]

Addendum:
[[https://www.avsforum.com/posts/64585758/]]

## Fan Noise

[AVSpost](https://www.avsforum.com/posts/64576721/):

Last updated: 03/24/2026, FW V1.0.56

Summary: TNM fan noise seems to be constant between brightness level 1 and 10, even though the projector uses (only) 100W at brightness level 1 but 200W at brightness level 10. At a distance of ca. 1 meter, it is 31.5dB. At brightness 10+, it is ca. 3dB louder, which is fine. 

Ask: Reduce Fan speed at lower brightness levels.

Test setup:

TNM is installed on top of open shelf, see photo below. All ventilation requirements should be met.
Room temperature is 22C.

Noise level at brightness 1 (power consumption 100W): 31.5dB
Noise level at brightness 10 (power consumption 200W): 31.5dB
Noise level at brightness 10+ (power consumption 280W): 34.5dB

All noise level at 1 meter distance.

TNM Device Information shows 36C and never changes. This temperature display doees not seem to work.

![Photo](https://www.avsforum.com/attachments/20260423_185241-jpg.3903240/?auto=webp&fit=bounds&format=pjgp&height=1920&optimize=high&width=1920)

In comparison, Epson EH-TW9400 at same distance is ca. 2 dB louder in ECO mode. Projectorcentral claims 20dB for that mode, which seems to be wrong.

Sound measurement with Center 322 Sound Level Meter.

[Milad](https://www.avsforum.com/posts/64576797/) reports that other users have also noticed that sound level does not change between light levels.

## Temperature Display 

Last updated: 04/24/2026, FW V1.0.56.

General->About->Device-Information->Temperature always shows 36 C temperature, and does not change when changing brightness and hence power consumption between 100W (brightness 1) and 270W (brightness 10+). This temperature display hence seems to be not working.

## Serial Port Power

Serial ports do no get power even though RS232 feature is configured. Hence a normal RS232/USB adapter will not work to power on the Titan - it requires power from USB. (04/24/2026/V1.0.56).

# Minor: Wireless Hotspot feature not working

userjot bug post: [[https://xgimi.userjot.com/board/p/wireless-hotspot-not-working]]

Fix or remove.

# Minor: Custom Boot Logo Upload notworking

userjot bug post: [[https://xgimi.userjot.com/board/p/custom-boot-logo-upload-not-working]]

Fix or remove.

# Open Questions

# Possible Issues

## [Color Fading]([Archaea](https://www.avsforum.com/posts/64559514/))

Concern that saturated colors may be faded down in color contrast over a period of 10..15 seconds.
See also: https://www.avsforum.com/posts/64560337/. Concern was originally against Titan (not Titan Noir). Reviewers could not confirm concern - Titan Noir does not seem to suffer from it ([https://www.avsforum.com/posts/64562604/]).

## Thermal throttling

Will TNM throttle / lower laser power when it overheats ? Is there any diagnostics for it ? Overheating could for example happen if it' set up with insufficient ventilation space.

## Other

* What are the minimum necessary spaces for ventilation ?

* Does TNM automatically set color space based on received HDR signal, e.g.: try "Avatar" (true Rec.2020 color space) versus other UHD videos. Color space should automatically be set.

* Noise levels at different brightnesses [[https://www.avsforum.com/posts/64567753/]].

* List EDID from projector via OSMC Vero V.

* measurements for difference in optics.

* Test compatibility with Sofabaton U2

* Test USB Keyboard

* check if USB port stays up when USB serial is configured.

* check if wifi is running when projector is "sleeping"

* Use F7 setting as b&w movie mode: https://www.avsforum.com/posts/64576623/

* DSR factors for gaming: https://www.avsforum.com/posts/64577432/

* fan level: https://www.avsforum.com/posts/64577465/

* White screen uniformity: https://www.avsforum.com/posts/64578755/

* Pumping of DBLE with "oblivion" scene: https://www.avsforum.com/posts/64582375/
