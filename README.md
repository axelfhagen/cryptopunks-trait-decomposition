# CryptoPunk traits with NMF

Project in TMA4320 at NTNU, spring 2022. We implemented non-negative matrix factorisation
(Lee and Seung's multiplicative updates) in NumPy and ran it on 500 CryptoPunk images.
Each image is flattened into a column of A, and A ≈ WH is fitted with W and H non-negative.
The columns of W end up as individual traits like hair, hats, glasses and pipes:

![The 64 columns of W for d = 64](figures/nmf-traits-d64.png)

The notebook goes through the theory on small matrices first, then the punks for d = 36, 64
and 144, and finally adds Gaussian noise to the images to see if NMF can clean it up. With noise
the error against the clean images bottoms out around d = 160 to 180 and then grows again as the
factorisation starts fitting the noise.

To run it you need numpy, matplotlib, opencv-python and tabulate, plus the images in a folder
`./imgs/` (not included here). A few cells call `NMF(..., getNorms=True)` from an older version
of the function, so drop that argument if you rerun them.
