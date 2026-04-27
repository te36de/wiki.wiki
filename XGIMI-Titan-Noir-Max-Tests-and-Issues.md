# Introduction

This wiki page lists the tests and issues done with the TNM provided to me by XGIM by 04/23/2026 [te36@AVSforum].

# Issues

Fan Noise at lower brightnesses is louder than necessary.

System display of temperature is not working.

Serial ports do no get power even though RS232 feature is configured. Hence a normal RS232/USB adapter will not work to power on the Titan - it requires power from USB.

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

# Incorrectly displaying test image

See https://www.avsforum.com/posts/64583797/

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
