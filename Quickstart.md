<div align="center">

<pre><code>
   ____        _      _          _             _   
  / __ \      (_)    | |        | |           | |  
 | |  | |_   _ _  ___| | __  ___| |_ __ _ _ __| |_ 
 | |  | | | | | |/ __| |/ / / __| __/ _` | '__| __|
 | |__| | |_| | | (__|   <  \__ \ || (_| | |  | |_ 
  \___\_\\__,_|_|\___|_|\_\ |___/\__\__,_|_|   \__|
                                                                                                     
</code></pre>

</div>

# ZeSolver Quickstart Guide

ZeSolver is the astrometric core of the ZeSoftware suite. It solves images and writes accurate WCS metadata into FITS headers, with an optional JSON summary for downstream tools.

---

## English

### Prerequisites
- OS: Windows or Linux (native or WSL).
- ASTAP star databases installed and accessible (ZeSolver uses ASTAP catalogs as its reference data).
- Input: astronomical images (FITS recommended) with stars in focus and not overly saturated.

### Minimal Workflow
1. Pre-solve your light frames with ZeSolver to attach a valid WCS header to each file.
2. Open ZeMosaic Filter or ZeAnalyser — they will detect WCS automatically and skip redundant solving.
3. Continue with debayering/stacking in your usual workflow.

### Typical Inputs and Outputs
- Input: your folder of images (e.g., FITS lights).
- Output:
  - FITS headers updated with WCS keywords (e.g., `CTYPE1/2`, `CRVAL1/2`, `CRPIX1/2`, `CD1_1..CD2_2` or `PC*` + `CDELT*`, rotation, pixel scale).
  - Optional JSON summary per image (center RA/Dec, pixel scale, rotation, FOV, status).

Example JSON shape:
```json
{
  "file": "example_001.fits",
  "status": "solved",
  "ra_deg": 83.6331,
  "dec_deg": -5.3911,
  "pixel_scale_arcsec": 1.95,
  "rotation_deg": 178.2,
  "fov_deg": 1.45
}
