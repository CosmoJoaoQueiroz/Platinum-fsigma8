# Platinum: a compilation of fσ8(z) measurements

Data, covariance matrices and MCMC chains used in J. M. Queiroz, J. E. Gonzalez and R. F. L. Holanda, *Low σ8 and
evolving dark energy: what the growth rate adds to DESI DR2, Pantheon+ and Planck* (in preparation).

## `data/`

| File | Content |
|---|---|
| `platinum.csv` | The 39 Platinum measurements |
| `platinum_cov.txt` | 39×39 covariance matrix, same order as `platinum.csv` |
| `wigglez_cov.txt` | 3×3 WiggleZ block (points 28–30), Blake et al. 2012 |
| `boss_dr12_cov.txt` | 6×6 BOSS DR12 voids and galaxies block (points 13–18), from the correlation coefficients of Woodfinden et al. 2023 and, between the galaxy measurements at z = 0.38 and 0.51, of Alam et al. 2017 |
| `gold2017.csv`, `gold2017_cov.txt` | Gold-2017 compilation (Nesseris et al. 2017), 18 points, and its covariance matrix |

The two blocks are already included in `platinum_cov.txt`, together with the correlation coefficient of 0.2 between the
eBOSS DR16 void and LRG measurements (points 19 and 20), from Woodfinden et al. 2023. Its diagonal is `err_sym`², with
`err_sym = (err_plus + err_minus)/2`. `Omega_m_fid` is the matter density of the flat ΛCDM fiducial cosmology of each
measurement. Values of fσ8 are as published, without the fiducial-cosmology correction. The `reference` column gives
INSPIRE keys.

## `chains/`

20 chains, `<model>_<data>`, in GetDist format (`.txt`, `.paramnames`, `.ranges`):

- models: `LCDM`, `wCDM`, `CPL`, `BA` (Barboza–Alcaniz);
- data: `Platinum`, `Gold2017`, `Geo`, `Platinum_Geo`, `Gold2017_Geo`, where Geo = DESI DR2 BAO + Pantheon+ + Planck 2018
  distance priors.

Columns: weight (always 1), −ln L = χ²/2, and the parameters listed in `.paramnames` (`*` marks derived parameters).
Burn-in is already removed and the chains are thinned.

```python
from getdist import loadMCSamples
s = loadMCSamples('chains/CPL_Platinum_Geo', settings={'ignore_rows': 0})
print(s.getInlineLatex('sigma8', limit=1))
```

In the chains with Geo, the sound horizon `rd` (Mpc) was computed with the fitting formula of Aubourg et al. 2015.

## `results/`

- `constraints.csv`: median and 68% interval (16th and 84th percentiles) of each parameter.
- `model_comparison.csv`: χ²_min, AIC and BIC, differences with respect to ΛCDM for the same data, and χ² of each probe at
  the best fit.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), see `LICENSE`. If you use this material, please cite the paper
above and the original publications of the measurements.
