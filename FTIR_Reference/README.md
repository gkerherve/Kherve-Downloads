# KherveFitting FTIR reference library (public domain)

Name-searchable infrared reference spectra fetched by KherveFitting's
**FTIR Analysis → Reference Spectra → Online Reference Library** browser.

- `index.json` — manifest: one entry per spectrum (`name`, `library`, `file`,
  wavenumber range, point count, ordinate unit).
- `usgs/`, `epa/` — one JCAMP-DX (`.jdx`) file per spectrum.

Only **US-government / public-domain** collections are hosted here:

| Collection | Spectra | Source |
|------------|--------:|--------|
| USGS Minerals | 58 | U.S. Geological Survey |
| EPA Vapor Phase | 373 | U.S. Environmental Protection Agency |

Ordinates are normalised library-reference absorbance (0–1), suitable for
comparing band positions and shapes.

The app reads this via the raw base URL
`https://raw.githubusercontent.com/gkerherve/Kherve-Downloads/main/FTIR_Reference/`
and can be pointed at any fork with the browser's **Source…** button.
