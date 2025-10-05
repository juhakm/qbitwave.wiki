# The QBitwave Project: Emergence from Entropy

The **QBitwave** unifies the **classical bitstring** and the **quantum wavefunction** into a single, information-theoretic entity.  
It is both discrete and continuous — a bit-level substrate that *produces* a smooth, emergent wavefunction from its own internal structure.


## What Is a QBitwave?

A **QBitwave** is a finite binary string that, when interpreted through an informational lens, gives rise to:

- Complex **amplitudes** and **phases** (via internal encoding)
- **Probabilistic** and **wave-like** behavior  
- **Entropic evolution** over time
- **Emergent resolution** — detail grows naturally with entropy

There is no external Hilbert space.  
The wavefunction is **not imposed** — it *emerges* directly from the bitstring’s structure.



## How It Works

At **zero entropy**, the QBitwave is perfectly uniform (`000000...` or `111111...`), representing a pure, structureless state.

As bits flip or are restructured, patterns arise — and from these patterns, smooth amplitude variations and phase relationships emerge.  
The QBitwave framework interprets these patterns as *self-generated wavefunctions.*

### Core Principles

| Concept | Description |
|----------|-------------|
| **Amplitude** | Derived from contiguous bit-blocks interpreted as signed real values in `[-1,1)`. |
| **Phase** | Emerges from local differences and correlations across blocks. |
| **Entropy** | Computed from both the bit-level (syntactic) and amplitude-level (wavefunction) distributions. |
| **Compressibility** | Fourier-domain measure of structure and predictability. |
| **Resolution** | Not fixed — increases with informational richness (entropy). |

All transformations — mutation, interference, or structural evolution — act purely on the bitstring.  
The resulting amplitudes are *interpreted*, not imposed.


## Why It Matters

The QBitwave eliminates the need for predefined physics.  
Instead, **reality begins as pure information**, and physical laws *emerge as statistical regularities* within that information.

- There is no fundamental distinction between “data” and “wavefunction.”  
- The universe can be viewed as the continuous unfolding of structured information - wavefunction and its discretized equivalence bitstrings.
- Complexity, probability, and geometry all arise from information itself.



## Recent Developments

The latest version (2025) introduces:

- **Wave-preserving reconstruction** — consecutive bits are decoded into ordered real amplitudes, preserving the spatial continuity of the original data.
- **Dynamic bitstring updates** via `set_bitstring()`, enabling smooth reanalysis when information changes.
- **Interactive sine-wave emergence demo** (`examples/increasing_entropy.py`), showing how a smooth bit-encoded wave evolves as higher frequencies are introduced.
- **Entropy and compressibility tracking** during evolution.
- **Fourier-based structure detection**, linking entropy collapse to geometric singularities (in theoretical applications).


## Example: Emergent Sine Wave

```python
from qbitwave import QBitwave
from qbitwave.examples.increasing_entropy import sine_bitstring

num_samples = 256
basis_size = 16
bitstring = sine_bitstring(num_samples, basis_size, freqs=[1])

qbit = QBitwave(bitstring=bitstring, fixed_basis_size=basis_size)

# Reconstruct and visualize amplitudes
amps = qbit.get_amplitudes()
