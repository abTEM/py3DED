# py3DED - Simulation of 3D ED data sets

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

py3DED is a Python package that makes use of the *ab*TEM package to simulate 3D electron diffraction data using either the Bloch wave approach or the multislice approach.

Simulated data sets consist of diffracted intensities as a function of Laue indices *hkl*, thickness, and orientation. For each reflection *hkl* and thickness, rocking curves (reflections profiles) can be extracted. Data sets can be further processed to generate, e.g., typical hkl files for further crystallographic analysis.

With a minimal input, i.e. a configuration file in JSON format and a CIF file of the crystal structure model, are sufficient to generate a data set.

py3DED is also useful to compare multislice with Bloch wave calculations.

## Publication
py3DED and the comparison of multislice with Bloch-wave simulations it enables are described in:

> M. K. Cabaj, J. Madsen, T. Susi, L. Palatinus and P. B. Klar (2027). Simulating continuous-rotation 3D electron diffraction: a multislice and Bloch wave framework. *Acta Cryst.* A**83**(1). [doi:10.1107/S2053273326011733](https://doi.org/10.1107/S2053273326011733)

If you use py3DED, please cite this article.

```bibtex
@article{cabaj2027py3ded,
  author  = {Cabaj, Ma{\l}gorzata K. and Madsen, Jacob and Susi, Toma and Palatinus, Luk{\'a}{\v{s}} and Klar, Paul B.},
  title   = {Simulating continuous-rotation {3D} electron diffraction: a multislice and {Bloch} wave framework},
  journal = {Acta Crystallographica Section A: Foundations and Advances},
  year    = {2027},
  volume  = {83},
  number  = {1},
  doi     = {10.1107/S2053273326011733}
}
```

## Installation
py3DED needs Python 3.11 or later. Create and activate a virtual environment:
```sh
python -m venv py3DED
```
```sh
.\py3DED\Scripts\Activate.ps1
```
(that is for Windows; on Linux and macOS, `source py3DED/bin/activate`). Then install py3DED from PyPI:
```sh
pip install py3DED
```

This installs *ab*TEM 1.1.0 or later and the other dependencies. To reproduce results with exactly the versions py3DED was tested with, install the pinned versions in `requirements.txt` as well:
```sh
pip install -r requirements.txt py3DED
```

The example input files in `examples/` and the batch scripts in `scripts/` are not part of the package; clone the repository to get them:
```sh
git clone https://github.com/abTEM/py3DED.git
```

## GPU support
If you have a CuPy-compatible GPU and the CUDA Toolkit installed, a GPU will drastically speed up calculations of *ab*TEM. Install py3DED with its `gpu` extra, which adds CuPy for CUDA 12:
```sh
pip install "py3DED[gpu]"
```

This setup was tested with an Nvidia GeForce RTX 3060 and [CUDA Toolkit 12.9](https://developer.nvidia.com/cuda-12-9-1-download-archive) installed. You need CUDA Toolkit version 12 and the corresponding version of CuPy.

The extra installs CuPy 13: on one test system, CuPy 14 resulted in a drastically longer runtime. This was not investigated further.

## Example
The programs are run as modules of the installed package. Generate a data set with:
```
python -m py3DED.run path_to_input.json
```
This requires that `path_to_input.json` gives the path to an existing CIF file (`cif_file`) and an output folder (`output_folder`). Relative paths are taken relative to the folder of the JSON file, not the current directory, and the output folder is created if needed. Running `python -m py3DED.run` without arguments prints an example input file. Depending on the hardware and settings, a run takes from a couple of minutes to many hours.

Each run writes to a new subfolder of `output_folder`, named after the current date and time, the CIF file and selected settings. It contains:

- `ms.zarr.zip`: the multislice results;
- `bw.zarr.zip`: the Bloch-wave results;
- `supercell.zarr.zip`: the crystallite used for multislice;
- `settings.json`, a copy of the CIF file, and the log `py3DED.log`.

Runs made with versions before this one wrote plain `.zarr` folders instead of `.zarr.zip` files. All scripts read both.

To plot the intensity of a certain reflection, a script like this can be used:
```python
import abtem

# read data as xarray
data = abtem.from_zarr(r"path/to/bw.zarr.zip").to_data_array()

# depending on next steps, you may want to load the entire data set into memory.
# this is needed to, e.g., identify the strongest reflections
# data = data.compute() 

# plot intensity of reflection '0 0 0' at a thickness close to 500 Å
data.sel(hkl='0 0 0').sel(z=500.0, method='nearest').plot()

# plot intensity of integrated rocking curve of the reflection
# with ID 42 as a function of thickness
data.isel(hkl=42).sum(dim='x_rotation').plot()
```

`py3DED.run_hkl_Rint` writes hkl files as a function of thickness. Intensities correspond to Lorentz-corrected, integrated intensities. If a CIF file is found with the relevant symmetry, the internal R factor is calculated as a function of thickness.

```
python -m py3DED.run_hkl_Rint path_to_run_folder/bw.zarr.zip
```

If `ms.zarr.zip` and `bw.zarr.zip` are generated in the same simulation run, i.e., with identical settings and thus with the same set of reflections in the data set, the two can be compared with `py3DED.run_compare2`. It also extracts some example rocking curves and quantifies the overall agreement.

```
python -m py3DED.run_compare2 path_to_run_folder/
```

The multislice intensities are already corrected for the power gain of the detector window (`window_func`), so `compare2` applies no further scaling by default (`'scale': False`). For data written by versions before this one, which were not corrected, set `'scale': 'Hann'`.

## Further settings
Besides the settings printed by `python -m py3DED.run`, the input file accepts:

- **`propagator`:** `"paraxial"` (default) or `"exact"`. It sets the propagator for both methods, so that they solve the same equation:
  - `"paraxial"` uses the first-order Fresnel propagator for multislice, and the Bloch waves of `use_wave_eq` (default `true`);
  - `"exact"` uses the exact propagator for multislice, and the matching non-paraxial Bloch waves. This requires `use_wave_eq: true`. The exact Bloch waves need a larger `sg_max` to converge.
- **`energy`:** a single value, or a list of energies to simulate together, e.g. `[100000, 200000, 300000]`. The results then have an `Energy` dimension. See `examples/Si_kinetic_energy/all_energies.json`.
- **`to_cpu`** (default `false`): copy each multislice chunk to the host as it is computed. The default keeps the result on the GPU until the end, which is faster.
- **`potential_chunk_size`** (default `"auto"`): the number of potential slices computed at once. A larger value can be much faster on a GPU with memory to spare, but can run out of memory, especially for energy lists.

## Further programs
- **`py3DED.plot_rz_vs_energy`:** for a run with a list of energies, plots the Bragg R factor of the integrated intensities against thickness, with one curve per energy.

  ```
  python -m py3DED.plot_rz_vs_energy path_to_run_folder/
  ```
- **`py3DED.plot_convergence`:** plots the convergence of a sweep (see below) against the swept parameter.

  ```
  python -m py3DED.plot_convergence path_to_sweep_results/ --parameter box_size_x
  ```

Two batch scripts in the repository's `scripts/` folder run convergence sweeps:

- **`run_convergence_sweep.sh`:** runs every input file in one folder of `examples/convergence_tests` (e.g. `Si_MS_boxsize`).
- **`run_convergence_analysis.sh`:** runs `py3DED.run_hkl_Rint` and `py3DED.run_compare2` on each result of such a sweep.

Each program and script describes its options at the top of its file.

Before version 1.0, these programs were scripts in `scripts/`, run as e.g. `python run_py3DED.py`. `run_py3DED.py`, `run_py3DED_compare2.py` and `run_py3DED_hkl+Rint.py` are now `py3DED.run`, `py3DED.run_compare2` and `py3DED.run_hkl_Rint`.

## Changes in results since V2026.7
Results from version 1.0 differ from those of the earlier V2026.7 branch in three ways; all three are corrections:

- **Bloch waves:** *ab*TEM applied the Bloch-wave metric inconsistently, so the paraxial Bloch waves (`use_wave_eq: true`) did not solve the same equation as the first-order Fresnel multislice. The fix changes the Bloch-wave intensities, mostly in weak frames at large thickness, and improves the agreement with multislice.
- **Non-cubic crystals:** for a non-cubic unit cell with a nonzero `rotation_axis_orientation`, the crystallite cut for multislice did not fill the simulation box. Cubic cells are unaffected.
- **Sampling:** grid sizes are rounded to fast FFT sizes, which shifts the real-space sampling slightly from the requested value.

## Example runtimes
These times were measured with V2026.7. The multislice of version 1.0 is faster.

Multislice calculations of 451 orientations using the input files in `examples/Si_orientation_omega/*.json` took about 15 hours, the Bloch wave calculations took 4 minutes. The calculations ran on a Windows desktop computer with a GeForce RTX 3060 GPU.

Multislice calculations of 16 orientations using the input files in `examples/convergence_tests/Si_MS_boxsize/*.json` took between 2 minutes (`Si_box_25.json`) and 60 minutes (`Si_box_250.json`).

## Compatible *ab*TEM versions
py3DED 1.0 requires *ab*TEM 1.1.0 or later, the first release that includes the crop/window detector, finite-crystal and rotation-series tooling py3DED uses ([abTEM#384](https://github.com/abTEM/abTEM/pull/384) and the PRs stacked with it). `pip install py3DED` installs it automatically.

## License
py3DED is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. See `LICENSE`.
