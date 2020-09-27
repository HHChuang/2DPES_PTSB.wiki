# **Tutorial**

## Part 1. Symmetric PTSB 
- We redefine two reaction coordinates as two intrinsic reaction coordinates (IRCs), and then generate a numerical 2D-PES. 
- This is a rare case since an IRC ends at transition state (TS).
## Part 2. Asymmetric PTSB: ARC
- Here we introduce an artificial reaction coordinate (ARC) to connect two IRCs, and then build a numerical 2D-PES.
- This is more general that IRC ends at local minimum. 
## Part 3. Partial OPT of 2D-PES
- Since we only define two axes properly, for the rest area it may deviate, thus we do Golden-section search to partial optimize (OPT) these grid points.