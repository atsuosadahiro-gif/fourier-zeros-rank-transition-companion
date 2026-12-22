# One-sided Fourier zeros across a rank transition

Atsuo Sadahiro · [Hexagon 2612.05944v1](https://hexagonmath.org/2612.05944v1) · Verification package v1.0.0

Extract QSPACE-Foundations-P4-v1.0.0.zip. The manuscript (main.tex), Python scripts and logs (anc/) are unchanged from the submitted ZIP. The manifest beside the ZIP checks the archive. The manifest inside checks individual files.

## Reproduction

Run from the extracted directory with Python 3.10 or newer, assertions enabled and no third-party dependencies. The reference run used CPython 3.12.16 on Linux.

```sh
sha256sum -c SHA256SUMS
python3 -E anc/run.py > replay.txt
diff -u reference.txt replay.txt
```

Expect five PASS lines and four rejected controls. The driver compares the output of each test with its submitted log. It then changes a sign and removes an interval in temporary copies of anc/cover.log. Both box.py and cross.py must reject both changes.

- rows.py uses audit.py to check the center and sine triples. replay.py checks the center by multilinearity.
- box.py checks independent perturbations in cosine coordinates. cross.py checks the box via endpoint derivatives and bounds the gradient of the rank polynomial.
- identity.py checks polynomial identities on exact interpolation grids.

Build main.tex twice with pdfLaTeX to resolve references. The finite tests do not establish the analytic proof. ChatGPT generated the mathematical arguments, manuscript and checks. See the paper for disclosure.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
