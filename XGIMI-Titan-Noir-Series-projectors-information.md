# Disclaimer

The information on this page is primarily collected from information taken from AVSforum discussions or reviews. All such information is attributed with their source. Information not attribu4 ted is contributed by the authors of this article. You are welcome to help improve this documents content. You can leave issues in the wiki or ask to be added as a contributor to the repo/wiki (@te36 on AVSforum).

# Specs

## Models

Like the prior XGIMI Horizon 20 (H20) series, the Titan Noir (TN) series of products has three models: The Titan Noir (TNB - base model), the Titan Noir Pro (TNP)  and the Titan Noir Max (TNM).

The only difference between these three models are 

* The number of lasers, impacting brightness, contrast and power consumption.
* The quality of the optics, Pro and Max have the same higher quality "red ring" optics.
* The price.

## Optics

### Lasers

Titan Noir series projectors have an RGB laser engine with the number of laser modules depending on the model.

* Number of RGB laser modules: 30 (Base), 40 (Pro), 50 (Max).
* ISO brightness: 4800, (Base) 6000 (Pro), 7000 (Max).
* native contrast of 7000:1 (Base), 8000:1 (Pro), 10,000:1 (Max)

Numbers from xgimi.com.

#### Laser brightness

Laser brightness can be configured for a value from 1..10 as well as one additional power boost level.

Brightness may be limited on higher f-stop settings of the dual iris. Higher aperture setting such as f7 may limit brightness to 7, likely to protect the aperture from overheating [Lawguy](https://www.avsforum.com/posts/64563223/).

With DBLE enabled, laser brightness can only be configured at f-stops up to and including 4.0, but not for higher f-stop or dynamic iris [FenceMan](https://www.avsforum.com/posts/64570979/).

#### Speckle reduction

"A multi-wavelength laser array, half-wave plate, static diffuser, and dynamic diffuser (LSR) work together to reduce speckle through four approaches: spectral broadening, polarization control, static scattering, and dynamic scattering. The system has passed SGS Low Speckle and Low Color Fringing (chromatic abberation) A+ certification tests. (Certification numbers will be updated at a later stage)" [Yoyo](https://www.avsforum.com/goto/post?id=64573565).

### Optical Engine

The optical engine and lens assembly are sealed. This effectively prevents dust ingress and ensures long-term image stability without maintenance concerns. [Yoyo](https://www.avsforum.com/posts/64560061/).

Projectors without sealed optical engines can have for example problems with dust settling on internal optical parts causing irreparable "dust blobs" visible on screen ([Epson Dust Blob removal](https://www.avsforum.com/threads/dust-blob-removal-for-epson-4000-4010-4040-4050-5040-5050-6040-6050.3268851)). 

#### Lenses

Titan Noir Pro and Titan Noir Max have so-called "red ring" optical elements (lenses) that XGIMI claims to have better resolution, e.g.: are sharper than the optics on the Titan Noir (base model). In a comparison of H20 base, pro and max which have the same type of optical differentiation, [The Hook Up](https://www.youtube.com/thehookup) calls those (H20 series) red ring lenses "a significant upgrade over the H20 base - these are noticeably sharper" ([[https://youtu.be/1bgx841ENRc?t=52]]). No explicit comparative measurements for TN models of those lenses are known at the time of this writing.

#### Zoom

TN has much larger throw ratio: 0.98:1 - 2.00:1, compared to 1.2:1 – 1.5:1 for the H20 series, allowing for much more flexible positioning.

The specified throw ratio was confirmed by [Alex Luxia Brancale](https://alexlucianobrancale.wordpress.com) in his preview. The following image is also from his preview.

![Titan Noir Zoom image from Alex Lucia Brancale](https://alexlucianobrancale.wordpress.com/wp-content/uploads/2026/04/distanza.png)

#### Lens Shift Range

Vertical lens shift range: 130%, horizontal shift range: 50%. Improved from 120%, 45% on H20 series ([us.xgimi.com](https://us.xgimi.com/pages/horizon-20-max)).

For example, for a 120" 16:9 screen, the height is ~ 149.5 cm. 149.5 * 130% = 194.26 cm. In the highest setting of the vertical lens shift, the image is 194.26 cm higher up on the wall than in the lowest setting. 

This maximum vertical lens shift range is only possible without horizontal lens shift. Likewise, the maximum horizontal lens shift is only possible with no vertical lens shift. In the "no" vertical and horizontal lens shift position, the image is centered on the lens. See below for the exact position of the lens on the case.

When using both vertical and horizontal lens shift, the sum of both is simply limited so that the image still i within the space of the circular lens. This is common to how all projectors handle lens shift. Horizontal lens shift is always percentage wise because the image is 16:9: The image takes up more horizontal lens space than vertical.

Note that XGIMI is reporting this lens shift range as ±130%, Horizontal ±50%  - with ±!([Yoyo](https://www.avsforum.com/posts/64560078/). 

This (±) way to specify lens shift by XGIMI is inconsistent with how other manufacturers are using the ±% terminology. For those other manufacturers like Epson, Sony or JVC, a lens shift of ±100% is a lens shift range of 200%. Unfortunately, Valerion seemingly started toreporting the lens shift range as ±%, which is likely why XGIMI is following suit, so both XGIMI/Valerion official  ±N% numbers must be divided by 2 before being compaarable by those of other manufacturers. This has (at the time of writing this) happened for example for Valerion projectors on projectorcentral, but not for XGIMI TNM.

TNM lens shift calculator, see also [this post](https://www.avsforum.com/posts/64563053/).

#### Digital Mirror Engine

TN series uses the new, Texas Instruments (TI) so-called 'SST' generation Digital Mirror Device (DMD) chip (0.47"), whereas H20 still uses the older 'TRP' DMD chip generation. SST is designed to support higher brightness through better heat dissipation (up to 7000 lumens according to TI, so TNM uses the maximum lumens supported by its DMD).

SST is also designed to allow for the optical engine to better disperse of stray light and thus have improved contrast. SST also has a somewhat smaller border around the mirrors and should thus result in lower Screen Door Effect (SDE) than TRP.

The SST DMD still has the 
DLP signature' 'overscan area' around the active DMD on-screen area, no change from TRP DMD - [FenceMan](https://www.avsforum.com/posts/64563323/). Also from [realHcD](https://www.avsforum.com/posts/64570962/).

### Dual Iris

TN includes a dual mechanical iris system, whereas H20 did have no iris. One iris is between the laser module and the DMD, the other iris is between the DMD and the screen. 

The iris' can be configured statically for one out of five aperture steps. Each further step closes the iris' a bit more, therefore increasing contract because of the reduction in stray light, while simultaneously reducing brightness. Alternative, the iris can be set to dynamic, in which case it will dynamically open and close at the speed of msec based on image analysis.

This ... "Dual Iris system has been developed  to deliver significantly improved black-level performance compared with conventional single-iris solutions. By using two independently controlled irises, the system enables more precise stray-light control, minimizing unwanted light leakage and achieving additional contrast enhancement. In addition, a finely tuned Dynamic Iris mode and an enhanced DBLE algorithm further optimize real-time light modulation. Through coordinated hardware and software control, black levels are significantly deepened while preserving highlight integrity and image stability." [Yoyo](https://www.avsforum.com/posts/64560061/).

The dual iris can be manually set to a fixed aperture of f/2.0, f/3.0, f/4.0, f/5.5 or f/7.0. In f/2.0, the brightness is highest, but contrast is lowest. In f/7.0, brightness is lowest and contrast highest. See measurement section below. 

In addition to fixed iris settings, there is a dynamic iris setting option in which the projector will automatically adjust the iris between f/3.0 and f/5.5 based on image brightness: for brighter image content, the iris will be opened towards f/3.0, for darker content, it will be closed down towards f/5.5. Upon changes of image brightness, the dynamic iris transition time is about 1.3 seconds [XGIMI Tech](https://www.avsforum.com/posts/64575119/).

All iris settings can be combined with DBLE (Dynamic Black Level Enhancement), further increasing contrast.

### Electronics

#### DLPC, rolling buffer

Like H20, TN uses a new TI DLP Controller (DLPC) chip from the 84x5 series. It should be the 8455 because that is the only one supporting the SST DMD. It relies on the use of rolling-buffer as opposed to double buffer and buffer flipping on the prior DLPC chips from TI. For TRP DMD chips, the use of this new, rolling-buffer DLPC was optional, Valerion Max uses a traditional DLPC, H20 introduced the the rolling-buffer DLPC. For SST DMD chips, TI seems to only support rolling-buffer DLPC though.

Rolling buffer is the method by which especially gaming LCD achieve lowest latency. The display is updated line-by-line sequentially from the rolling buffer, lagging often only a few lines the just arriving HDMI signal of the same frequency. Latency can therefore be reduced from the frame interval (such as 16.6msec for a 60fps video signal) to as low as 1 msec.

For DLP systems, the use of a rolling buffer causes new challenges because unlike LCD, DLP renders the colors of each pixel not simultaneously, but sequentially. Instead of rendering the image at the same speed as the arriving HDMI signal, the DLP renders for example with three times the speed, first Red, then Green, then Blue. In result, when Red is rendered, the simple rolling buffer would still have the 'old' frame (1), when Green is rendered, the rolling buffer would only be partially filled with the new frame (2), and only when blue is rendered would the new frame (2) be in the rolling buffer. When the the next frame (3) arrives from HDMI, the rendering of Red and Green would finally render the missing lines for red and green of frame (2) on the bottom of the image. In result, rolling buffer will always correctly render all colors of all frames, but Red, Green and Blue colors will be rendered in different order for different horizontal bands of the image. This leads to a new variation of the Rainbow Effect (RBE) in the optical cortex of sensitive viewers, which is seen as colorful edges on horizontally or vertically moving objects in the video. This effect is even more pronounced for 4k videos because instead of 3 sequential passes to render a frame, 4k requires 12 passes. With RBE-Reduction methods, even more passes may be used.

XGIMI has annunced to minimize/solve this rolling-buffer "color-tearing" / "screen-tearing" through a firmware upgrade on H20, and it is assumed (TBD), that FCS firmware on TN also resolves this issue ([Yoyo](https://www.avsforum.com/posts/64560061/)): "We have successfully resolved the screen tearing issue, ensuring a smooth, seamless visual experience across all content sources".

#### Tearing / Color fringing because of rolling buffers

[Capek](https://www.avsforum.com/posts/64566961/) summary of viewing experience comparison TNM vs. H20 for the roling-buffer introduced color tearing/fringing issues.

### Dual Iris

TN includes a dual mechanical iris system, whereas H20 did have no iris. One iris is between the laser module and the DMD, the other iris is between the DMD and the screen. 

The iris' can be configured statically for one out of five aperture steps. Each further step closes the iris' a bit more, therefore increasing contract because of the reduction in stray light, while simultaneously reducing brightness. Alternative, the iris can be set to dynamic, in which case it will dynamically open and close at the speed of msec based on image analysis.

This ... "Dual Iris system has been developed  to deliver significantly improved black-level performance compared with conventional single-iris solutions. By using two independently controlled irises, the system enables more precise stray-light control, minimizing unwanted light leakage and achieving additional contrast enhancement. In addition, a finely tuned Dynamic Iris mode and an enhanced DBLE algorithm further optimize real-time light modulation. Through coordinated hardware and software control, black levels are significantly deepened while preserving highlight integrity and image stability." [Yoyo](https://www.avsforum.com/posts/64560061/).

### X-Vision Chip

The TN series projectors employ the XGIMI XV (X-Vision) chip for features such as likely dynamic tone mapping, between MediaTek SoC and DLPC chip. The X-Vision chip is likely the Titan2-PG2T160H - see [[https://www.pangomicro.com/product/titan_family/194.html]] as seen from TN firmware update files.

### Audio

Of the three HDMI ports on the TN, HDMI port 1 support eARC, so it can pass through audio from  one of the two other HDMI ports (or built in Media Player app) to an Audio Video Receiver (AVR) or speaker system with HDMI. This setup is especially useful when the video signal of a source has more video functionality such as higher resolution, VRR or ALLM which are supported by the TN, but not the AVR. Typically, game consoles likely have these features and do benefit from being directly connected to the TN if the AVR can not pass through all these features.

For (e)ARC to work, CEC control has to be enabled in the TN configuration.

TN has build-in 2 x 12W Harman Kardon speakers. These are automatically used when (e)ARC is used but the audio sink (AVR) is switched off.

(e)ARC supports passthrough of all compressed/uncompressed audio formats including Dolby Atmos. The built-in audio-decoder for the internal speakers and/or bluetooth audio does not support decoding of Dolby Atmos.

TN has optical audio input.

## Video processing

### HDMI ports

XGIMI Titan Noir has 3 HDMI ports. Their speeds are supporting up to 4k@60 and 1080p@240, so they require olnly HDMI 2.0 speed cables (18Gbps). However, several HDMI 2.1 features are supported/used by TN projectors:

* VRR (Variable Refresh Rate)
* ALLM (Auto Low Latency Mode)
* eARC (on HDMI 1 only)

From [FAQ](https://helpcenter.xgimi.com/hc/en-gb/articles/56616806687641-Does-the-TITAN-Noir-Series-support-HDMI-2-1).

Note that [xfsbikerhcjcx](https://www.avsforum.com/posts/64574649/) reports: "HDMI 3 is definitely 2.1, 444 12bit RGB 4k/60hz would not be possible otherwise. Not sure about the eARC HDMI 1 port." - so TN may support more than what is promised by XGIMI.

### Auto-aspect lens switching

As of 04/2026, XGIMI seems to have planned the feature that the TN projectors should be able to automatically zoom between a 16:9 and 21:9 setup based on the aspect ratio of the received video signal [NeeNee5157](https://www.avsforum.com/posts/64574743/).

### Anamorphic lens support

XGIMI has no plans to support firmware extensions for anamorphic lens (anamorphic aspect ratio) (ENOREF), but at least on user has managed to use the TNM together with a video pre-processor and anamophic lens to make it work [[RapalloAV](https://www.avsforum.com/members/rapalloav.7932201/)](https://www.avsforum.com/posts/64574565/).

### Frame rate support

TN operates normally in 60fps for 4k content and at 240fps for 1080p content.

Initial firmware did support frame-blending for 24fps support like H20 series. Currently, work is ongoing to support native 24fps as well as 50fps [[xfsbikerhcjcx](https://www.avsforum.com/posts/64574456/).

### Color processing

#### Metamerism versus White Point

"RGB triple-laser systems can exhibit metamerism (color mismatch under the same D65 standard). As a result, even when calibrated to D65 under the CIE 1931 2° standard (0.3127, 0.3290), the perceived white point may appear slightly cyan-tinted to the human eye, which can be less natural in viewing experience. To address this, we also provide an additional white point option that is better aligned with human visual perception. In the system settings, this is labeled as “Movie (0.314, 0.314)” (Yoyo)[https://www.avsforum.com/posts/64575289/].

This seems to to the Professional Setings -> Color Temperature -> Movie setting [Lawguy](https://www.avsforum.com/posts/64579356/).

#### HDR Dynamic Tone Mapping

TNM support Dynamic Tone Mapping (DTM) as a feature that can be enabled for HDR content. Its tone mapping needs to know the screen size and gain to optimally map the tone. [Javs](https://www.avsforum.com/posts/64579378/) has provided some example images and how DTM changes for different screen sizes and gains.

### 3D Support

Full resolution (1920x1080) Top-and-Bottom, Side-by-Side, and Frame Packing formats are supported. ([Yoyo](https://www.avsforum.com/posts/64560061/)). 

RBE reduction is supported in conjunction with 3D playback [Yoyo](https://www.avsforum.com/posts/64561440/).

At FCS, 3D decoding needs to be configured explicitly (as on H20), but only with options Top-and-Bottom or Side-by-Side. Frame Packing is recognized (automatically), when Top-and-Bottom is configured (Assumption from [Yoyo](https://www.avsforum.com/posts/64560061/). Verification TBD.

Automatic recognition of 3D video signal and switching is planned ([userjot](https://xgimi.userjot.com/board/p/automatic-3d-formats-detection)).

Note that HDMI1.4b, which specified the 3D video formats to be supported for TV 3D and Blu Ray 3D does only mandate FullHD 3D, 1920x1080@24fps for Blu ray and Half HD Side-By-Side (960x1080@60fps) and Half HD Top-And-Bottom (1920x540@60fps). 

On H20, all three formats, Frame-Packed (FP), Top-And-Bottom (TAB) and Side-By-Side (SBS) are supported at 60fps and full HD resolution (1920x1080). Up to 60fps at FullHD resolution specifically enabled stereoscopic 3D gaming (where 24fps is too low for fluid game play). This still is TBD tested on TN.

#### Passive 3D

"Our projector is not designed to support passive 3D setups, and the light it emits does not have a polarized output" [Yoyo](https://www.avsforum.com/posts/64575153/).

## Remote control

#### Bluetooth

TN can be paired with additional Bluetooth remotes beside its original one. For example, a Sofabaton U2 can be paired with it, which is a programmable remote control supporting programmable bluetooth. However no one seem to have figured out if/how one could power-on the TN from such a third-party bluetooth remote.

[Mevlock](https://www.avsforum.com/posts/64589529/) points to the github repo [[https://github.com/manymuch/Xgimi-4-Home-Assistant]] with code to send bluetooth messages to XGIMI projectors and explanations how to extract the necessary device specific token information from snooping on messages between the original remote and the projector. This should allow to power on the TN projector via bluetooth from such an implementation.

#### RS232

TN will recognize an RS232/USB adapter when connected to one of its USB ports and then offer remote control via the serial port [RS232 control](https://helpcenter.xgimi.com/hc/en-gb/articles/56722563145369-How-do-I-use-RS232-control-on-the-TITAN-Noir-Series-projector). Note that the command set also supports reading temperature warnings from the projector.

Note that the TN GUI actually brings up a warning that the RS232 functionality reqiures an official XGIMi RS232 adapter. Yet so far, there does not seem to be any such official XGMI adapter:

![](https://www.avsforum.com/attachments/1777652798889-png.3907107) From realHcD.

TBD: Can not get the projector to keep powering USB ports when switched off, even though RS232 functionality is enabled (V.1.0.56, 04/24/2026). But that does not seem to be a problem...

[realHcD](https://www.avsforum.com/posts/64587531/) describes a working solution to remotely control the TNM via RS232 using two USB/RS232 adapters connected with a null-model RS232 cable. This includes working powering on of the TNM. [Post with link to source code](https://www.avsforum.com/posts/64587574/).

[te36](https://www.avsforum.com/posts/64604160/) describes the USB VID/PID of two working USB adapters and one that does not work.

#### CEC

TN supports [CEC](https://helpcenter.xgimi.com/hc/en-gb/articles/56618294024473-How-do-I-enable-HDMI-CEC-on-the-TITAN-Noir-Series-projector).

A CEC dongle with WiFi such as [SLWF-08](https://smartlight.me/smart-home-devices/wifi-devices/slwf-08-controller) connected to a HDMI port of the TN projector can potentially be used to overcome the problems of powering on the TN from serial connection [Mevlock](https://www.avsforum.com/posts/64598097/).

## Other Specs

* Lens memory, via future OTA update - [Yoyo](https://www.avsforum.com/posts/64560088/).

* Anti-RBE with lower (dithering) noise than on Valerion Max ([XGIMI Yoyo](https://www.avsforum.com/posts/64560100/)

* AOSP Android TV 14. No media player / apps integrated, but apps can be installed via USB stick. Hopefully great for automation tasks [Yoyo](https://www.avsforum.com/posts/64560039/). Note that this option (to install apk files) seems to have been withdrawn by XGIMI (no source), but it currently does not seem to work.

* The TITAN Black models support adaptive ambient light output, meaning they are equipped with an ambient light sensor that automatically adjusts the brightness according to the environment. [Crazykingpin](https://www.avsforum.com/posts/64549745/). 

* DBLE can be activated at all brightness levels, from 1 to 10 [Crazykingpin](https://www.avsforum.com/posts/64549745/). On H20, DBLE forced brightness level 10.

## Mechanical

### Variants

"We will have a wood-finished version in Germany as an offline channel-specific version. However, that's not going to be an ideal method for US consumers. But don't be surprised if you see someone carrying that version later." [NeeNee5157](https://www.avsforum.com/posts/64574759/)

"China will have its own version with a similar look. However, none of the Chinese versions will work outside the China mainland." [NeeNee5157](https://www.avsforum.com/posts/64574763/).

### Dimensions from front

![](https://www.avsforum.com/attachments/measurement-jpg.3909046/) from [Yoyo](https://www.avsforum.com/posts/64596185/)

See also diagram from [Mevlock](https://www.avsforum.com/posts/64593772/)

### Ceiling mounting 

For ceiling mounting, you have to unscrew the two 'feet' constructs and attach the ceiling mount to those four screw holes. They are screwed by four M6x25 screws [realHcD](https://www.avsforum.com/posts/64582942/).

TN has a proprietary mount interface, not compatible with JVC Chief RPMA-281 ([XGIMI Yoyo](https://www.avsforum.com/posts/64560101/)). This is because there is an exhaust fan at the bottom, and typical diagonal ceiling mount bars may cover too much of that fan to provide sufficient ventilation to the TN.

[grendelrt](https://www.avsforum.com/posts/64574831/) posted a photo of the TNM bottom with measurements for the positions of the screw holes. Note that the internal fan is in the bottom left.

![](https://www.avsforum.com/attachments/93217-jpg.3906472) More detailled measurements of the bottom of TNM from [alexlucianobranca](https://www.avsforum.com/posts/64587455/).

[SLC1989](https://www.avsforum.com/posts/64579364/) posted dimensions of official XGIMI ceiling mount for TN.

[wireburn](https://www.avsforum.com/posts/64591303/) developed a 3D model for a custom mount that is flat on the projector and has a single center screw hole.

### Air flow and projector placement

[Rojolo](https://www.avsforum.com/posts/64569966/) reports the following information about air flow and projector placement from XGIMI support (now also an official [FAQ](https://helpcenter.xgimi.com/hc/en-gb/articles/56723297298329-What-are-the-ventilation-and-installation-requirements-of-the-TITAN-Noir-Series):

![](https://www.avsforum.com/attachments/xgimi-jpg.3901668/)

* Air intake: top and rear
* Air exhaust: bottom
* Leave 10–15 cm (4–6 inches) of space behind the projector
* Place in a well-ventilated area
* Do NOT install in enclosed spaces (e.g., cabinets)

In addition:

* The desk stand are removable. However, when placing the projector on a table, the stand must be installed to ensure proper airflow through the bottom vents. ([XGIMI Yoyo](https://www.avsforum.com/posts/64560102/))

* [Yoyo](https://www.avsforum.com/posts/64554052/) says: "The decorative openings on the top panel also contribute partially to air intake, further supporting overall cooling efficiency.". [JonnyVee](https://www.avsforum.com/posts/64573051/) says "when looking through the opening (of the top panel opening) its completely blocked by the HDMI board. An inch of clearance will be fine".  Therefore, it may be a good option to put the TN upside down on a table with just some sufficient distance feets, therefore levering also natural convection - as long as rear air intake and then top air exhaust have both enough clearance.

Further discussions about likely air flow from [Guy_Kuo/te36](https://www.avsforum.com/posts/64596176/):

![](https://www.avsforum.com/attachments/xgimi-cooling-system-fixed-jpeg.3909044)

## Electrical

Power brick is 
[[ 54V, 360W |https://www.avsforum.com/posts/64554638/ ]].

DC barrel connector is the same as Valerion Visionmaster series, informally called DC7909: 7.9 mm × 5.5 mm (outer diameter × inner diameter), with a 0.9 mm center pin [Yoyo](https://www.avsforum.com/posts/64570617/). Unfortunately, XGIMI currently does not officially support third party extension cables. 

Note that this non-support is unlike Valerion, which is permitting this, as long as it is AWG14 or better: [Valerion Support](https://support.valerion.com/hc/en-us/articles/14054262436239-Can-I-use-a-power-extension-cable). 

Some considerations: Valerion Max power supply is 36V, 5A, so the theoretical power consumption - and hence current and voltage drop of TNM's 360W power supply is slightly higher - 6.6A. But it is also not specified by XGIMI, what voltage drop is permissible. 

Length of cable from power brick to projector is [[ 120 cm | https://www.avsforum.com/posts/64555930/ ]].

## Support and Warranty

Four year support cycle for firmware [XGIMI Tech](https://www.avsforum.com/posts/64575145/).

[For Kickstarter purchases] "XGIMI offers a 2-year warranty for the Titan Noir Series, covering defects in materials and workmanship under normal use. The warranty period starts from the original purchase date (or longer if required by local laws). To ensure your warranty coverage, we recommend registering your product as soon as you receive it via our Warranty Registration page. We are committed to supporting our customers and will continue to provide assistance throughout your product’s lifecycle. Our after-sales service includes technical support, mail-in service options where applicable, and other solutions to help resolve any issues you may encounter. If you need help with a warranty claim or have any questions, please feel free to contact us at [advanced-support@xgimi.com](mailto:advanced-support@xgimi.com)." [Yoyo](https://www.avsforum.com/posts/64575193/)

# Physical Setup

## Air Circulation

Please refer to the physical specification section for the clearance required by the projector to have enough air circulation. You can also always check the temperature reported by the projector to see if it's operating normally: "General"->"About"->"Device Information"->"Temperature". Good temperatures are between 32C and 44C (TBD: guessing from some measured temperatures).

## eARC

HDMI 1 input supports (e)ARC. If you have an AVR, you should connect it to HDMI 1. If you then want to connect other HDMI sources to HDMI 1 or HDMI 2 and have audio played back via (e)ARC, you need to enable "Signal Source"->"CEC Control"->"CEC Control". This is required for (e)ARC.

## Levelling

You can level the projectors by its legs which can be screwed in and out of they screw sockets. You can control the correct leveling of the projector by bringing up the "Image Correction" -> "Horizontal Auxillary Installation Screen":

![](https://www.avsforum.com/attachments/20260501_144441-jpg.3907031) From [te36](https://www.avsforum.com/goto/post?id=64589349).

## Ceiling Mount

You need to remove the projectors feet including their attachment to use a ceiling mount. See specification section for more details on the positioning of the four screw holes of the feet attachment where also the ceiling mount needs to be attached.

The projector will automatically turn around the image when it discovers that it is operating upside down (via built-in sensor).

## Upside Down Shelf Installation

You may also wish to consider installing the projector upside down even when just on a shelf because this may help to improve the air flow and reduce the operating temperature of the projector. However, this is not a currently supported option by XGIMI, and you need to construct your own feet to provide some distance between the then bottom of the projector (the original top with some ventilation holes) and the surface that you place it on. Always check the operating temperature via "General"->"About"->"Device Information"->"Temperature". The temperature should be lower as when operating the projector with its original feet. Also consider what type of feet construction you need to have the projector level - for example if the surface where you put the projector is itself not perpendicular to the wall.

The projector will automatically turn around the image when it discovers that it is operating upside down (via built-in sensor).

![](https://www.avsforum.com/attachments/20260501_141212-jpg.3907019) Example upside down installation on a shelf with simple rubber feet from [te36](https://www.avsforum.com/posts/64589349/).

![](https://www.avsforum.com/attachments/leg2-jpg.3909498/)
adjustable feet example from [macuniverse](https://www.avsforum.com/posts/64598013/).

## Keystone Settings

This article does not explain how to use keystoning because it is usually considered to be a bad technique as it reduces the visual resolution by not using the full DMD panel 1:1.

However, some users reported that automatic keystoning may sometimes have been enabled/set automatically during installation. So, unless you really must use it, always check that all keystone settings in "Image Correction"->"Keystone Settings" are disabled, and examine in "Image Correction"->"Manual Keystone", that all four corners of the image extend to all four corners of the DMD panel (leave no pixels unused!).

# User Interface

## Signal Source

### HDMI input settings

The projector has 3 HDMI input. The "HDMI <n>" menu choices under Signal Source allow you to switch to the respective "HDMI <n>" input, but only when a signal is detected on it. 

The "HDMI <n> Settings" sub menu allow to configure setting that will be re-activated when switching to that HDMI input. These can only be configured, when a signal is detect on the HDMI input. 

The three "Picture Mode of Video" settings: "Picture Mode", "Game Enhanced Mode" and "3D Settings" are the same settings as in the Brightness & Display settings and explained there. These settings will be restored when switching from another input to this HDMI input.

#### HDMI Aspect Ratio

"HDMI Aspect Ratio" allows to specify whether 16:9 or 4:3 should be used. These are the only two aspect ratios supported by HDMI as part of its signaling. Not all HDMI sources send that HDMI aspect ratio information. Typically one would select "16:9", only older TV media players that could switch between PAL/NTSC 4:3 video and 16:9 video would benefit from an "Auto" setting. The difference between "Auto" and "Original Ratio" is unclear.

#### Color Range

"Color Range" specifies which signal values from HDMI to expect as black and white. In "Full" this is for 8-bit 0 for black and 255 for white. In "Limited" range it is 16 for black and 235 for white. Traditionally, computer HDMI signals used "Full" whereas consumer video equipment uses "Limited" - because digital media also normally only uses "Limited". With more computers also being set up to display digital media, they more often then not also use "Limited". This setting is best left to "Auto" where the projector determines the range from the presence or absence of those values only used in "Full" within the video signal. If in doubt, set to "Full", if this makes the black on screen grey, then the signal is "Limited". 

#### HDMI Mode

"HDMI Mode" specifies the EDID signal generated by the projector for connected media sources via HDMI. in "Compatible Mode", the projector only indicates resolutions that are supported by HDMI 1.4b gross HDMI bitrate of 10.2 Gbps. This ensures that the video should generate a video signal that also works across the worst possible HDMI cable. In "Enhanced Mode", the projector reports its full EDID, including resolutions requiring 18 Gbps "HDMI 2.0" cables, such as 4k@60 with 4:2:2 or 4:4:4 signal. 

Note that the projector also supports resolutions up to 24Gbps,but these are not indicated in the EDID (TBD: correct?).

### File Manager

The File Manager counts as a "Signal Source" because its main purpose is the play back of audio/video files from internal flash memory or plugged-in USB sticks. 

When pressing "OK" long, you can also copy files between USB stick and internal memory.

### CEC Control

When enabled, "CEC Control" claims to allow to control devices connected through HDMI. TBD: It is unclear what control can be exercised from the XGIMI remote control because it does not seem to have any specific keys for this. Note though that it seems to be necessary to enable this option to activate ARC output on HDMI 1. 

# Measurements

## Resolution and Sharpness

TN projectors are so-called 4k 4x pixel shifters: They have a 1920x1080 pixel DMD which is shifted 4 times (at up to 240 fps) for each 4k frame (up to 60fps). This results in each 4k pixel to be drawn sequentially by 4 different DMD pixels and for each DMD pixel to light up 4 different 4k pixels each time. As a result of this method, TN projectors can not fully resolve full 4k pixels. However, the TN projectors achieve an very good resolution, and the TN specifically due to its optics also very good sharpness.

The most often used test image to vet resolution is the ISF 4k resolution image. The procedure and results for older projectors are explained in these two articles [projectorcentral.com part 1](https://www.projectorcentral.com/Projector-Resolution-Shootout-Part-1.htm), [projectorcentral.com part 2](https://www.projectorcentral.com/Projector-Resolution-Shootout-Part-2.htm).

The result for TNM looks like this for the 'tick marks' - these are 1 pixel wide black lines separated by 1 pixel wide grey lines. This is the highest resolution/contrast that 4k 4x pixel shifters can support.

![](https://www.avsforum.com/attachments/20260425_170414-jpg.3904064).
See [te36](https://www.avsforum.com/posts/64579838/) for more details.

## Contrast and Brightness

### Contrast versus laser brightness

Brightness and contrast at F2 (brightest iris setting) for different laser brightness settings, 10...1:

![](https://www.avsforum.com/attachments/1776582862592-png.3901038/) From [@alexlucianobrancale](https://www.avsforum.com/posts/64567749/).

Summary: if brightness 10 is 100% brightness, it linearly goes down to 37% at brightness 1. Contrast stays very much the same across that whole brightness range. Therefore the TNM does allow to be tuned down from its max brightness  when needed for smaller screens without loss of contrast.

### Contrast versus Iris and Zoom setting

The above contrast versus brightness gives pretty much the worst possible contrast because it uses the highest aperture (most open iris). The following table shows how contrast increases with higher apertures as well when adding dynamic iris and DBLE settings:

![](https://www.avsforum.com/attachments/1776688732086-jpeg.3901507) From [@alexlucianobrancale](https://www.avsforum.com/posts/64569443/).

### Contrast and Brightness for different aperture with/without DBLE

The following even more detailed measurements from [smarthomehookup](https://www.avsforum.com/posts/64569930/) show contrast and brightness without and with DBLE:

| Iris Setting | f/2.0 | f/3.0  | f/4.0 | f/5.5  | f/7.0  | Dynamic |
| ------------ | ----- | ------ | ----- | ------ | ------ | ------- |
| Contrast  (THU Test Pattern) |   |   |   |   |   |  |
| DBLE OFF |   |   |   |   |   |  |
| Max Throw (1.0x) | 2866 | 3832 | 4206 | 5909 | 6733 | 6215 |
| Mid Throw (1.5x) | 2423 | 4878 | 5950 | 7112 | 8343 | 6023 |
| Min Throw (2.0x) | 1813 | 3477 | 5016 | 8075 | 9550 | 5405 |
| DBLE ON |   |   |   |   |   |  |
| Max Throw (1.0x) | 8874 | 11990 | 13473 | 18443 | 20200 | 18664 |
| Mid Throw (1.5x) | 8011 | 16029 | 19911 | 24320 | 29500 | 17675 |
| Min Throw (2.0x) | 6071 | 11754 | 15458 | 24450 | 32633 | 16131 |
| Brightness (lumens) |   |   |   |   |   |  |
| Max Throw (1.0x) | 3714 | 3414 | 2726 | 1755 | 818 | 2769 |
| Mid Throw (1.5x) | 3924 | 3029 | 2410 | 1632 | 788 | 2846 |
| Min Throw (2.0x) | 3991 | 3426 | 2506 | 1308 | 516 | 2846 |

The f/7.0 Min Throw contrast with DBLE off of 9550 confirms the specification native contrast of 10,000 from XGIMI - albeit at a brightness of 516 lumens.

He interestingly also mentions "However, I do see more compression/banding artifacts at min throw than max, mostly noticeable on f/5.5 and f/7.0, but occasionally on the more open iris levels. It just goes to show how incredibly complicated this system actually is...".

He also says: "For perspective, to get to just 4300:1 native contrast with my test pattern the VMAX needs to be on iris 6 where it has 1300lm, so the Titan Noir Max is 2.3x brighter while achieving slightly higher native contrast." [smarthomehookup](https://www.avsforum.com/posts/64569968/).

With respect to the unexpected lower contrast at higher tele and higher f-stops, [alexlucianobranca](https://www.avsforum.com/posts/64569220/) asked XGIMI and got the following response: 
"Regarding the anomaly in on/off contrast between zoom positions
The minimum aperture limit of the lens varies with the zoom position. For example:
At TR 1.0 (WIDE), the lens can close down to f/7.0.
At TR 2.0 (TELE), the minimum aperture achievable is f/4.1.
This difference in the smallest possible aperture can affect the contrast measurement, especially at mid-to-high f‑numbers (f/2‑f/7 in your graph), explaining why TELE may show lower on/off contrast than MEDIUM or WIDE."

### Contrast at different ADL levels

A measurement of the contrast of the TNM at different Average Display Luminance (ADL) was done by @realHcD. It is using the likely best setting of the TNM, dynamic iris:

![TNM contrast for various ADL levels](https://www.avsforum.com/attachments/1776515183247-png.3900629/) From [realHcD](https://www.avsforum.com/posts/64566653/).

Black Lux at higher ADL increases because of stray light within the TNM optical engine (assuming the elaborate setup did manage to eliminate all room reflections). 

## Rainbow Effect

TN support "Rainbow Effect" (RBE) reduction, which can be enabled by configuring "Anti-RBE". Without Anti-RBE enabled, the projector displays for each 4k frame a sequence of 12 colors: R,G,B for each of the four 1080p sub-frames. With Anti-RBE enabled, it performs more flashes. Because this reduces the time for each flash, and because each flash attempts through pulse-width modulation to carry a color brightness information, shorter time per flash translates into more difficulties to carry that brightness information. This can lead to color banding. To counter the effect, dithering is applied. That too can be done incorrectly, leading to visible dithering artefacts.

Up to V1.0.56, there was visible dithering with Anti-RBE enabled. V1.099 (as of 04/27/2026) seemed to have significantly reduced/resolved this issue [Rob79](https://www.avsforum.com/posts/64583972/). However, compared to Atherion Max and Valerion Max products, dithering is still stronger visible [xfsbikerhcjcx](https://www.avsforum.com/posts/64584081/).

## Noise level

[te36](https://www.avsforum.com/posts/64593794/) measured a noise level of ca. 29 dBA in a distance of about 1 meter and 47 dBA directly on top of the exhaust fan. This noise level is the same whether the projector operates at brightness 1 and requiring 100W power or at brightness 10 and requiring 200W. This noise level is comparable to Epson EH-TW7400 in ECO mode.

![](https://www.avsforum.com/attachments/20260504_145559-jpg.3908351)

[alexlucianobrancale](https://www.avsforum.com/members/alexlucianobrancale.9590131/) noise measurement.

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
 
## To Vidda C5 and Dangbei S7 Ultra Max

[HiSense Vidda C5 "boundless" master](https://www.avsforum.com/threads/hisense-vidda-c5-boundless-master.3333455/), [projector-database.com](https://www.projector-database.com/pro/dangbeis7ultramax-en.html), which must be imported from china promises 6800 lumens. [Dangbei S7 Ultra Max](https://www.projector-database.com/pro/dangbeis7ultramax-en.html), which must equally be imported, promises a "native" contrast of 8,000:1. 

[realHcD](https://www.avsforum.com/posts/64569857/) compared TNM with these two projectors and concludes: 

"And now I have the titan Noir, that can (in f2.0) look exactly the same and just as bright as the C5
And then it can also look even darker (in iris f7.0) than the S7, even my VMax couldn't get that deep
But it can also (in dynamic) look almost as bright as the C5, with the same popping colors, but simulateously also almost as dark as the S7. And it has full res 3D, which none of the others have
And it is the most silent of the three."

## To JVC/Christie
[Javs](https://www.avsforum.com/posts/64591775/) provided a graph comparing ADL contrast between different TN f-stop and JVC X9550 as well as Christie Gryffin projectors:

![](https://www.avsforum.com/attachments/output-23-png.3907795)

## To Valerion VisionMaster Max

Benefits of TNM:

* Higher Brightness. For example in one recommended contrast/brightness setting "...2.3x brighter while achieving slightly higher native contrast" [smarthomehookup](https://www.avsforum.com/posts/64569968/)
* Better EBL (Enhanced Black Level) without color shifting when using subtitles
* Full Resolution 3D with RBE-Reduction (note that full 3D resolution still promised for VMax)
* Horizontal lens shift (both have vertical lens shift)
* Dynamic Iris
* More silent
* Lens memory with shortcut buttons (promised in future firmware upgrade)
* Longer Zoom 

Unless otherwise noted, these claims come from [realHcD](https://www.avsforum.com/posts/64596693/).

Downsides of TNM

* As of 05/2025, RBE-Reduction has still issues and is generally not considered to be on-par with Valerion Max RBE-Reduction.
* Rolling-buffer introduces new artefacts "color tearing", which while significantly reduced over H20 are completely absent from VMax.

# Reviews

## [Hatoraid Cowboy Cinema](https://www.youtube.com/watch?v=Di4ykg57cfk)

Interesting comparison of TNM Dynamic Tone Mapping versus MadVR reference for various scenes.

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

