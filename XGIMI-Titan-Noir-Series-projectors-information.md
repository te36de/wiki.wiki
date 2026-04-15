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

### Lens Shift

Vertical ±130%, Horizontal ±50% ([XGIMI Yoyo](https://www.avsforum.com/posts/64560078/))

In comparison, H20 series: Vertical ±120%, Horizontal ±45% ([us.xgimi.com](https://us.xgimi.com/pages/horizon-20-max))

Clarification of Parameter Definitions

- Horizontal Lens Shift: 
The advertised value of 50% represents the total horizontal movement range relative to the screen width. In practice, this allows the image to be shifted approximately 25% to the left and 25% to the right from the optical center position.

- Vertical Lens Shift: 
The same logic applies vertically. The default lens position is defined as 100%, allowing for an additional 30% upward shift and up to 130% downward shift relative to the image height.

### Digital Mirror Engine

TN series uses the new, Texas Instruments (TI) so-called 'SST' Digital Mirror Device (DMD) chip, whereas H20 still uses the older 'TRP' DMD chip generation. SST is designed to support higher brightness (better heat dissipation). SST is also designed to allow for the optical engine to better disperse of stray light and thus have improved contrast. SST also as a somewhat smaller border around the mirrors and should thus result in lower Screen Door Effect (SDE) than TRP.

Like XXX

## Video

### 3D Support

Full resolution (1920x1080) Top-and-Bottom, Side-by-Side, and Frame Packing formats are supported. ([Yoyo](https://www.avsforum.com/posts/64560061/)). 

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

## Possible Issues

### [Color Fading]([Archaea](https://www.avsforum.com/posts/64559514/)

Concern that saturated colors may be faded down in color contrast over a period of 10..15 seconds. 

## Reviews

### [My Projector Tech Place](https://www.youtube.com/@MyProjectorTech) (@LawGuy) 

#### [XGIMI Titan Max -- Home Theater AND Lifestyle Projector](https://www.youtube.com/watch?v=1_FM-xL8Qyc) (04/13/2026)
#### [XGIMI Titan Noir Versus Hisense C5 (XR10) -- Dynamic Contrast Battle](https://www.youtube.com/watch?v=Kf-zewsM4Z4)

### [[Benji TV | https://www.youtube.com/watch?v=GkKtTf-xAPI]] 04/09/2026

French, but you can use youtube CC subtitle translation into your language of choice.

Show and comparison of Titan Noir Max (TNM) projected onto 100" ALR (ORAY) screen versus 65" OLED TV, including 400 nits (OLED) vs 500 nits (TNM). Comparison against Horizon 20 Max (H20M), better tone-mapping/better detail, higher contrast in film mode: 1427:1 (H20M) vs. 2005:1 (TNM), max brightness 3400 lumen (H20M) vs. 4300 lumen (TNM) in film mode. Use of dynamic iris with contrast going up to 1:4500 and brightness down to 2837 lumen (still brighter than H20M). Measured 99.5% DCI-P3 (H20M and TNM) and 95.8% BT.2020 (H20M) versus 98.5% BT.2020 (TNM). Need to manually enable Dynamic Tone Mapping for HDR (DTM) and color space to DCI-P3 for best original colors. Discusses gaming latency and HDR/SDR setting quirks. Mentions speckle and RBE and not yet persuaded by (not finished) anti-RBE mode as he claims it creates moiree effects and he prefers RBE over that.

Highly recommends the TNM.

## [[mondoprojos.fr|https://www.mondoprojos.fr/2026/04/03/test-xgimi-titan-noir-max/]] 04/03/2026
 
Explains new SST DMD chip used in Titan Noir Max (TNM) versus prior TRP generation, ...

## [all things tech - preliminary | https://www.youtube.com/watch?v=FSeVsTvItgI]]