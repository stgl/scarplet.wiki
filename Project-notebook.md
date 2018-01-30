## Research questions

### Landscape conditions or geology

- Does local relief correlate with mapped faults? **No**
  - ~~Quat. fault categories vs. local relief~~ **Weak differences in median relief**
  - ~~True positive rate vs relief~~ **Weak correlation**
  - Template amplitudes vs relief
  - Template ages vs relief

- Are well-mapped (mappable?) segments of SAF preferentially associated with 
  - Uplifted marine rocks?
  - Basins undergoing incision? 
    - Examples: North Coast (), Point Reyes-Olema (), Santa Lucias (SAF), Paicines-King City (Paso Robles/Gabilan Mesa), Carrizo Plain (Paso Robles)

- Where do putative mapped fault terminations occur in high/complex topography? Where is slip xfer indicated by local high topography?
  - Examples: Mendocino Highlands/Maacama, Mission Hills/Hayward-Calaveras

- Are template matching *failures* associated with:
  - Ambient topographic conditions? (prev. question, Sonoma Mountain)
  - Low slip rates?
  - Drainage capture?
  - Basin geometry?

- Are template matching successes correlated with the location of mapped geomorphic features? 
  - **GVF: higher SNRs in neighborhood of mapped features**
  - **NC: don't know yet**

- Are template matching successes correlated with favorably oriented low relief landscapes?

### Slip rate

- Are scarp-like landforms better detected or expressed in higher slip rate fault zones? 

- Given two landscapes with similar relief, are scarp-like landforms better detected in the higher slip rate fault zone?

### Classification

- Does increasing template window size increase the TP rate of the classifier? AUC? **Yes**

- Does performing an orientation-constrained search improve the TP rate of the classifier? **Yes**

- What is the angular distribution of the number of pixels detected over a given SNR threshold? 
  - For each tile? 
  - For the entire dataset?
  - How do the principal directions vary across the dataset?
  - What is the background detection rate for each principle direction?

- How do AUCs/ROCs for this problem compare to other classifiers? 
  - Simple object detection (one class)?
    - Probabilistic/template based
    - State of the art
   - Edge detection?
     - Probabilistic/gradient based
     - State of the art

### Template scale

- How do SNRs change with scale? **In general, not large increase**
- Do we observe higher amplitudes generally at larger template scales? **Not uniform increase**
- Is mapped feature scale related to SNR trends for individual feature categories?
  - e.g., decrease in median SNR for saddle features in Green Valley -- is this related to saddle scale (< 500 m?)

### Validation

- Do template amplitudes/morphologic ages agree with field-based morphologic dating of strike slip fault scarps? **Amplitudes: Partly, no amplitude gradient. Ages: Yes, biased low** How accurate are template age estimates? **Factor of 2-3**

- ~~Do template amplitudes/morphologic ages agree with field-based morphologic dating of non-tectonic wave-cut  scarps? How accurate are template age estimates?~~ **Unknown, bad data**