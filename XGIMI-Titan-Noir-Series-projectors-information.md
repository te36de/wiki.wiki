# Specs

## Optics

### Lasers

Numbers for Titan Noir (base model), Pro and Max:

* Number of RGB laser modules: 30, 40, 50.
* ISO brightness: 4800, 6000, 7000
* native contrast of 7000:1, 8000:1, 10,000:1 (from xgimi.com).

THE NUMBER OF LASERS (AND RESULTING DIFFERENCE IN MAX POWER CONSUMPTION) ARE SEEMINGLY THE ONLY DIFFERENCES BETWEEN THE THREE TITAN NOIR MODELS!

### Optical Engine

The optical engine and lens assembly are sealed. This effectively prevents dust ingress and ensures long-term image stability without maintenance concerns. [Yoyo](https://www.avsforum.com/posts/64560061/).

### Zoom

Much better throw ratio: 0.98:1 - 2.00:1, compared to 1.2:1 – 1.5:1 for the H20 series.

The throw ratio was confirmed by [Alex Luxia Brancale](https://alexlucianobrancale.wordpress.com) in his preview. The following image is also from his preview.

![Titan Noir Zoom image from Alex Lucia Brancale](https://alexlucianobrancale.wordpress.com/wp-content/uploads/2026/04/distanza.png)

### Lens Shift Range

Vertical lens shift range: 130%, horizontal shift range: 50%. Improved from 120%, 45% on H20 series ([us.xgimi.com](https://us.xgimi.com/pages/horizon-20-max)).

For example, for a 120" 16:9 screen, the height is ~ 149.5 cm. 149.5 * 130% = 194.26 cm. In the highest setting of the vertical lens shift, the image is 194.26 cm higher up on the wall than in the lowest setting. 

This maximum vertical lens shift range is only possible without horizontal lens shift. Likewise, the maximum horizontal lens shift is only possible with no vertical lens shift. In the "no" vertical and horizontal lens shift position, the image is centered on the lens. See below for the exact position of the lens on the case.

When using both vertical and horizontal lens shift, the sum of both is simply limited so that the image still i within the space of the circular lens. This is common to how all projectors handle lens shift. Horizontal lens shift is always percentage wise because the image is 16:9: The image takes up more horizontal lens space than vertical.

Note that XGIMI is reporting this lens shift range as ±130%, Horizontal ±50% ([XGIMI Yoyo](https://www.avsforum.com/posts/64560078/), ([XGIMI Yoyo](https://www.avsforum.com/posts/64560078/))). 

This way to specify lens shift by XGIMI is inconsistent with how other manufacturers are using the ±% terminology. For those other manufacturers like Epson, Sony or JVC, a lens shift of ±100% is a lens shift range of 200%. Unfortunately, Valerion seemingly started toreporting the lens shift range as ±%, which is likely why XGIMI is following suit, so both XGIMI/Valerion official  ±N% numbers must be divided by 2 before being compaarable by those of other manufacturers. This has (at the time of writing this) happened for example for Valerion projectors on projectorcentral, but not for XGIMI TNM.

TNM Lens shift calculator, see also [this post](https://www.avsforum.com/posts/64563053/).

### Digital Mirror Engine

TN series uses the new, Texas Instruments (TI) so-called 'SST' generation Digital Mirror Device (DMD) chip (0.47"), whereas H20 still uses the older 'TRP' DMD chip generation. SST is designed to support higher brightness through better heat dissipation. SST is also designed to allow for the optical engine to better disperse of stray light and thus have improved contrast. SST also has a somewhat smaller border around the mirrors and should thus result in lower Screen Door Effect (SDE) than TRP.

The SST DMD still has the signature 'overscan area' around the active DMD on-screen area, no change from TRP DMD ([FenceMan](https://www.avsforum.com/posts/64563323/)).

### DLPC, rolling buffer

Like H20, TN uses a new TI DLP Controller (DLPC) chip from the 84x5 series, which relies on the use of rolling-buffer as opposed to double buffer and buffer flipping on the prior DLPC chips from TI. For TRP DMD chips, the use of this new, rolling-buffer DLPC was optional, Valerion Max uses a traditional DLPC, H20 uses the rolling-buffer DLPC. For SST DMD chips, TI seems to only support rolling-buffer DLPC though.

Rolling buffer is the method by which especially gaming LCD achieve lowest latency. The display is updated line-by-line sequentially from the rolling buffer, lagging often only a few lines the just arriving HDMI signal of the same frequency. Latency can therefore be reduced from the frame interval (such as 16.6msec for a 60fps video signal) to as low as 1 msec.

For DLP systems, the use of a rolling buffer causes new challenges because unlike LCD, DLP renders the colors of each pixel not simultaneously, but sequentially. Instead of rendering the image at the same speed as the arriving HDMI signal, the DLP renders for example with three times the speed, first Red, then Green, then Blue. In result, when Red is rendered, the simple rolling buffer would still have the 'old' frame (1), when Green is rendered, the rolling buffer would only be partially filled with the new frame (2), and only when blue is rendered would the new frame (2) be in the rolling buffer. When the the next frame (3) arrives from HDMI, the rendering of Red and Green would finally render the missing lines for red and green of frame (2) on the bottom of the image. In result, rolling buffer will always correctly render all colors of all frames, but Red, Green and Blue colors will be rendered in different order for different horizontal bands of the image. This leads to a new variation of the Rainbow Effect (RBE) in the optical cortex of sensitive viewers, which is seen as colorful edges on horizontally or vertically moving objects in the video. This effect is even more pronounced for 4k videos because instead of 3 sequential passes to render a frame, 4k requires 12 passes. With RBE-Reduction methods, even more passes may be used.

XGIMI has annunced to minimize/solve this rolling-buffer "color-tearing" / "screen-tearing" through a firmware upgrade on H20, and it is assumed (TBD), that FCS firmware on TN also resolves this issue ([Yoyo](https://www.avsforum.com/posts/64560061/)): "We have successfully resolved the screen tearing issue, ensuring a smooth, seamless visual experience across all content sources".

#### Tearing / Color fringing

[Capek](https://www.avsforum.com/posts/64566961/) summary of viewing experience comparison TNM vs. H20 for the roling-buffer introduced color tearing/fringing issues.

### Dual Iris

TN includes a dual mechanical iris system, whereas H20 did have no iris. One iris is between the laser module and the DMD, the other iris is between the DMD and the screen. 

The iris' can be configured statically for one out of five aperture steps. Each further step closes the iris' a bit more, therefore increasing contract because of the reduction in stray light, while simultaneously reducing brightness. Alternative, the iris can be set to dynamic, in which case it will dynamically open and close at the speed of msec based on image analysis.

This ... "Dual Iris system has been developed  to deliver significantly improved black-level performance compared with conventional single-iris solutions. By using two independently controlled irises, the system enables more precise stray-light control, minimizing unwanted light leakage and achieving additional contrast enhancement. In addition, a finely tuned Dynamic Iris mode and an enhanced DBLE algorithm further optimize real-time light modulation. Through coordinated hardware and software control, black levels are significantly deepened while preserving highlight integrity and image stability." [Yoyo](https://www.avsforum.com/posts/64560061/).

## Laser brightness

Laser brightness can be configured for a value from 1..10 as well as one additional power boost.

Brightness may be limited on higher f-stop settings, such as f7 may limit brightness to 7 to protect the aperture from overheating [Lawguy](https://www.avsforum.com/posts/64563223/).
## Video

### 3D Support

Full resolution (1920x1080) Top-and-Bottom, Side-by-Side, and Frame Packing formats are supported. ([Yoyo](https://www.avsforum.com/posts/64560061/)). 

RBE reduction is supported in conjunction with 3D playback [Yoyo](https://www.avsforum.com/posts/64561440/).

At FCS, 3D decoding needs to be configured explicitly (as on H20), but only with options Top-and-Bottom or Side-by-Side. Frame Packing is recognized (automatically), when Top-and-Bottom is configured (Assumption from ([Yoyo](https://www.avsforum.com/posts/64560061/). Verification TBD.

Automatic recognition of 3D video signal and switching is planned ([userjot](https://xgimi.userjot.com/board/p/automatic-3d-formats-detection)).

Note that HDMI1.4b, which specified the 3D video formats to be supported for TV 3D and Blu Ray 3D does only mandate FullHD 3D, 1920x1080@24fps for Blu ray and Half HD Side-By-Side (960x1080@60fps) and Half HD Top-And-Bottom (1920x540@60fps). 

On H20, all three formats, Frame-Packed (FP), Top-And-Bottom (TAB) and Side-By-Side (SBS) are supported at 60fps and full HD resolution (1920x1080). Up to 60fps at FullHD resolution specifically enabled stereoscopic 3D gaming (where 24fps is too low for fluid game play). This still is TBD tested on TN.

## Common Specs

* Lens memory, via future OTA update ((Yoyo)[https://www.avsforum.com/posts/64560088/])

* Anti-RBE with lower (dithering) noise than on Valerion Max ([XGIMI Yoyo](https://www.avsforum.com/posts/64560100/)

* 24fps play back from 60fps via frame-blending: A,A,A+B,B,B - as on H20 series. Reduction of XPR refresh rate to 192Hz under discussion [XGIMI Yoyo](https://www.avsforum.com/posts/64560065/).

* AOSP Android TV 14. No media player / apps integrated, but apps can be installed via USB stick. Hopefully great for automation tasks [https://www.avsforum.com/posts/64560039/](XGIMI Yoyo).

* The TITAN Black models support adaptive ambient light output, meaning they are equipped with an ambient light sensor that automatically adjusts the brightness according to the environment. [Crazykingpin](https://www.avsforum.com/posts/64549745/). 

* DBLE can be activated at all brightness levels, from 1 to 10 [Crazykingpin](https://www.avsforum.com/posts/64549745/). On H20, DBLE forced brightness level 10.

* TITAN Black series has undergone SGS testing for low speckle and low chromatic aberration., reaching A+ level [Crazykingpin](https://www.avsforum.com/posts/64549745/).

## Mechanical

* The desk stand are removable. However, when placing the projector on a table, the stand must be installed to ensure proper airflow through the bottom vents. ([XGIMI Yoyo](https://www.avsforum.com/posts/64560102/))

* Proprietary mount interface, not compatible with JVC Chief RPMA-281 ([XGIMI Yoyo](https://www.avsforum.com/posts/64560101/))

## Electrical

### Power Brick

Power brick is 
[[ 54V, 360W |https://www.avsforum.com/posts/64554638/ ]].
DC barrel connector is likely the same as Valerion Visionmaster series, DC7909 - outer diameter 7.9mm, inner pin 0.9mm. Length of cable from power brick to projector
is [[ 120 cm | https://www.avsforum.com/posts/64555930/ ]].

# Measurements

## Contrast

### Contrast versus laser brightness

Brightness brightness and contrast at F2 (brightest iris setting) for different laser brightness settings, 10...1:

![](https://www.avsforum.com/attachments/1776582862592-png.3901038/) From [@alexlucianobrancale](https://www.avsforum.com/posts/64567749/).

If brightness 10 is 100% brightness, it linearly goes down to 37% at brightness 1. Contrast stays very much the same across that whole brightness range. Therefore the TNM does allow to be tuned down from its max brightness  when needed for smaller screens without loss of contrast.

### Contrast versus Iris and Zoom setting

The above contrast versus brightness gives pretty much the worst possible contrast because it uses the highest aperture (most open iris). The following table shows how contrast increases with higher apertures as well when adding dynamic iris and DBLE settings:

![](https://www.avsforum.com/attachments/1776688732086-jpeg.3901507) From [@alexlucianobrancale](https://www.avsforum.com/posts/64569443/).

### Contrast at different ADL levels

A measurement of the contrast of the TNM at different Average Display Luminance (ADL) was done by @realHcD. It is using the likely best setting of the TNM, dynamic iris:

![TNM contrast for various ADL levels](https://www.avsforum.com/attachments/1776515183247-png.3900629/) From [realHcD](https://www.avsforum.com/posts/64566653/).

Black Lux at higher ADL increases because of stray light within the TNM optical engine (assuming the elaborate setup did manage to eliminate all room reflections). 

# Comparisons

## To Epson QB1000

From [[alexlucianobranca|https://www.avsforum.com/posts/64555945/]]: Benefits of TNM over QB1000:

- DCI-P3 coverage
- Rec. 2020 coverage
- 3,300–3,500 ANSI lumens in F3 mode and 3,500–4,000 contrast (on/off)
- 3D
- Low noise at maximum laser power (32 dB)
- Improved perceived resolution thanks to DLP technology

Brightness and contrast of QB1000 likely not better: The 3000-lumen rating for the QB1000 is an optimistic estimate; in natural mode, it should reach around 2500–2700 lumens depending on whether it’s set to tele or wide. Contrast varies similarly, ranging from 4000 to 7000 depending on the setting.
 
# Reviews

## [Alex Luciano Brancale - preview](https://alexlucianobrancale.wordpress.com)

## [My Projector Tech Place](https://www.youtube.com/@MyProjectorTech) (@LawGuy) 

### [XGIMI Titan Max -- Home Theater AND Lifestyle Projector](https://www.youtube.com/watch?v=1_FM-xL8Qyc) (04/13/2026)

### [XGIMI Titan Noir Versus Hisense C5 (XR10) -- Dynamic Contrast Battle](https://www.youtube.com/watch?v=Kf-zewsM4Z4)

## [[Benji TV | https://www.youtube.com/watch?v=GkKtTf-xAPI]] 04/09/2026

French, but you can use youtube CC subtitle translation into your language of choice.

Show and comparison of Titan Noir Max (TNM) projected onto 100" ALR (ORAY) screen versus 65" OLED TV, including 400 nits (OLED) vs 500 nits (TNM). Comparison against Horizon 20 Max (H20M), better tone-mapping/better detail, higher contrast in film mode: 1427:1 (H20M) vs. 2005:1 (TNM), max brightness 3400 lumen (H20M) vs. 4300 lumen (TNM) in film mode. Use of dynamic iris with contrast going up to 1:4500 and brightness down to 2837 lumen (still brighter than H20M). Measured 99.5% DCI-P3 (H20M and TNM) and 95.8% BT.2020 (H20M) versus 98.5% BT.2020 (TNM). Need to manually enable Dynamic Tone Mapping for HDR (DTM) and color space to DCI-P3 for best original colors. Discusses gaming latency and HDR/SDR setting quirks. Mentions speckle and RBE and not yet persuaded by (not finished) anti-RBE mode as he claims it creates moiree effects and he prefers RBE over that.

Highly recommends the TNM.

## [[mondoprojos.fr|https://www.mondoprojos.fr/2026/04/03/test-xgimi-titan-noir-max/]] 04/03/2026
 
Explains new SST DMD chip used in Titan Noir Max (TNM) versus prior TRP generation, ...

## [all things tech - preliminary](https://www.youtube.com/watch?v=FSeVsTvItgI)

# Feature requests

XGIMI is using [xgimi.userjot.com](https://xgimi.userjot.com) to collect user wishes for features.

# Possible Issues

## [Color Fading]([Archaea](https://www.avsforum.com/posts/64559514/))

Concern that saturated colors may be faded down in color contrast over a period of 10..15 seconds.
See also: https://www.avsforum.com/posts/64560337/. Concern was originally against Titan (not Titan Noir). Reviewers could not confirm concern - Titan Noir does not seem to suffer from it ([https://www.avsforum.com/posts/64562604/]).

## Thermal throttling

Will TNM throttle / lower laser power when it overheats ? Is there any diagnostics for it ? Overheating could for example happen if it' set up with insufficient ventilation space.

# Open Questions

* What are the minimum necessary spaces for ventilation ?

* Does TNM automatically set color space based on received HDR signal, e.g.: try "Avatar" (true Rec.2020 color space) versus other UHD videos. Color space should automatically be set.

* Noise levels at different brightnesses [[https://www.avsforum.com/posts/64567753/]].

* List EDID from projector via OSMC Vero V.