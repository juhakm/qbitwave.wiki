# Space of a Bitstring Universe

## Bitstring as Invariant Substrate

Let  
`B ∈ {0,1}^N`  
be a finite bitstring of length `N`. This is the invariant information substrate. It does not evolve — only the interpretation changes.

---

## Interpretation Function

An **interpretation** is a function:  
```
I: {0,1}^N → ℂ^M
```
It maps the bitstring into a wavefunction using:

- `k`: Block size (bits per amplitude)
- `P`: Parsing rule (e.g. signed float, phase encoding)
- `D`: Domain mapping (e.g. spatial coordinate or phase)
- `N`: Normalization rule (e.g. L2 norm)

We write:  
```
I_{k,P,D,N}(B) = Ψ_B ∈ ℂ^M
```
with `M = N / k`.

---

## Observer Class and Interpretation Space

Let `O` be the set of all possible interpretations an observer might apply:  
```
O = { I_{k,P,D,N} | admissible k, P, D, N }
```

Each `I ∈ O` defines a unique physical reality consistent with the same underlying bitstring `B`.

---

## Observational Equivalence

Define an equivalence relation over interpretations:  
```
I₁ ~ I₂  ⇔  |I₁(B)|² = |I₂(B)|²
```

Two interpretations are **observationally equivalent** if they yield the same probability distribution. They differ only in unobservable phase or internal coordinate details.

---

## Emergence and Optimality

Define a scoring function:  
```
S(I, B) = H(Ψ_B)
```
where `H` measures entropy, regularity, or structure.

Then the **emergent interpretation** is the one that maximizes the score:  
```
I* = argmax_{I ∈ O} S(I, B)
```

This formalizes why certain block sizes or decoding schemes "emerge" naturally — they extract maximal structure from `B`.

---

## Summary Table

| Symbol     | Meaning                                        |
|------------|------------------------------------------------|
| `B`        | Bitstring (invariant substrate)                |
| `I`        | Interpretation function                        |
| `O`        | Set of all possible interpretations            |
| `Ψ_B`      | Wavefunction derived from `B` via interpretation |
| `H`        | Entropy or structure score                     |
| `I*`       | Emergent (most informative) interpretation     |
| `~`        | Observational equivalence relation             |

---

## Remarks

- This framework supports emergent wavefunctions, not pre-defined ones.
- Block size is not hardcoded; it is part of the observer's decoding strategy.
- One bitstring may support multiple interpretations — but only those maximizing structure are likely to be meaningful to embedded observers.
