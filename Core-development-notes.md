## FFTs and matching

- `pytfftw` outperforms most `numpy` or `scipy` FFT routines
- Template matching code sped up by about 10% by replacing Numpy array expressions with `numexpr` evaluations
  - SNR calculation from 0.1 s to 0.05 s
  - `match_template` sped up by ~0.05 s per call