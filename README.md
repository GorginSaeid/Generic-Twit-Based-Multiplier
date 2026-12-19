# A Generic Modulo-(2ⁿ ± δ) RNS Multiplier Based on Twit Representation

This repository contains the Verilog implementation of the twit-based residue multiplier for the paper:

> **A Generic Modulo-(2ⁿ ± δ) RNS Multiplier Based on Twit Representation**  
> *Saeid Gorgin, Amirhossein Sadr, Behzad Salami, and Dara Rahmati*  
> 2026. [arXiv:2606.09965](https://arxiv.org/abs/2606.09965) · [PDF](https://arxiv.org/pdf/2606.09965) · [DOI](https://doi.org/10.48550/arXiv.2606.09965)

## 📁 Repository Contents

Each file under [`HDL Codes/`](<./HDL Codes/>) is one self-contained multiplier, named `multiplier_m<modulus>.v`. The top-level module is `mod_mult`.

**[`n5/`](<./HDL Codes/n5>)** — 2⁵ ± δ

- 2⁵ − δ: [17](<./HDL Codes/n5/multiplier_m17.v>) · [19](<./HDL Codes/n5/multiplier_m19.v>) · [21](<./HDL Codes/n5/multiplier_m21.v>) · [23](<./HDL Codes/n5/multiplier_m23.v>) · [25](<./HDL Codes/n5/multiplier_m25.v>) · [27](<./HDL Codes/n5/multiplier_m27.v>) · [29](<./HDL Codes/n5/multiplier_m29.v>) · [31](<./HDL Codes/n5/multiplier_m31.v>)
- 2⁵ + δ: [33](<./HDL Codes/n5/multiplier_m33.v>) · [35](<./HDL Codes/n5/multiplier_m35.v>) · [37](<./HDL Codes/n5/multiplier_m37.v>) · [39](<./HDL Codes/n5/multiplier_m39.v>) · [41](<./HDL Codes/n5/multiplier_m41.v>) · [43](<./HDL Codes/n5/multiplier_m43.v>) · [45](<./HDL Codes/n5/multiplier_m45.v>) · [47](<./HDL Codes/n5/multiplier_m47.v>)

**[`n8/`](<./HDL Codes/n8>)** — 2⁸ ± δ

- 2⁸ − δ: [129](<./HDL Codes/n8/multiplier_m129.v>) · [247](<./HDL Codes/n8/multiplier_m247.v>) · [253](<./HDL Codes/n8/multiplier_m253.v>)
- 2⁸ + δ: [259](<./HDL Codes/n8/multiplier_m259.v>) · [265](<./HDL Codes/n8/multiplier_m265.v>) · [383](<./HDL Codes/n8/multiplier_m383.v>)

**[`n11/`](<./HDL Codes/n11>)** — 2¹¹ ± δ

- 2¹¹ − δ: [1025](<./HDL Codes/n11/multiplier_m1025.v>) · [2039](<./HDL Codes/n11/multiplier_m2039.v>) · [2045](<./HDL Codes/n11/multiplier_m2045.v>)
- 2¹¹ + δ: [2051](<./HDL Codes/n11/multiplier_m2051.v>) · [2057](<./HDL Codes/n11/multiplier_m2057.v>) · [3071](<./HDL Codes/n11/multiplier_m3071.v>)

## 📚 Description

For a modulus **2ⁿ ± δ**, each operand is an n-bit word plus a two-valued digit (twit) that carries the correction 0 or ±δ. The circuit builds modular partial products and reduces them in carry-save form, so the product stays inside the residue channel. The files above are the concrete moduli used in the paper, within 0 ≤ δ ≤ 2ⁿ⁻¹ − 1.

### Key features

- **Generic modulus family:** a common architectural framework for **2ⁿ − δ** and **2ⁿ + δ**, with the admissible range 0 ≤ δ ≤ 2ⁿ⁻¹ − 1.
- **Twit-compatible arithmetic:** an n-bit binary word plus one two-valued digit represents the modular correction 0 or ±δ.
- **Modular partial products:** operand groups contain at most three binary control bits each, so each partial-product output bit is a function of at most six binary inputs (suitable for LUT6 mapping on FPGAs).
- **Carry-save accumulation:** a compressor tree combines partial products and postpones full carry propagation until the final addition.
- **Overflow folding:** optional squeezing reduces wider carry-save intermediates when needed.
- **RNS scalability:** arithmetic is independent across residue channels, so different moduli can be implemented in parallel.

## 🛠️ Usage

Instantiate `mod_mult` from the file for the target modulus.

```verilog
module mod_mult #(
    parameter n       = 5,
    parameter delta   = -15, // signed correction; negative for 2^n - δ
    parameter modulus = 17
) (
    input      [n-1:0] a,
    input      [n-1:0] b,
    input              delta_a,
    input              delta_b,
    output reg [n-1:0] p,
    output reg         delta_p
);
```

An operand is `a + delta_a * delta` modulo `modulus`. The product `(p, delta_p)` uses the same encoding. The parameters and the case tables are fixed for that file's modulus.

## 📊 Results

Synthesized with Synopsys Design Compiler on FreePDK 45 nm, the paper reports these average reductions against the compared baselines:

- **20.5%** critical-path delay
- **13.2%** cell area
- **28.0%** power

Per-configuration numbers are in the paper.

## 📎 Cite

Gorgin, S., Sadr, A., Salami, B., and Rahmati, D. (2026). *A Generic Modulo-(2ⁿ ± δ) RNS Multiplier Based on Twit Representation.* arXiv:2606.09965.

```bibtex
@misc{gorgin2026twitmultiplier,
  author        = {Saeid Gorgin and Amirhossein Sadr and Behzad Salami and Dara Rahmati},
  title         = {A Generic Modulo-$(2^n\pm\delta)$ RNS Multiplier Based on Twit Representation},
  year          = {2026},
  eprint        = {2606.09965},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AR},
  doi           = {10.48550/arXiv.2606.09965},
  url           = {https://arxiv.org/abs/2606.09965}
}
```

---

No license file is included. Contact the authors before redistributing or modifying the source.
