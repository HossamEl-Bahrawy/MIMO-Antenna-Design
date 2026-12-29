# Performance Analysis and Structural Enhancement of a Diagonal Square Fractal MIMO Antenna

**[Hossam Ahmed](https://github.com/HossamEl-Bahrawy), [Mohamed Hisham](https://github.com/MohamedElsadek3), [Shahd Khaled](https://github.com/Shahd-Khaled281)**  
Department of Communication Engineering, Benha National University, Obour, Qalyobia

We wanted to see how far we could tune a two-port antenna by changing its feeds and ground plane while keeping the board at **45.44 × 20.41 mm**. We reproduced the [published design](https://doi.org/10.1016/j.aeue.2025.156023) in CST Studio Suite 2022.4, then modified the geometry and compared the two simulations.

The modified antenna has two matching bands near **6.1 GHz** and **8.7 GHz**. The upper band is wider and has less coupling between the ports.

## Antenna geometry

| Radiator side | Feed side |
|:---:|:---:|
| ![Top view of the stepped square radiators and the diagonal central slot](top-view.jpeg) | ![Bottom view showing the two opposing microstrip feeds](feed-view.jpeg) |

The two radiators have stepped edges built from progressively smaller squares. The side view shows the air gap between the layers.

![Side view of the suspended substrate and air gap](stack-up.png)

[Transparent CST view](early-layout.png) · [Radiator-side CST view](antenna.png)

## What we changed

The original feed gave us little room to adjust the two resonances independently. We added two open-ended stubs to each feed and cut a narrow inset at the tip. The longer stub was intended to tune the lower band and the shorter one the upper band.

![Close-up of the mirrored microstrip feeds with two open-ended stubs and an inset on each side](feed-detail.jpeg)

| Feature | Modified geometry |
|---|---|
| Feed line | 11.70 × 2.86 mm |
| Open-ended stubs | 1.80 and 1.20 mm long, both 2.85 mm wide |
| Inset | 0.80 mm deep and 0.20 mm wide |
| Aperture slot | 17.50 × 2.10 mm |
| Defected ground structure | Centered, with vertical slots |
| Parasitic element | 14.80 mm long, scale factor 0.61 |

We changed several dimensions together. The comparison shows their combined effect on the antenna.

## Simulation setup

We set the far-field monitors at 5.9 and 9.5 GHz for the baseline design. After changing the feeds and ground plane, we moved the monitors to 6.1 and 8.7 GHz to follow the shifted resonances.

| CST setting | Value from Section V of our report |
|---|---|
| Solver | Time-domain (FDTD) with a hexahedral mesh and PBA |
| Boundaries | Open, with 30 mm of extra space on each side |
| Mesh resolution | 25 steps per wavelength in the near field and 20 in the far field |
| Edge refinement | Factor of 2.5 with four buffer lines |
| Energy decay criterion | −40 dB |

Section V describes a 4–12 GHz simulation range. The saved sweep we used for the bandwidth calculations starts at 5 GHz.

## Matching and isolation

| Reproduced baseline | Modified antenna |
|:---:|:---:|
| ![Combined S-parameters from the baseline reproduction](baseline-sweep.png) | ![Reflection at port 1 after modifying the antenna](s11.jpeg) |

The baseline already had a deep reflection minimum near 6.6 GHz. What changed most was **where the minima fell**. In the modified model, the two S11 minima occur at 6.064 and 8.689 GHz.

![Simulated reflection and transmission at both ports from 5 to 12 GHz](response.png)

| Frequency at S11 minimum | S11 | S21 at the same frequency | Both ports below −10 dB | Sampled span |
|---:|---:|---:|:---:|---:|
| 6.064 GHz | −25.27 dB | −10.87 dB | 5.924–6.232 GHz | 308 MHz |
| 8.689 GHz | −45.20 dB | −16.18 dB | 8.367–9.081 GHz | 714 MHz |

We used the first and last samples where both S11 and S22 fell below −10 dB. The saved sweep contains 1,001 points from 5 to 12 GHz at 7 MHz intervals. The [band close-ups](bands.png) show how the two traces cross the threshold.

<details>
<summary>Original CST plots from Figure 4 and a note on S21</summary>

| Port 2 reflection, S22 | Transmission, S21 |
|:---:|:---:|
| ![S22 curve from Figure 4](s22.jpeg) | ![S21 curve from Figure 4](s21.jpeg) |

Table VI of our report lists −28 dB for S21 at 8.7 GHz. Figure 4 shows approximately −16 dB there, consistent with the saved sweep. The table above uses the sweep values at the S11 minima. The S21 dip close to −28 dB occurs around 7.8 GHz.

</details>

## Far-field performance

The cuts below show **Port 1 directivity** in the φ = 90° plane. The table reports **realized gain** for each port from Table V of our report.

| 6.1 GHz | 8.7 GHz |
|:---:|:---:|
| ![Port 1 directivity at 6.1 GHz](pattern-61.jpeg) | ![Port 1 directivity at 8.7 GHz](pattern-87.jpeg) |

| Frequency | Port 1 realized gain | Port 2 realized gain |
|---:|---:|---:|
| 6.1 GHz | 4.613 dBi | 4.705 dBi |
| 8.7 GHz | 7.400 dBi | 7.468 dBi |

The two ports differed by less than 0.1 dB in realized gain at each monitor frequency. All results here come from simulation. We have no measurements from a fabricated prototype.

## Design reference

Shalikram Rajpoot, Gaurav Singh Baghel and M. V. Swati. [Design of a compact, wideband, Diagonal Square Fractal MIMO antenna for vehicular communication](https://doi.org/10.1016/j.aeue.2025.156023). *International Journal of Electronics and Communications (AEÜ)*, 2025.
