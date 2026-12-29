# Two-port diagonal square fractal MIMO antenna

*Communication Systems Engineering · Benha National University*

For our team project, we studied a compact antenna for vehicular communications. We based the geometry on the [diagonal square fractal design by Rajpoot, Baghel and Swati](https://doi.org/10.1016/j.aeue.2025.156023). We wanted to find out where both ports were well matched and how much power coupled between them.

## Antenna geometry

| Transparent view | Radiator-side view |
|:---:|:---:|
| ![Translucent CST view showing the overlapping antenna layers](early-layout.png) | ![Radiator side showing the two diagonal square fractal elements](antenna.png) |

The transparent view shows how the layers line up. From the radiator side, you can see the stepped edges of the two elements and the narrow diagonal gap between them.

The board measures **45.44 × 20.41 mm**. We adjusted the slots in the ground plane and the feed inset, and added two open-ended stubs. Since we changed several dimensions together, the sweep shows their combined effect.

## Matching and isolation

We simulated the antenna from 5 to 12 GHz in CST Studio Suite 2022.4. The deepest dip in S11 was **−45.20 dB at 8.689 GHz**, where S21 reached −16.18 dB. At 6.064 GHz, S11 was −25.27 dB and S21 was −10.87 dB. More power coupled into the second port at that lower frequency.

![Simulated reflection and transmission at both ports from 5 to 12 GHz](response.png)

## Bandwidth shared by both ports

We looked for consecutive frequency samples where **both S11 and S22 were below −10 dB**. The upper band was more than twice as wide as the lower one, with at least 15 dB of forward isolation across the band.

| Frequency range | Sampled span | Lowest S11 | Minimum isolation from S21 |
|:---|---:|---:|---:|
| 5.924–6.232 GHz | 308 MHz | −25.27 dB | 10.85 dB |
| 8.367–9.081 GHz | 714 MHz | −45.20 dB | 15.02 dB |

![Close-up of S11 and S22 across the two shared matching bands](bands.png)

The time-domain simulation produced 1,001 samples spaced 7 MHz apart. We used the first and last qualifying samples as band edges, without interpolation. All figures show simulation results. Verifying them would require measurements on a fabricated board.

## Reference

Shalikram Rajpoot, Gaurav Singh Baghel and M. V. Swati. [Design of a compact, wideband, Diagonal Square Fractal MIMO antenna for vehicular communication](https://doi.org/10.1016/j.aeue.2025.156023). *International Journal of Electronics and Communications (AEÜ)*, 2025.
