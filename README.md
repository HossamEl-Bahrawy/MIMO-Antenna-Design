# Two-port diagonal square fractal antenna

I led a four-person team at Benha National University working on a compact MIMO antenna for vehicular communications. We started with the diagonal square fractal design by [Rajpoot, Baghel and Swati](https://doi.org/10.1016/j.aeue.2025.156023) and explored how changes to the ground slots and feed geometry affected matching and coupling.

| Earlier layout | Final model |
|:---:|:---:|
| ![Translucent CST view of the fourth iteration](early-layout.png) | ![CST view of the two fractal radiators in the fifth iteration](antenna.png) |
| Trial 4 · Layers shown together | Trial 5 · Radiator side |

The board measures **45.44 × 20.41 mm**. We kept that footprint through the last two iterations. In trial 5 we added two open-ended stubs to the feed and adjusted the inset and slot dimensions. Several dimensions changed together, so the final sweep alone cannot tell us how much each change contributed.

## What the sweep showed

The deepest dip in S11 was **−45.20 dB at 8.689 GHz**. At that same frequency, S21 was −16.18 dB. The lower resonance tells a different story. At 6.064 GHz, S11 reached −25.27 dB, but S21 was only −10.87 dB. More power coupled into the second port there.

![Simulated reflection and transmission at both ports from 5 to 12 GHz](response.png)

## How much bandwidth did both ports share?

I counted consecutive points where **both S11 and S22 were below −10 dB**. The upper band covered more than twice the span of the lower one and maintained at least 15 dB of forward isolation throughout.

| Frequency range | Sampled span | Lowest S11 | Minimum isolation from S21 |
|:---|---:|---:|---:|
| 5.924–6.232 GHz | 308 MHz | −25.27 dB | 10.85 dB |
| 8.367–9.081 GHz | 714 MHz | −45.20 dB | 15.02 dB |

![Close-up of S11 and S22 across the two shared matching bands](bands.png)

The plots use 1,001 samples from the trial 5 time-domain simulation in CST Studio Suite 2022.4. The spacing is 7 MHz, so the table reports the first and last qualifying samples without interpolating the crossings. All results are simulated. Hardware measurements would be needed to check how the antenna performs after fabrication.

## Reference

Shalikram Rajpoot, Gaurav Singh Baghel and M. V. Swati. [Design of a compact, wideband, Diagonal Square Fractal MIMO antenna for vehicular communication](https://doi.org/10.1016/j.aeue.2025.156023). *International Journal of Electronics and Communications (AEÜ)*, 2025.

**Hossam Ahmed El-Bahrawy** · Team lead · Communication Systems Engineering, Benha National University
