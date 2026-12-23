# Mach-Zehnder Interferometer Simulation

A Python simulation of a Mach-Zehnder interferometer. The path difference, the mirror tilt and whatever sits in one arm (a lens, a gas cell or hot air) can all be changed.

![Fringes moving as air enters the gas cell](images/mzi_gas_cell_animation.gif)

*Fringes moving sideways as air is let into a gas cell in one arm.*

## The basic idea

A beam splitter sends light along two separate paths, and a second beam splitter recombines them. Think of two runners who start together and take different routes: if one route is slightly slower, they finish out of step. Here, anything placed in one arm that slows the light shows up as a change in the fringes. Because each beam passes through its arm only once, the layout suits measuring transparent things such as gas flows, flames and plasmas. It is also the basis of many fibre-optic modulators and sensors.

## Model

Each 50:50 beam splitter has transmission $t = 1/\sqrt{2}$ and reflection $r = i/\sqrt{2}$. With phase difference $\phi = 2\pi\Delta/\lambda$ between the arms:

$$I_A = I_0\left|t\,e^{i\phi}\,r + r\,t\right|^2 = I_0\cos^2(\phi/2)$$

$$I_B = I_0\left|t\,e^{i\phi}\,t + r\,r\right|^2 = I_0\sin^2(\phi/2)$$

All results use $\lambda$ = 633 nm. The two-dimensional patterns show output A.

## Results

### 1. The two outputs

| Against path difference | Against mirror distance $s$ |
|:---:|:---:|
| <img src="images/intensity_vs_path_difference.png" width="400"> | <img src="images/intensity_vs_mirror_distance.png" width="400"> |

Moving one mirror by $s$ changes the path by $s\sqrt{2}$, not $2s$ as in a Michelson, because the light meets the mirror at 45°.

**Check:** when A is bright B is dark, and $I_A + I_B$ always equals the input intensity, so energy is conserved.

### 2. Tilt and curvature

| Mirror tilted 0.1 mrad | Lens in one arm, R = 1 m | Lens and 0.5 mrad tilt |
|:---:|:---:|:---:|
| <img src="images/mirror_tilt.png" width="290"> | <img src="images/lens.png" width="290"> | <img src="images/lens_and_tilt.png" width="290"> |
| Straight fringes, 3.165 mm apart | Circular fringes | Centre moves 1 mm left |

**Check:** bright ring radii for the lens case.

| Ring | Formula, $\sqrt{2n\lambda R}$ | Measured from the pattern |
|:---:|:---:|:---:|
| 1 | 1.125 mm | 1.126 mm |
| 2 | 1.591 mm | 1.589 mm |

### 3. Gas cell

A 5 cm cell in one arm is filled from 0 to 1 atm. The refractive index of the air rises with pressure, so the fringes move sideways (animation at the top). With $n - 1 = 2.77 \times 10^{-4}$ at 1 atm, the total shift is about 22 fringes.

### 4. Hot air

One arm contains a region of hot air, 600 K at the centre and 300 K far away. Hot air has a lower refractive index than cold air, which changes the path difference near the centre. The path difference is modelled as a Gaussian.

| Mirror tilted 0.1 mrad | No tilt |
|:---:|:---:|
| <img src="images/hot_air_with_tilt.png" width="380"> | <img src="images/hot_air_no_tilt.png" width="380"> |
| Straight fringes that bend near the hot air | Rings from the hot air alone |

### 5. Polarisers (in progress)

The last cell sets up polarisers with Jones vectors and checks them against Malus's law. It is groundwork for putting a polariser in each arm.

<img src="images/malus_law.png" width="450">

## Running it

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook mach_zehnder.ipynb
```

Run the cells from top to bottom; the lens-and-tilt cell uses a value set in the cell before it.

## Files

| File | Contents |
|---|---|
| `mach_zehnder.ipynb` | All simulation code, with outputs |
| `images/` | Figures and animation used in this README |
| `requirements.txt` | Python packages needed |
| `LICENSE` | MIT License |

## Planned next

- A polariser in each arm, to see the fringes vanish when the two are crossed, then a third at 45° after the output to see whether they return
- A virtual gas cell measurement with noise and vibration, counting fringes to recover the refractive index of air
- Recovering the hot air temperature from the bent fringes with a Fourier transform

## Author

Sai Anishram S, Engineering Physics, Indian Institute of Space Science and Technology (IIST)

## License

[MIT](LICENSE)
