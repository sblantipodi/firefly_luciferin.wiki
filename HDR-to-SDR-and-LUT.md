A **LUT (Lookup Table)** is a color conversion profile. It tells Firefly how to translate captured colors into the colors sent to your LEDs.

This is especially useful with **HDR content**: a TV or monitor can display a wider brightness range than an LED strip. HDR to SDR tone mapping adapts that range so the lighting keeps useful detail and colors instead of looking too dark or washed out.

### Excellent HDR ambient lighting with affordable capture cards

<img src="https://raw.githubusercontent.com/sblantipodi/firefly_luciferin/master/data/img/hdr_sdr_tonemap.gif">

Most affordable USB HDMI capture cards don't support HDR properly. When capturing HDR content, colors can appear severely washed out, with reduced contrast and inaccurate brightness.

**Firefly Luciferin 3.0 overcomes this limitation with its built in HDR to SDR LUTs**, transforming washed out HDR captures into vibrant, accurate looking ambient lighting.

In our tests, inexpensive non HDR USB capture cards paired with Luciferin's tone mapping produced LED colors remarkably close to those obtained with HDR compatible capture hardware, with only minor visible differences.

**The result? Excellent HDR ambient lighting without expensive HDR capture hardware.**

While a LUT cannot recover information lost during capture, Luciferin's tone mapping can compensate remarkably well for the color distortions introduced by many non HDR capture devices, delivering outstanding results where they matter most: on your LED strip.


## Choose a built in profile

Open the display options beside **Bind to display** in the **Mode** tab, or the corresponding display settings in the Firefly web interface, and choose a **LUT**.

Firefly includes profiles such as **HDR to SDR standard**, **high precision**, **high contrast**, and **high brightness**, as well as a black and white LUT. Start with a profile appropriate to your captured signal and compare the result on a familiar scene.

<img width="400" alt="Devices and installed versions" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/lut.jpg?raw=true">

Select **Disabled** to compare the unmodified output. If your capture device already converts HDR to SDR, judge the captured picture first: applying a second HDR conversion may produce an unwanted result.

## Add your own .cube LUT

You can upload a custom **3D .cube LUT** directly from the desktop or web interface:

1. On desktop, open the display options beside **Bind to display** in the **Mode** tab. In the web interface, open the **Mode** section.
2. Find **Upload .cube LUT** and click **Upload**.
3. Choose your `.cube` file. Firefly validates it, saves it in the **cube_lut** subfolder of its configuration folder, and selects it for an immediate preview.

You can also add LUTs manually. Locate Firefly’s configuration folder and copy your .cube files into the `cube_lut/` folder.

## LUT, gamma, or white balance?

| Setting | Use it to |
| --- | --- |
| **LUT / tone mapping** | Convert colors and brightness for a particular captured signal or calibration |
| **Gamma** | Adjust how strongly dark and mid tone colors light the LEDs |
| **White balance** | Make the lighting warmer or cooler |
| **Color grading** | Correct individual color ranges |

Change one setting at a time so you can see its effect. See [White balance and gamma](https://github.com/sblantipodi/firefly_luciferin/wiki/Color-Temperature-and-White-Balance) and [Color grading](https://github.com/sblantipodi/firefly_luciferin/wiki/Color-Grading-(Hue-Saturation-and-Lightness-tuning)).
