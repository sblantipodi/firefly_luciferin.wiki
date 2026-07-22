In the simplest words, **white balance** is the setting that allows you to choose the most accurate colors for a scene.

When we talk about **color temperature**, we refer to the **warmth or coolness of light**.
- Warmer light → more yellow
- Cooler light → more blue

There is no single “standard” white LED.
- Candles are very warm, around **2000K** (yellow/orange).
- Daylight at noon is cool, typically **5500–6500K**.

<img align="center" width="700" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/Lighting-colour-temperature.jpg?raw=true">  

`Luciferin` lets you **precisely correct the color temperature** by adjusting the **White Balance** in the settings.

<img align="center" width="800" src="https://github.com/sblantipodi/firefly_luciferin/blob/rle-map_tofix/data/img/whitebalance.jpg?raw=true">  

> **Note:** If the slider is in the center, **color temperature adjustment is disabled**.

---

## Adaptive Gamma correction

Adaptive gamma automatically adjusts color brightness based on how dark or bright the scene is, making dark areas clearer without washing out bright ones and significantly improving color accuracy in low‑light scenes.
HDR content benefits even more, thanks to a stronger adaptive profile that enhances color accuracy across wide dynamic ranges.

<img align="center" src="https://github.com/sblantipodi/firefly_luciferin/blob/rle-map_tofix/data/img/ovelay.jpg?raw=true">  

>Through the [Test Image](https://github.com/sblantipodi/firefly_luciferin/wiki/Test-image-and-latency-test) feature you can enable an `overlay` that shows, in real time on screen, exactly what is being sent to the LEDs. It also provides information about the lossless compression in use, the capture framerate, and the dynamic‑range handling.

<img align="right" width="100" src="https://github.com/sblantipodi/firefly_luciferin/blob/master/data/img/white_balance/gamma.jpg?raw=true">  

Gamma correction affects how shadows and highlights are displayed.
- Larger gamma value → shadows become darker
- Smaller gamma value → dark regions become lighter

Screens and LED strips represent brightness differently: displays encode color with a non-linear gamma curve, while LEDs respond in a more linear way to the values they're sent. Left uncorrected, this mismatch makes ambient lighting look washed out or with crushed shadows/blown highlights compared to what's on screen and it gets worse with HDR content, which uses wider dynamic range and different transfer functions than SDR.


Adaptive Gamma Correction solves this by adapting the correction curve automatically to the content being captured, rather than applying one fixed gamma value to everything.  

It's HDR-aware, so it recognizes HDR content and adjusts accordingly instead of forcing an SDR-tuned curve onto it no manual reconfiguration needed when switching between SDR and HDR sources.

The correction is applied during color processing, right after capture and before data is sent to the LEDs, alongside the other per-pixel steps (downsampling, white balance, RLE compression). The result: more accurate, content-matched color reproduction with better shadow/highlight detail, fully automatic and with no extra configuration required for the common case.

Users can also set a starting base gamma value, which defaults to 2.2, on top of which the dynamic adjustment is then applied.

---

Firefly Luciferin (v2.29.5) upgraded its internal color‑processing and frame‑interpolation pipeline from 8‑bit integer math to high‑precision 32‑bit floating‑point computation. This transition eliminated intermediate rounding loss and delivered perfectly smooth color fades, richer dark‑scene contrast, and artifact‑free LED rendering.

<img align="center" src="https://github.com/sblantipodi/firefly_luciferin/blob/rle-map_tofix/data/img/adaptive_gamma_8_32bit.gif?raw=true">  

---
For further improvement in color accuracy, explore **Color Grading** [(Hue, Saturation, and Lightness tuning)](https://github.com/sblantipodi/firefly_luciferin/wiki/Color-Grading-(Hue-Saturation-and-Lightness-tuning)).


