# Generic Twit-Based Modulo-$(2^n \pm \delta)$ RNS Multiplier

[![Paper](https://img.shields.io/badge/Paper-arXiv%3A2606.09965-b31b1b)](https://arxiv.org/abs/2606.09965)
![Language](https://img.shields.io/badge/HDL-Verilog-3776AB)
![Research area](https://img.shields.io/badge/Research-Computer%20Arithmetic-596579)

**Reference RTL for a generic twit-based modular multiplication framework for Residue Number Systems (RNS).** The design targets moduli of the form $m=2^n\pm\delta$ and uses a two-valued digit (*twit*) to incorporate modular correction into the operand representation. Instead of computing a full-width binary product and reducing it afterward, the architecture generates **modular partial products**, accumulates them in **carry-save form**, and performs a **twit-compatible final modular addition**.

This repository accompanies the research paper:

> **S. Gorgin, A. Sadr, B. Salami, and D. Rahmati**,  
> “A Generic Modulo-$(2^n\pm\delta)$ RNS Multiplier Based on Twit Representation,” 2026.  
> **[Paper (arXiv)](https://arxiv.org/abs/2606.09965)** · **[PDF](https://arxiv.org/pdf/2606.09965)** · **[DOI](https://doi.org/10.48550/arXiv.2606.09965)**

## Highlights

- **Generic modulus family:** a common architectural framework for $2^n-\delta$ and $2^n+\delta$, with the admissible range $0\le\delta\le 2^{n-1}-1$.
- **Twit-compatible arithmetic:** an $n$-bit binary word plus one two-valued digit represents the modular correction $0$ or $\pm\delta$.
- **Modular partial products:** operand groups contain at most three binary control bits each, allowing each partial-product output bit to be expressed as a function of at most six binary inputs (suitable for LUT6 mapping on FPGAs).
- **Carry-save accumulation:** a compressor tree combines partial products while postponing full carry propagation until final addition.
- **Overflow folding:** optional *squeezing* reduces wider carry-save intermediates when needed.
- **RNS scalability:** arithmetic is independent across residue channels, allowing parallel implementations for different moduli.

> [!IMPORTANT]
> Here, **generic** means support for the specified $2^n\pm\delta$ family over the admissible $\delta$ range; it does **not** mean support for every arbitrary modulus. The *algorithmic framework* is generic, while the included RTL consists of concrete implementations. Consult the HDL files for the exact instantiated configurations.

## How the multiplier works

For a residue channel with modulus $m=2^n\pm\delta$, the objective is to compute

$$
P=(A\times B)\bmod m.
$$

A twit-encoded operand combines an $n$-bit unsigned binary part with a correction term:

$$
A\equiv a+\tau_A(\pm\delta)\pmod m,\qquad \tau_A\in\{0,1\},
$$

and likewise for $B$. The correction sign corresponds to the selected modulus family. The architecture processes these encoded operands directly.

```mermaid
flowchart TD
    A["Twit-encoded operands A and B"] --> B["1. Operand splitting"]
    B --> C["2. Weighted modular partial-product generation"]
    C --> D["3. Compressor-tree / carry-save reduction"]
    D --> E{"Overflow requires squeezing?"}
    E -->|Yes| F["Fold overflow into modular range"]
    F --> E
    E -->|No| G["4. Twit-compatible final modular addition"]
    G --> H["Modular product P"]
```

| Stage | Description |
| --- | --- |
| **1 — Operand splitting** | Split each operand into groups. The least-significant group contains its twit and two low-order binary bits; subsequent groups contain up to three binary bits. |
| **2 — Modular partial-product generation** | Generate weighted local products directly in the target modulus, avoiding a separate full-width multiply-then-reduce path. |
| **3 — Multi-operand reduction** | Compress the local products using carry-save structures (e.g., 3:2 or 4:2 compressors) until two operands remain. |
| **4 — Final modular addition** | Fold overflow contributions as needed and resolve the final carry-save pair using twit-compatible correction and a final carry-propagate addition. |

For operand width $n$, the number of operand groups and modular partial products per channel are

$$
\Gamma=1+\left\lceil\frac{n-2}{3}\right\rceil,
\qquad N_{\mathrm{PP}}=\Gamma^2.
$$

| Channel parameter $n$ | Operand groups $\Gamma$ | Partial products $\Gamma^2$ | Evaluation in the paper |
| :---: | :---: | :---: | --- |
| 5 | 2 | 4 | Detailed 12-modulus RNS case study |
| 8 | 3 | 9 | Representative $\delta$ configurations |
| 11 | 4 | 16 | Representative $\delta$ configurations |

**Design note:** the paper uses the operand-splitting *principle*, but **not** the classical three-multiplication Karatsuba optimization. Its approach retains the local products and accumulates them in a structured modular datapath.

## Representative RNS configuration

For $n=5$, the paper studies the following **pairwise-coprime** 12-modulus set:

$$
\mathcal M=\{17,19,23,29,31,1024,35,37,39,41,43,47\}.
$$

Eleven channels are of the form $2^5\pm\delta$, where $\delta\in\{1,3,5,7,9,11,13,15\}$. The remaining channel is the power-of-two modulus $1024=2^{10}$; it is **not** a $2^5\pm\delta$ channel.

The resulting RNS dynamic range is

$$
M=\prod_{m_i\in\mathcal M}m_i
=28{,}620{,}324{,}425{,}937{,}054{,}720
>2^{64}.
$$

This example shows how relatively narrow residue channels can collectively offer a dynamic range exceeding 64 bits.

### Numerical examples

The following *arithmetic* examples are taken from the paper; they are not commands or claims about the names of RTL testbenches:

| Modulus | Operands | Expected modular product |
| --- | --- | --- |
| $m=2^5+15=47$ | $A=42$, $B=21$ | $(42\times21)\bmod47=36$ |
| $m=2^5-15=17$ | $A=12$, $B=4$ | $(12\times4)\bmod17=14$ |

When testing the RTL, encode the input and interpret the output according to the twit convention of the corresponding module; a raw HDL bit vector need not be a conventional canonical residue.

## Reported evaluation results

The paper compares the proposed multiplier with re-implemented generic modular-multiplier baselines under a common synthesis flow (**Synopsys Design Compiler**, **FreePDK 45 nm**). Across the evaluated configurations, the paper reports the following **average reductions relative to the compared baselines**:

| Metric | Reported average reduction | Interpretation |
| --- | ---: | --- |
| Critical-path delay | **20.5%** | Lower delay |
| Cell area | **13.2%** | Smaller area |
| Power | **28.0%** | Lower power |

The experimental study covers the detailed $n=5$ case and representative $\delta$ values for $n=8$ and $n=11$. A further system-level case study evaluates end-to-end latency in MAC-dominated workloads. These figures are **paper-reported ASIC synthesis results**, **not FPGA measurements or guarantees for every modulus or implementation**. Refer to the paper for individual configurations, baselines, methodology, and detailed results.

## Repository contents

```text
Generic-Twit-Based-Multiplier/
├── HDL Codes/       # Verilog HDL implementations
└── README.md        # Project documentation
```

Browse the source: **[HDL Codes/](./HDL%20Codes/)**.

The directory contains the implementation files associated with the study. Individual top-level modules, file dependencies, supported configurations, and any available testbenches should be identified from the HDL source files before running a simulation or synthesis flow.

## Getting started

**1. Clone the repository**

```bash
git clone https://github.com/GorginSaeid/Generic-Twit-Based-Multiplier.git
cd Generic-Twit-Based-Multiplier
```

**2. Inspect the HDL implementations**

Open [`HDL Codes/`](./HDL%20Codes/) and select the files corresponding to the required modulus and design variant. Inspect the module declarations to determine the top-level module, dependencies, port widths, and twit encoding.

**3. Simulate or synthesize using your HDL toolchain**

The RTL can be examined using a Verilog-capable simulator and synthesizer. For functional validation, compare the decoded hardware output against a software reference:

$$
P_{\mathrm{ref}}=(A\times B)\bmod m.
$$

Test both modulus signs, boundary residue values, and the twit control values valid for the selected implementation. This README deliberately does **not** prescribe a specific simulator command or synthesis top module: a verified, repository-wide one-command run procedure is not currently documented. The **45 nm synthesis figures** in the paper additionally depend on its reported technology library, constraints, and synthesis settings.

## Citation

If this work or its RTL is useful in your research, please cite:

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

## Research and collaboration

Questions, corrections, and research discussions about twit-based modular arithmetic, RNS architectures, and hardware implementations are welcome through [GitHub Issues](https://github.com/GorginSaeid/Generic-Twit-Based-Multiplier/issues).

## License

**No explicit license file is currently provided at the repository root.** Public access to source code does not, by itself, establish permission for redistribution or modification. Please contact the authors regarding reuse until a license is published.
