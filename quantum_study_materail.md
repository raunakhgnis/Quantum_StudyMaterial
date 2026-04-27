# Quantum Computing: Comprehensive Study Guide
## From Classical to Quantum Information Science

**Course Code:** 23CS3203 - Quantum Computing  
**Difficulty Level:** Advanced  
**Prerequisites:** Linear Algebra, Complex Numbers, Discrete Mathematics

---

## Quick Navigation

| Course Outcome | Topics | Key Concepts |
|---|---|---|
| **CO1** | Quantum Mechanics Fundamentals | Superposition, Entanglement, Qubits, Bloch Sphere, Measurement |
| **CO2** | Quantum Gates & Circuits | Single/Multi-qubit gates, Entanglement, Circuit Design, Logic Gates |
| **CO3** | Quantum Algorithms | Deutsch-Jozsa, Simon's, Shor's, Grover's, QFT, Superdense Coding |
| **CO4** | QML & Cryptography | Unsupervised/Supervised Learning, QML Algorithms, Quantum Cryptography |

---

## Table of Contents
1. [CO1: Fundamentals of Quantum Mechanics](#co1-fundamentals)
2. [CO2: Quantum States, Gates, and Circuits](#co2-quantum-gates-circuits)
3. [CO3: Quantum Algorithms](#co3-quantum-algorithms)
4. [CO4: Quantum Machine Learning and Cryptography](#co4-qml-cryptography)
5. [Quick Reference Guide](#quick-reference)
6. [Resources and Further Reading](#resources)

---

# CO1: Fundamentals of Quantum Mechanics {#co1-fundamentals}

## 1.1 Introduction: Why Quantum Computing?

### The Computation Revolution

The world of computation stands at a crossroads. Classical computers, built on billions of transistors, have reached fundamental physical limits. Meanwhile, quantum computers promise exponential speedups for specific problems. Understanding quantum computing requires fundamentally rethinking how information is processed.

### Classical vs Quantum Computing

**Classical Computing (What You Know):**
- **Information Unit:** Bits (0 or 1) - definite states
- **State Space:** N bits can represent one of 2^N distinct values at any time
- **Determinism:** Same input always produces same output
- **Processing:** Sequential or limited parallelism
- **Physical Limit:** Moore's Law plateau (~2 nm transistor limit)
- **Example:** Your laptop with 64-bit processor: can process one 64-bit number at a time

**Quantum Computing (The New Paradigm):**
- **Information Unit:** Qubits (quantum bits) - superposition of 0 and 1
- **State Space:** N qubits span 2^N-dimensional Hilbert space
- **Interference:** Results computed through quantum interference
- **Parallelism:** Process 2^N states simultaneously
- **Quantum Effects:** Superposition, Entanglement, Interference
- **Example:** 64 qubits can represent all 2^64 numbers in superposition

### Key Differences Table - Detailed

| Aspect | Classical | Quantum | Implication |
|--------|-----------|---------|-------------|
| **Basic Unit** | Bit (0 or 1) | Qubit (\|0⟩, \|1⟩, superposition) | Quantum: 2^n possibilities from n bits |
| **State Space** | N bits → 2^N distinct states | N qubits → 2^N dimensional space | Exponential scaling |
| **Operations** | Boolean logic (AND, OR, NOT) | Unitary transformations (reversible) | All quantum operations reversible |
| **Measurement** | Direct readout (no change) | Probabilistic collapse | Can't read all info without destroying it |
| **Copying** | Easy (COPY gate) | Impossible (No-cloning theorem) | Fundamental difference from classical |
| **Error Rate** | ~10^-17 (very low) | ~10^-3 (higher, improving) | Active research area |
| **Applications** | Everything general-purpose | Specific hard problems | Search, factoring, optimization, simulation |

### Why Quantum Computing Matters

**Where Quantum Excels:**
1. **Factoring Large Numbers** (Shor's Algorithm) - breaks RSA encryption
2. **Unstructured Search** (Grover's Algorithm) - quadratic speedup
3. **Quantum Simulation** - simulating quantum systems naturally
4. **Optimization** - finding global minima in complex landscapes
5. **Machine Learning** - pattern recognition with exponential feature space

**Current Limitations (NISQ Era):**
- NISQ = Noisy Intermediate-Scale Quantum (50-1000 qubits)
- Error rates: ~0.1-1% per gate
- Decoherence: qubits lose quantum properties in microseconds
- No quantum error correction yet (requires 1000+ qubits per logical qubit)
- Most current algorithms not yet practical advantage

### Key Differences Table

| Aspect | Classical | Quantum |
| Aspect | Classical | Quantum |
|--------|-----------|---------|
| Basic Unit | Bit (0 or 1) | Qubit (|0⟩, |1⟩, or superposition) |
| State Space | N bits → 2^N distinct states | N qubits → 2^N dimensional Hilbert space |
| Operations | Boolean logic gates | Unitary transformations |
| Measurement | Direct readout | Probabilistic collapse |
| Copying | Easy (COPY gate) | Impossible (No-cloning theorem) |

## 1.2 Core Quantum Phenomena (The Foundation)

### 1.2.1 Superposition - The Most Important Concept

**Simple Explanation:**
A quantum system can exist in multiple states **simultaneously** until you measure it. This is fundamentally different from classical uncertainty - the quantum object truly exists in all possible states at once.

**Everyday (Misleading) Analogy:**
- **WRONG:** "Like a coin spinning - we don't know if it's heads or tails until it lands"
- **Why It's Wrong:** The coin is always either heads or tails while spinning; we just don't know. But a qubit is actually BOTH 0 and 1 simultaneously!

**Better Analogy:**
Think of a musical chord. A chord is multiple notes playing **at the same time**. A qubit in superposition is like those notes - both exist together. When you measure, you hear only one note (and the chord collapses).

**Mathematical Representation:**

For a single qubit:
```
|ψ⟩ = α|0⟩ + β|1⟩
```

**Interpretation:**
- α: Complex amplitude for state |0⟩
- β: Complex amplitude for state |1⟩
- |α|² = Probability of measuring 0
- |β|² = Probability of measuring 1
- **Constraint:** |α|² + |β|² = 1 (total probability = 100%)

**Concrete Example 1: Equal Superposition**
```
|+⟩ = (1/√2)|0⟩ + (1/√2)|1⟩

Interpretation:
- 50% chance to measure 0
- 50% chance to measure 1
- State is equally balanced
```

**Concrete Example 2: Biased Superposition**
```
|ψ⟩ = (√3/2)|0⟩ + (1/2)|1⟩

Probabilities:
- |√3/2|² = 3/4 = 75% chance of measuring 0
- |1/2|² = 1/4 = 25% chance of measuring 1
```

**Why This Matters for Quantum Computing:**
```
Classical 3 bits: 000 (one possibility at a time)
Quantum 3 qubits: (1/√8)(|000⟩+|001⟩+|010⟩+|011⟩+|100⟩+|101⟩+|110⟩+|111⟩)

All 8 possibilities exist simultaneously!
This is the basis of quantum speedup.
```

**Computer Science Perspective:**
- Classical: Store one value in 3 bits
- Quantum: Process all 8 values in parallel (conceptually)
- Challenge: How to extract useful info from this superposition?

---

### 1.2.2 Entanglement - The Spooky Connection

**Simple Explanation:**
Two or more qubits become so interdependent that measuring one instantly affects the others, no matter the distance. Einstein called this "spooky action at a distance."

**Real-World Intuition:**
Imagine two magic coins:
- When you flip coin A and get heads, coin B always shows tails
- When you flip coin A and get tails, coin B always shows heads
- This works even if coin B is on the other side of the universe!
- PLUS: Neither coin has a predetermined state until you measure

**Mathematical Example - Bell State:**
```
|Φ⁺⟩ = (1/√2)(|00⟩ + |11⟩)

Interpretation:
- Either both qubits are 0, or both are 1
- 50-50 probability for each outcome
- You never get |01⟩ or |10⟩
- Measuring first qubit instantly determines second qubit!

If you measure qubit 1 and get 0:
  → Qubit 2 is definitely 0 (50% collapse probability)

If you measure qubit 1 and get 1:
  → Qubit 2 is definitely 1 (50% collapse probability)
```

**Why It's Not Classical Correlation:**
```
Classical correlation example:
- Two boxes: one contains a red ball, one contains a blue ball
- Can't know which is which until you open one
- But the balls were already determined before opening!

Quantum entanglement:
- Before measurement: no definite state exists
- Measurement creates the outcome
- Non-local influence: measuring one qubit affects the other
- Violates Bell inequalities (proven quantum ≠ local realism)
```

**Mathematical Properties:**
- Cannot be factored into separate qubit states
- Requires 2^n complex numbers for n entangled qubits
- Strongest form of quantum correlation
- Essential for quantum advantage in most algorithms

**Practical Example - Creating Entanglement:**
```
Start: |00⟩ (both qubits in state 0)

Apply Hadamard to first qubit:
  → (1/√2)(|0⟩ + |1⟩)|0⟩

Apply CNOT (first controls second):
  → (1/√2)(|00⟩ + |11⟩)  ← Entangled!
```

**Why Entanglement Matters:**
1. Foundation of quantum teleportation
2. Enables quantum cryptography
3. Source of quantum advantage in algorithms
4. Allows coordination without communication
5. Resource for quantum error correction

---

### 1.2.3 Quantum Tunneling - Crossing Barriers

**Simple Explanation:**
A particle can pass through an energy barrier that would be impossible to cross classically. It's like a ball penetrating through a wall without breaking it.

**Classical Intuition:**
- Ball rolling toward a hill: needs enough energy to climb over
- Not enough energy? Ball rolls back down
- Always stays on same side of barrier

**Quantum Reality:**
- Electron approaching energy barrier: wave function extends through barrier
- Even if E < V (not enough energy), there's non-zero probability beyond barrier
- Probability decreases exponentially with barrier width/height

**Mathematical Basis:**
```
Wave function satisfies Schrödinger equation:
-ℏ²/(2m) d²ψ/dx² + V(x)ψ = Eψ

In barrier region (E < V):
ψ(x) ∝ exp(-κx) where κ = √(2m(V-E))/ℏ

Wave function exponentially decays but doesn't vanish
```

**Tunneling Probability:**
```
P(tunneling) ≈ exp(-2κa)

Where:
- a: barrier width
- κ: decay constant (depends on particle mass and barrier height)
- Higher barrier or wider barrier: exponentially smaller probability
```

**Application to Quantum Computing:**

**Quantum Annealing (D-Wave, etc.):**
```
Problem: Find minimum of energy landscape with many local minima

Classical annealing: Easily trapped in local minima
Quantum annealing: Uses tunneling to escape local minima

Mechanism:
1. Heat system to explore broadly
2. Cool down slowly
3. Quantum tunneling allows jumping between minima
4. More likely to find global minimum
```

**Adiabatic Quantum Computing:**
- Uses controlled evolution with tunneling
- Can solve optimization problems
- Current D-Wave systems use this approach

---

### 1.2.4 Quantum Teleportation - Star Trek Physics!

**Simple Explanation:**
Transfer the exact quantum state from one qubit to another using entanglement and classical communication. Not faster-than-light (requires classical channel), but no direct interaction needed.

**What It Is:**
- Quantum state transported from Alice to Bob
- Original state destroyed (no-cloning theorem)
- Requires: pre-shared entanglement + 2 classical bits sent
- Fidelity: Perfect (100%)

**What It's NOT:**
- NOT faster-than-light communication (requires classical bits)
- NOT duplication of qubits
- NOT moving the physical qubit

**Protocol (Detailed):**

```
Initial Setup:
1. Alice has qubit in unknown state |ψ⟩ (to be teleported)
2. Alice and Bob share entangled pair (Bell state): |Φ⁺⟩ = (|00⟩+|11⟩)/√2

Step 1 - Bell Measurement (Alice):
1. Perform Bell measurement on her two qubits
2. Get 2 classical bits as result (00, 01, 10, or 11)
3. Send these 2 bits to Bob (classical channel)

Step 2 - Correction (Bob):
1. Based on received 2 bits, apply correction operation:
   - 00: Apply I (do nothing)
   - 01: Apply X (bit flip)
   - 10: Apply Z (phase flip)
   - 11: Apply ZX (both)
2. Bob's qubit now has state |ψ⟩
```

**Circuit Representation:**
```
Alice's qubit: |ψ⟩──────────●────H──╱╱──┐ (2 classical bits to Bob)
                            │      │
Alice's half of entangled:─────────⊕────╱╱──┤
                               
Bob's half of entangled:──────[correction]──|ψ⟩ (output)
                          (based on 2 bits)
```

**Why This Works - The Math:**

```
Initial state:
|ψ⟩ ⊗ (1/√2)(|00⟩+|11⟩) = (1/√2)(|ψ00⟩ + |ψ11⟩)

Apply Bell measurement circuitry:
Result can be expressed as:
(1/2)(|00⟩⟨00| + |01⟩⟨01| + |10⟩⟨10| + |11⟩⟨11|) ⊗ σ|ψ⟩

Where σ ∈ {I, X, Z, ZX} depending on measurement result
Bob applies σ† to recover |ψ⟩
```

**Why It's Important:**
1. Foundation for quantum networks
2. Key primitive in quantum algorithms
3. Enables quantum communication protocols
4. Used in quantum repeaters for long-distance communication

**Practical Limitations:**
- Requires high-fidelity Bell measurement
- Requires reliable classical communication
- Entanglement generation must be high-quality
- Current success rate: ~90-99% (improving)

---

## 1.3 Quantum Information Basics

### 1.3.1 Quantum Bits (Qubits)

**Physical Realizations:**
- Spin of electrons (↑, ↓)
- Polarization of photons (H, V)
- Energy levels of atoms
- Superconducting circuits
- Trapped ions
- Topological states

**Mathematical Definition:**
A qubit is a two-level quantum system with basis states |0⟩ and |1⟩.

General state:
```
|ψ⟩ = α|0⟩ + β|1⟩
```

Where α, β ∈ ℂ and |α|² + |β|² = 1

### 1.3.2 Dirac Notation (Bra-Ket)

**Kets (Column Vectors):**
```
|0⟩ = [1]    |1⟩ = [0]
      [0]          [1]

|ψ⟩ = [α]  = α|0⟩ + β|1⟩
      [β]
```

**Bras (Row Vectors):**
```
⟨0| = [1 0]    ⟨1| = [0 1]

⟨ψ| = [α* β*]  (complex conjugate transpose)
```

**Inner Product (Bracket):**
```
⟨φ|ψ⟩ = scalar (overlap/probability amplitude)

Example:
⟨0|0⟩ = 1    (orthonormal)
⟨0|1⟩ = 0
```

**Outer Product:**
```
|ψ⟩⟨φ| = matrix (operator/projection)

|0⟩⟨0| = [1 0]  (projects onto |0⟩)
         [0 0]
```

**Why This Notation?**
- Compact and intuitive
- Clear distinction between states (kets) and dual states (bras)
- Natural representation of quantum operations
- Standard in quantum physics and quantum computing

### 1.3.3 Bloch Sphere Representation - Visualizing Qubits

**Why Bloch Sphere?**
Single qubits have 2 complex degrees of freedom (α and β), but constrained:
- Normalization: |α|² + |β|² = 1 (1 constraint)
- Global phase: overall phase is unobservable (1 constraint)
- Result: 2D surface (sphere)

**The Bloch Sphere - A Perfect Visualization:**

Imagine a unit sphere. Every point on its surface represents a valid single-qubit state.

**Standard Basis Points:**
```
North Pole (+Z): |0⟩ 
  State: (1)|0⟩ + (0)|1⟩
  Position: (0, 0, 1)

South Pole (-Z): |1⟩
  State: (0)|0⟩ + (1)|1⟩
  Position: (0, 0, -1)

+X Axis: |+⟩ = (|0⟩ + |1⟩)/√2
  Position: (1, 0, 0)
  Equal superposition, constructive interference

-X Axis: |-⟩ = (|0⟩ - |1⟩)/√2
  Position: (-1, 0, 0)
  Equal superposition, destructive interference

+Y Axis: |+i⟩ = (|0⟩ + i|1⟩)/√2
  Position: (0, 1, 0)

-Y Axis: |-i⟩ = (|0⟩ - i|1⟩)/√2
  Position: (0, -1, 0)
```

**Mathematical Parameterization:**
```
Any qubit state can be written:
|ψ⟩ = cos(θ/2)|0⟩ + e^(iφ)sin(θ/2)|1⟩

Where:
θ ∈ [0, π]: polar angle (north pole to south pole)
φ ∈ [0, 2π): azimuthal angle (around Z-axis)

This maps perfectly to Bloch sphere coordinates:
x = sin(θ)cos(φ)
y = sin(θ)sin(φ)
z = cos(θ)
```

**Intuitive Understanding:**

```
θ = 0 (north pole |0⟩):
  |ψ⟩ = 1·|0⟩ + 0·|1⟩
  100% probability of measuring 0

θ = π/2 (equator):
  |ψ⟩ = (1/√2)|0⟩ + e^(iφ)(1/√2)|1⟩
  50-50 superposition, phase varies with φ

θ = π (south pole |1⟩):
  |ψ⟩ = 0·|0⟩ + 1·|1⟩
  100% probability of measuring 1

θ = π/2, φ = 0 (point |+⟩):
  |ψ⟩ = (|0⟩ + |1⟩)/√2
  Constructive interference

θ = π/2, φ = π (point |-⟩):
  |ψ⟩ = (|0⟩ - |1⟩)/√2
  Destructive interference (note the minus sign!)
```

**Quantum Gates as Rotations:**

```
Hadamard H: 180° rotation around X+Z axis diagonal
  Swaps computational basis ↔ Hadamard basis

Pauli X: 180° rotation around X-axis
  Flips state (north pole ↔ south pole)

Pauli Z: 180° rotation around Z-axis
  Adds -π phase to |1⟩ component

Rx(θ): θ rotation around X-axis
Ry(θ): θ rotation around Y-axis
Rz(θ): θ rotation around Z-axis

General fact: Any single-qubit unitary = rotation on Bloch sphere
```

**Measurement on Bloch Sphere:**

When you measure in Z-basis (computational basis):
- If state is at north pole |0⟩: always get 0
- If state is at south pole |1⟩: always get 1
- If state is anywhere on equator: 50-50 chance

**Key Insight:** Measurement always collapses to north or south pole
(in Z-basis measurement)

**Limitations of Bloch Sphere:**

The Bloch sphere is **only for single qubits!**

For 2+ qubits:
- Cannot visualize entanglement
- Multi-qubit states live in exponentially large Hilbert space
- No general geometric interpretation

Example for 2 qubits: Need 4D complex vectors (8 real numbers minus constraints)
- Can't draw this!

**Practical Uses:**

1. **Algorithm Visualization:** Show how state evolves through circuit
2. **Measurement Basis Understanding:** Different measurement axes
3. **Intuition Building:** Geometric understanding of quantum gates
4. **Teaching:** Communicating quantum concepts visually

---

## 1.4 Multi-Qubit Systems (Scaling Up)

### 1.4.1 Tensor Product (⊗)

**Combining Independent Qubits:**

For two qubits in states |ψ⟩ = α|0⟩ + β|1⟩ and |φ⟩ = γ|0⟩ + δ|1⟩:

```
|ψ⟩ ⊗ |φ⟩ = αγ|00⟩ + αδ|01⟩ + βγ|10⟩ + βδ|11⟩
```

**Example:**
```
|+⟩ ⊗ |0⟩ = (1/√2)(|0⟩ + |1⟩) ⊗ |0⟩
         = (1/√2)(|00⟩ + |10⟩)
```

**Computational Basis for n Qubits:**
```
2 qubits: {|00⟩, |01⟩, |10⟩, |11⟩}  (4 basis states)
3 qubits: {|000⟩, |001⟩, ..., |111⟩} (8 basis states)
n qubits: 2^n basis states
```

### 1.4.2 Kronecker Product

**Matrix Representation of Tensor Product:**

For matrices A (m×n) and B (p×q):

```
A ⊗ B = [a₁₁B  a₁₂B  ...  a₁ₙB]
        [a₂₁B  a₂₂B  ...  a₂ₙB]
        [  ⋮      ⋮    ⋱    ⋮  ]
        [aₘ₁B  aₘ₂B  ...  aₘₙB]
```

Result is (mp × nq) matrix.

**Example:**
```
|0⟩ ⊗ |1⟩ = [1] ⊗ [0] = [0]
            [0]   [1]   [1]
                        [0]
                        [0]

This represents |01⟩ in the 4D Hilbert space
```

**Gate Operations:**
```
X ⊗ I = [0 1] ⊗ [1 0] = [0 0 1 0]
        [1 0]   [0 1]   [0 0 0 1]
                        [1 0 0 0]
                        [0 1 0 0]

This applies X gate to first qubit, identity to second
```

---

## 1.5 Quantum Measurements

### 1.5.1 Measurement Postulate

**Projective Measurement:**

When measuring in computational basis {|0⟩, |1⟩}:

State before: |ψ⟩ = α|0⟩ + β|1⟩

Measurement outcomes:
- Result 0 with probability |α|²  →  state collapses to |0⟩
- Result 1 with probability |β|²  →  state collapses to |1⟩

**Key Properties:**
- Measurement is destructive (irreversible)
- Probabilistic outcomes
- State collapses to measured eigenstate
- Cannot extract all information from unknown quantum state

### 1.5.2 Measurement in Different Bases

**Z-basis (Computational):**
```
|0⟩, |1⟩
```

**X-basis (Hadamard):**
```
|+⟩ = (|0⟩ + |1⟩)/√2
|-⟩ = (|0⟩ - |1⟩)/√2
```

**Y-basis:**
```
|+i⟩ = (|0⟩ + i|1⟩)/√2
|-i⟩ = (|0⟩ - i|1⟩)/√2
```

**Choosing Measurement Basis:**
Different bases extract different information. Measuring in X-basis is equivalent to applying Hadamard gate then measuring in Z-basis.

### 1.5.3 Multi-Qubit Measurements

**Partial Measurement:**
Can measure subset of qubits, leaving others in superposition.

**Example:**
```
|ψ⟩ = (1/√2)(|00⟩ + |11⟩)  (entangled state)

Measure first qubit:
- Result 0 (prob 50%) → second qubit collapses to |0⟩
- Result 1 (prob 50%) → second qubit collapses to |1⟩
```

---

## 1.6 Quantum Operations

### 1.6.1 Unitary Operations

**Definition:** Operations on qubits must be unitary (reversible).

A matrix U is unitary if:
```
U†U = UU† = I
```

Where U† is conjugate transpose.

**Properties:**
- Preserves normalization (probabilities sum to 1)
- Reversible (U† is the inverse)
- Represents quantum gates

### 1.6.2 Common Single-Qubit Gates

**Pauli Gates:**

```
X (NOT) = [0 1]    |0⟩ → |1⟩
          [1 0]    |1⟩ → |0⟩

Y = [0  -i]    |0⟩ → i|1⟩
    [i   0]    |1⟩ → -i|0⟩

Z = [1  0]     |0⟩ → |0⟩
    [0 -1]     |1⟩ → -|1⟩ (phase flip)
```

**Hadamard Gate:**
```
H = (1/√2)[1  1]    Creates equal superposition
          [1 -1]

H|0⟩ = |+⟩ = (|0⟩ + |1⟩)/√2
H|1⟩ = |-⟩ = (|0⟩ - |1⟩)/√2
```

**Phase Gates:**
```
S = [1  0]     (π/2 phase)
    [0  i]

T = [1  0]     (π/4 phase)
    [0  e^(iπ/4)]
```

**Rotation Gates:**
```
Rx(θ) = [cos(θ/2)   -i·sin(θ/2)]
        [-i·sin(θ/2)  cos(θ/2)]

Ry(θ) = [cos(θ/2)  -sin(θ/2)]
        [sin(θ/2)   cos(θ/2)]

Rz(θ) = [e^(-iθ/2)  0        ]
        [0          e^(iθ/2)]
```

### 1.6.3 No-Cloning Theorem

**Statement:** It is impossible to create an identical copy of an arbitrary unknown quantum state.

**Proof Sketch:**
Assume cloning operation U exists:
```
U(|ψ⟩ ⊗ |0⟩) = |ψ⟩ ⊗ |ψ⟩
```

For two different states |φ⟩ and |χ⟩, unitary operations preserve inner products:
```
⟨φ|χ⟩ = ⟨φ ⊗ φ|χ ⊗ χ⟩ = ⟨φ|χ⟩²
```

This only holds if ⟨φ|χ⟩ = 0 or 1 (orthogonal or identical states).

**Implications:**
- Cannot copy unknown quantum states
- Quantum information is different from classical
- Enables quantum cryptography (eavesdropping detection)
- Measurement destroys quantum information

---

## 1.7 Quantum Parallelism

**Concept:** Quantum computers can evaluate functions on multiple inputs simultaneously.

**Example:**
Classical: To evaluate f(0) and f(1), need 2 evaluations
Quantum: Can evaluate both in one operation using superposition

**Setup:**
```
|x⟩|y⟩ → |x⟩|y ⊕ f(x)⟩  (quantum oracle)

Input: (|0⟩ + |1⟩)/√2 ⊗ |0⟩
       = (|00⟩ + |10⟩)/√2

Output: (|0⟩|f(0)⟩ + |1⟩|f(1)⟩)/√2
```

**Measurement Challenge:**
- Measuring destroys superposition
- Only get one output value
- Need quantum interference to extract global properties

This is why quantum algorithms are designed to extract global properties (periodicity, structure) rather than individual function values.

---

## 1.8 Quantum Decoherence and Error

**Decoherence:** Interaction with environment destroys quantum properties.

**Sources:**
- Thermal fluctuations
- Electromagnetic interference
- Imperfect gate operations
- Measurement apparatus coupling

**Timescales:**
- Coherence time: ~100 μs to several seconds (varies by technology)
- Gate time: ~10 ns to 100 μs
- Need: coherence time >> gate time × circuit depth

**Error Correction:**
- Quantum error correction codes (surface codes, stabilizer codes)
- Requires overhead of extra qubits
- Active area of research

---

## 1.9 Key Takeaways for CO1

1. **Qubits vs Bits:** Qubits enable superposition and entanglement, creating exponential state spaces
2. **Mathematical Framework:** Dirac notation, tensor products, unitary operations
3. **Bloch Sphere:** Geometric visualization of single-qubit states
4. **Measurement:** Probabilistic, destructive, basis-dependent
5. **No-Cloning:** Fundamental difference from classical information
6. **Quantum Parallelism:** Foundation for quantum algorithms, but requires clever interference

---

# CO2: Quantum States, Gates, and Circuits {#co2-quantum-gates-circuits}

## 2.1 Single Qubit Gates (Detailed)

### 2.1.1 Pauli Gates Family

**X Gate (Bit Flip):**
```
X = σx = [0 1]
         [1 0]

Action: X|0⟩ = |1⟩, X|1⟩ = |0⟩

On Bloch Sphere: 180° rotation around X-axis
```

**Y Gate:**
```
Y = σy = [0  -i]
         [i   0]

Action: Y|0⟩ = i|1⟩, Y|1⟩ = -i|0⟩

On Bloch Sphere: 180° rotation around Y-axis
```

**Z Gate (Phase Flip):**
```
Z = σz = [1   0]
         [0  -1]

Action: Z|0⟩ = |0⟩, Z|1⟩ = -|1⟩

On Bloch Sphere: 180° rotation around Z-axis
```

**Properties:**
- All are Hermitian: X† = X, Y† = Y, Z† = Z
- All are unitary
- All square to identity: X² = Y² = Z² = I
- Anticommute: XY = -YX, YZ = -ZY, ZX = -XZ

### 2.1.2 Hadamard Gate (Detailed)

```
H = (1/√2)[1   1]
          [1  -1]

H|0⟩ = (1/√2)(|0⟩ + |1⟩) = |+⟩
H|1⟩ = (1/√2)(|0⟩ - |1⟩) = |-⟩

H|+⟩ = |0⟩
H|-⟩ = |1⟩
```

**Key Properties:**
- Self-inverse: H² = I
- Creates equal superposition from basis states
- Basis transformation: computational ↔ Hadamard basis
- Foundation of many quantum algorithms

**Geometric Interpretation:**
- 180° rotation around axis halfway between X and Z axes
- Maps Z-basis to X-basis and vice versa

### 2.1.3 Phase Gates

**S Gate (Phase gate, √Z):**
```
S = [1  0]
    [0  i]

S|0⟩ = |0⟩
S|1⟩ = i|1⟩

S² = Z
```

**T Gate (π/8 gate, √S):**
```
T = [1  0         ]
    [0  e^(iπ/4) ]

T|0⟩ = |0⟩
T|1⟩ = e^(iπ/4)|1⟩

T² = S
```

**Importance:**
- T gate is not Clifford (together with H and S, forms universal set)
- Needed for universal quantum computation
- Difficult to implement fault-tolerantly

### 2.1.4 Arbitrary Single-Qubit Rotations

**General Form:**
Any single-qubit unitary can be decomposed:
```
U = e^(iα)Rz(β)Ry(γ)Rz(δ)
```

**Rotation Gates:**
```
Rx(θ) = cos(θ/2)I - i·sin(θ/2)X
Ry(θ) = cos(θ/2)I - i·sin(θ/2)Y
Rz(θ) = cos(θ/2)I - i·sin(θ/2)Z
```

**Matrix Forms:**
```
Rx(θ) = [cos(θ/2)   -i·sin(θ/2)]
        [-i·sin(θ/2)  cos(θ/2)  ]

Ry(θ) = [cos(θ/2)  -sin(θ/2)]
        [sin(θ/2)   cos(θ/2)]

Rz(θ) = [e^(-iθ/2)    0      ]
        [0          e^(iθ/2) ]
```

**On Bloch Sphere:**
Each Rk(θ) rotates the state by angle θ around the k-axis.

---

## 2.2 Multi-Qubit Gates and Entanglement

### 2.2.1 CNOT Gate (Controlled-NOT)

**Definition:**
```
CNOT = CX = [1 0 0 0]
            [0 1 0 0]
            [0 0 0 1]
            [0 0 1 0]

Action: |control⟩|target⟩ → |control⟩|target ⊕ control⟩

CNOT|00⟩ = |00⟩
CNOT|01⟩ = |01⟩
CNOT|10⟩ = |11⟩  (flips target)
CNOT|11⟩ = |10⟩  (flips target)
```

**Circuit Notation:**
```
control: ──●──
           │
target:  ──⊕──
```

**Creating Entanglement:**
```
Input:  (H ⊗ I)|00⟩ = (1/√2)(|00⟩ + |10⟩)
Output: CNOT(H ⊗ I)|00⟩ = (1/√2)(|00⟩ + |11⟩) = |Φ⁺⟩

This is a Bell state (maximally entangled)!
```

**Properties:**
- Reversible (self-inverse)
- Classical analog: XOR with control
- Can create/destroy entanglement
- Universal for classical computation

### 2.2.2 Bell States (EPR Pairs)

**The Four Bell States:**
```
|Φ⁺⟩ = (1/√2)(|00⟩ + |11⟩)
|Φ⁻⟩ = (1/√2)(|00⟩ - |11⟩)
|Ψ⁺⟩ = (1/√2)(|01⟩ + |10⟩)
|Ψ⁻⟩ = (1/√2)(|01⟩ - |10⟩)
```

**Generation Circuits:**
```
|Φ⁺⟩: H──●──     |Φ⁻⟩: H──●──
      |  |            |  |
      0──⊕──           0──⊕──Z──

|Ψ⁺⟩: H──●──     |Ψ⁻⟩: H──●──
      |  |            |  |
      1──⊕──           1──⊕──Z──
```

**Properties:**
- Maximally entangled (cannot factor into product states)
- Form orthonormal basis for 2-qubit space
- Violate Bell inequalities (prove quantum mechanics ≠ local realism)
- Used in teleportation, superdense coding, cryptography

### 2.2.3 Controlled Gates (General)

**Controlled-U Gate:**
```
If control = |0⟩: do nothing to target
If control = |1⟩: apply U to target

Matrix form (4×4):
[I  0]
[0  U]
```

**Common Controlled Gates:**
- CNOT (Controlled-X)
- CZ (Controlled-Z)
- C-Phase
- Controlled-Y
- Toffoli (double-controlled-X)

**Multi-Control Gates:**
Toffoli (CCNOT):
```
|a⟩|b⟩|c⟩ → |a⟩|b⟩|c ⊕ (a AND b)⟩

Only flips target if both controls are 1
```

### 2.2.4 SWAP Gate

```
SWAP = [1 0 0 0]
       [0 0 1 0]
       [0 1 0 0]
       [0 0 0 1]

SWAP|01⟩ = |10⟩
SWAP|10⟩ = |01⟩

Circuit: ──×──  or  ──────●──────
         ──×──      ──●───⊕───●──
                      │       │
                      ⊕───●───⊕
```

**Decomposition:**
```
SWAP = (CNOT₁₂)(CNOT₂₁)(CNOT₁₂)
```

---

## 2.3 Quantum Circuits

### 2.3.1 Circuit Model

**Quantum Circuit = Sequence of Gates + Measurements**

**Components:**
1. **Qubits:** Horizontal lines (wires)
2. **Gates:** Boxes or symbols on wires
3. **Measurements:** Meter symbol
4. **Classical bits:** Double lines

**Example Circuit:**
```
q0: ──H────●────M─→ c0
           │    
q1: ───────⊕────M─→ c1

Reads as: 
1. Apply Hadamard to q0
2. CNOT with q0=control, q1=target
3. Measure both qubits
```

**Time Flow:**
- Left to right
- All gates at same vertical position act simultaneously (if on different qubits)

### 2.3.2 Circuit Depth and Width

**Width:** Number of qubits

**Depth:** Number of time steps (layers of gates)

**Example:**
```
q0: ──H────X────Z──  
           │        
q1: ───────●────H──  

q2: ──Y────────────  

Width = 3
Depth = 3 (H&Y), (X-control), (Z&H)
```

**Importance:**
- Shallow circuits = less decoherence
- Narrow circuits = fewer qubits needed
- Trade-offs in algorithm design

### 2.3.3 Quantum Circuit Applications

**Bell State Preparation:**
```
|00⟩ ──H────●──  → |Φ⁺⟩
            │
       ─────⊕──
```

**GHZ State (3-qubit entanglement):**
```
|000⟩ ──H────●────●──  → (|000⟩ + |111⟩)/√2
             │    │
        ─────⊕────┼──
                  │
        ──────────⊕──
```

**Quantum Teleportation Circuit:**
```
|ψ⟩ ────────●────H──M─→ c0
            │        │
|0⟩ ──H──●──⊕────────M─→ c1
         │           │ │
|0⟩ ─────⊕──────────X─Z──  (teleported state)
```

---

## 2.4 Universal Gate Sets

### 2.4.1 Classical Universal Gates

**Classical:**
- NAND alone is universal
- OR alone is universal
- {AND, NOT} is universal

**Any classical circuit can be built from these.**

### 2.4.2 Quantum Universal Gates

**Solovay-Kitaev Theorem:** Any single-qubit unitary can be approximated to arbitrary precision using finite gate set.

**Common Universal Sets:**

**1. {H, T, CNOT}**
- H: Hadamard
- T: π/8 phase gate
- CNOT: Two-qubit entangling gate

**2. {Rx, Ry, Rz, CNOT}**
- Continuous rotation gates
- More natural for some implementations

**3. {CNOT, U3}**
- U3: arbitrary single-qubit rotation
- Minimal universal set

**4. {Toffoli, H}**
- Universal for quantum computation
- Toffoli alone is classically universal

**Why These Sets?**
- Need both single-qubit and multi-qubit operations
- Must generate non-Clifford gates (e.g., T gate)
- Clifford gates alone can be efficiently simulated classically

### 2.4.3 Clifford Group

**Clifford Gates:** {H, S, CNOT}

**Properties:**
- Map Pauli operators to Pauli operators
- Can be efficiently simulated classically (Gottesman-Knill theorem)
- Important for error correction
- Not sufficient for quantum advantage

**Why Add T?**
{Clifford + T} is universal and enables quantum advantage.

---

## 2.5 Quantum Logic and Gate Synthesis

### 2.5.1 Boolean Functions in Quantum

**Classical Reversible Gates:**

**Truth Table to Quantum:**
```
Classical AND: requires ancilla for reversibility

Toffoli: |a⟩|b⟩|c⟩ → |a⟩|b⟩|c ⊕ (a AND b)⟩

To compute AND:
Input: |a⟩|b⟩|0⟩
Output: |a⟩|b⟩|a AND b⟩
```

**Reversible Computation:**
- All quantum gates are reversible
- Classical irreversible gates need extra qubits (garbage bits)
- Bennett's method: compute, copy result, uncompute

### 2.5.2 Quantum Logic Functions

**Oracle Function:**
```
Uf: |x⟩|y⟩ → |x⟩|y ⊕ f(x)⟩
```

**Phase Oracle:**
```
Of: |x⟩ → (-1)^f(x)|x⟩
```

**Conversion:**
```
Phase oracle from standard oracle:
Apply Uf with target in |−⟩ = (|0⟩ − |1⟩)/√2

|x⟩|−⟩ → |x⟩(|f(x)⟩ − |1⊕f(x)⟩)/√2
       = (-1)^f(x)|x⟩|−⟩
```

### 2.5.3 Minimal Gate Sets for Logic

**For Arbitrary Boolean Function f:**

**Method 1: Classical Circuit → Toffoli Gates**
1. Convert to reversible classical circuit
2. Implement each gate with Toffoli
3. Add Hadamards for quantum parallelism

**Method 2: Truth Table → Quantum Circuit**
1. For each row where f(x) = 1:
2. Add multi-controlled NOT targeting result qubit
3. Controls check if input matches row

**Example: OR function**
```
f(x₀, x₁) = x₀ OR x₁

Circuit:
|x₀⟩──────●────────
          │
|x₁⟩──────●────────
          │
|0⟩───X───⊕───X────  (result)
```

### 2.5.4 Gate Decomposition

**Decomposing Multi-Qubit Gates:**

**General Principle:**
Any n-qubit unitary can be decomposed into:
- Single-qubit gates
- CNOT gates

**Example: Toffoli Decomposition**
```
Toffoli = Controlled-Controlled-X

Can be built using:
- 6 CNOTs
- 7 T gates  
- Several Hadamard and other single-qubit gates
```

**Optimization Goals:**
- Minimize gate count
- Minimize circuit depth
- Minimize T-gate count (expensive for fault-tolerance)

---

## 2.6 Quantum Cryptography Gates

### 2.6.1 BB84 Protocol Gates

**Quantum Key Distribution:**

**Bases:**
- Rectilinear (Z-basis): {|0⟩, |1⟩}
- Diagonal (X-basis): {|+⟩, |−⟩}

**Gates Used:**
```
Prepare in Z-basis: Use |0⟩ or |1⟩ directly
Prepare in X-basis: Apply H to |0⟩ or |1⟩

Measure in Z-basis: Direct measurement
Measure in X-basis: Apply H, then measure
```

**Circuit:**
```
Classical bit b, basis choice r:

If r=0 (Z-basis):
|0⟩ ──[if b=1: X]── (measure Z)

If r=1 (X-basis):  
|0⟩ ──[if b=1: X]──H── (measure Z)
```

### 2.6.2 Bit Commitment (Quantum)

**Concept:** Alice commits to a bit value without revealing it.

**Simplified Protocol:**
1. Alice prepares qubits based on secret bit
2. Sends to Bob (commits)
3. Later reveals measurement basis (opens)

**Security:**
- Classical: Information-theoretic secure commitment impossible
- Quantum: Also impossible (Mayers-Lo-Chau theorem)
- But useful in larger protocols

---

## 2.7 Key Takeaways for CO2

1. **Single-Qubit Gates:** Pauli, Hadamard, Phase, Rotations
2. **Multi-Qubit Gates:** CNOT creates entanglement, essential for quantum advantage
3. **Universal Sets:** {H, T, CNOT} or similar combinations enable any computation
4. **Circuit Model:** Standard framework for quantum algorithms
5. **Quantum Logic:** Reversible computation, oracles, phase kickback
6. **Gate Decomposition:** Any unitary can be built from universal set

---

# CO3: Quantum Algorithms {#co3-quantum-algorithms}

## 3.1 Deutsch-Jozsa Algorithm

### 3.1.1 Problem Statement

**Given:** A function f: {0,1}ⁿ → {0,1} that is either:
- **Constant:** f(x) = 0 for all x, or f(x) = 1 for all x
- **Balanced:** f(x) = 0 for exactly half the inputs

**Goal:** Determine which type with minimum queries.

**Classical Complexity:**
- Worst case: 2^(n-1) + 1 queries
- Need to check more than half the inputs

**Quantum Complexity:** 1 query! (exponential speedup)

### 3.1.2 Algorithm

**Circuit:**
```
|0⟩^⊗n ──H^⊗n────●────H^⊗n──M──
                 │            
|1⟩    ──H───────Uf───────────
```

**Steps:**

1. **Initialize:**
   ```
   |ψ₀⟩ = |0⟩^⊗n|1⟩
   ```

2. **Apply Hadamard to all qubits:**
   ```
   |ψ₁⟩ = H^⊗n|0⟩^⊗n ⊗ H|1⟩
        = (1/√2ⁿ) Σₓ|x⟩ ⊗ |−⟩
   ```

3. **Apply Oracle Uf:**
   ```
   |ψ₂⟩ = (1/√2ⁿ) Σₓ(-1)^f(x)|x⟩ ⊗ |−⟩
   ```

4. **Apply Hadamard to input register:**
   ```
   |ψ₃⟩ = H^⊗n[(1/√2ⁿ) Σₓ(-1)^f(x)|x⟩]
   ```

5. **Measure:**
   - If f is constant: Measure |0⟩^⊗n with probability 1
   - If f is balanced: Measure something other than |0⟩^⊗n

### 3.1.3 Mathematical Analysis

**After oracle, before final Hadamard:**
```
|ψ₂⟩ = (1/√2ⁿ) Σₓ(-1)^f(x)|x⟩
```

**Final Hadamard transforms:**
```
H^⊗n|x⟩ = (1/√2ⁿ) Σᵧ(-1)^(x·y)|y⟩

where x·y = x₀y₀ ⊕ x₁y₁ ⊕ ... ⊕ xₙ₋₁yₙ₋₁ (bitwise AND + XOR)
```

**Final state:**
```
|ψ₃⟩ = (1/2ⁿ) Σₓ Σᵧ (-1)^f(x)(-1)^(x·y)|y⟩
     = (1/2ⁿ) Σᵧ [Σₓ(-1)^f(x)(-1)^(x·y)]|y⟩
```

**For y = 0⟩^⊗n:**
```
Amplitude = (1/2ⁿ) Σₓ(-1)^f(x)

If f constant: All terms have same sign → amplitude = ±1
If f balanced: Equal +1 and -1 terms → amplitude = 0
```

**Conclusion:**
- Constant f → definitely measure |0⟩^⊗n
- Balanced f → never measure |0⟩^⊗n

### 3.1.4 Implementation Notes

**Key Insight:** Quantum parallelism evaluates f on all 2ⁿ inputs simultaneously, then quantum interference cancels wrong answers.

**Limitations:**
- Promise problem (must guarantee f is constant or balanced)
- Only determines global property
- Not practical for real-world problems (no natural problems have this promise)

**Historical Importance:**
- First quantum algorithm showing exponential speedup
- Demonstrated quantum parallelism + interference
- Precursor to more practical algorithms

---

## 3.2 Bernstein-Vazirani Algorithm

### 3.2.1 Problem Statement

**Given:** f(x) = s·x (mod 2) for unknown bit string s
- s·x = s₀x₀ ⊕ s₁x₁ ⊕ ... ⊕ sₙ₋₁xₙ₋₁

**Goal:** Find the secret string s

**Classical Complexity:** n queries (query each bit position)

**Quantum Complexity:** 1 query!

### 3.2.2 Algorithm

**Circuit:** (Same structure as Deutsch-Jozsa)
```
|0⟩^⊗n ──H^⊗n────●────H^⊗n──M── → s
                 │            
|1⟩    ──H───────Uf───────────
```

**Analysis:**

After oracle:
```
|ψ₂⟩ = (1/√2ⁿ) Σₓ(-1)^(s·x)|x⟩
```

After final Hadamard:
```
|ψ₃⟩ = (1/2ⁿ) Σₓ Σᵧ(-1)^(s·x)(-1)^(x·y)|y⟩
     = (1/2ⁿ) Σᵧ[Σₓ(-1)^(x·(s⊕y))]|y⟩
```

**Key observation:**
```
Σₓ(-1)^(x·(s⊕y)) = 2ⁿ if s⊕y = 0 (i.e., y = s)
                  = 0   otherwise
```

**Result:** Measure |s⟩ with probability 1!

### 3.2.3 Why It Works

The final Hadamard performs a **quantum Fourier transform** that extracts the period/pattern from the oracle's phase encoding.

**Classical analogy:** Need to probe each bit separately
**Quantum:** All bits extracted at once through superposition + interference

---

## 3.3 Simon's Algorithm

### 3.3.1 Problem Statement

**Given:** f: {0,1}ⁿ → {0,1}ⁿ with promise:
- f(x) = f(y) if and only if x⊕y ∈ {0, s}
- s ≠ 0 (secret period)

**Goal:** Find the secret string s

**Classical Complexity:** Ω(2^(n/2)) queries

**Quantum Complexity:** O(n) queries (exponential speedup!)

### 3.3.2 Algorithm

**Circuit:**
```
|0⟩^⊗n ──H^⊗n────●────H^⊗n──M── → y
                 │            
|0⟩^⊗n ──────────Uf──────────────
```

**Single Run:**

1. Apply H^⊗n to input register
2. Apply Uf (creates superposition of f(x) and f(x⊕s))
3. Apply H^⊗n to input register
4. Measure to get y such that y·s = 0 (mod 2)

**Result:** Each measurement gives one linear equation:
```
y₁·s = 0
y₂·s = 0
...
yₙ₋₁·s = 0
```

**Solve System:**
After ~n measurements, solve system of linear equations over GF(2) to find s.

### 3.3.3 Mathematical Details

**After Oracle:**
```
|ψ₂⟩ = (1/√2ⁿ) Σₓ|x⟩|f(x)⟩

Assuming f(x) = f(x⊕s), this becomes:
     = (1/√2^(n+1)) Σₓ(|x⟩ + |x⊕s⟩)|f(x)⟩
```

**After Final Hadamard:**
```
H^⊗n(|x⟩ + |x⊕s⟩) = (1/√2ⁿ) Σᵧ[(-1)^(x·y) + (-1)^((x⊕s)·y)]|y⟩
                    = (1/√2ⁿ) Σᵧ(-1)^(x·y)[1 + (-1)^(s·y)]|y⟩
```

**Key Observation:**
- If s·y = 1: amplitude is 0 (destructive interference)
- If s·y = 0: amplitude is doubled (constructive interference)

**Therefore:** Only measure y where y·s = 0 (mod 2)

### 3.3.4 Importance

**Historical:**
- First algorithm with exponential speedup for non-promise problem structure
- Inspired Shor's algorithm (period finding)
- Showed quantum computers could solve "hidden subgroup" problems

**Theoretical:**
- Foundation for period-finding
- Oracle separation between BQP and BPP

---

## 3.4 Quantum Fourier Transform (QFT)

### 3.4.1 Definition

**Classical Fourier Transform:**
Maps time domain → frequency domain

**Quantum Fourier Transform:**
Maps computational basis states → Fourier basis states

**Mathematical Definition:**
```
QFT|j⟩ = (1/√2ⁿ) Σₖ₌₀^(2ⁿ-1) e^(2πijk/2ⁿ)|k⟩
```

**Matrix Form (n qubits):**
```
QFTₙ = (1/√2ⁿ)[ωᵏʲ]  where ω = e^(2πi/2ⁿ), k,j ∈ {0,...,2ⁿ-1}
```

### 3.4.2 Product Representation

**Key Insight:** QFT has efficient product form

For |j⟩ = |j₁j₂...jₙ⟩ (binary):
```
QFT|j⟩ = (1/√2ⁿ)(|0⟩ + e^(2πi·0.jₙ)|1⟩)
                 (|0⟩ + e^(2πi·0.jₙ₋₁jₙ)|1⟩)
                 ...
                 (|0⟩ + e^(2πi·0.j₁j₂...jₙ)|1⟩)
```

Where 0.jₖjₖ₊₁...jₙ means jₖ/2 + jₖ₊₁/4 + ... + jₙ/2^(n-k+1)

### 3.4.3 Circuit Implementation

**QFT Circuit:**
```
|j₁⟩──H──R₂──R₃──...──Rₙ────────────────×──|k₁⟩
         │   │       │                 │
|j₂⟩─────●───┼──H──R₂──...──Rₙ₋₁────×──┼──|k₂⟩
             │      │       │       │  │
|j₃⟩─────────●──────●───H──R₂─...──┼──×──|k₃⟩
                                    │
...                                 │
|jₙ⟩────────────────────────────H───×─────|kₙ⟩

Where Rₖ = [1    0        ]  (controlled-phase gate)
           [0  e^(2πi/2ᵏ)]
```

**Complexity:**
- Classical FFT: O(n·2ⁿ) operations
- Quantum QFT: O(n²) quantum gates
- Exponential speedup!

**But:** Measuring QFT output only gives one sample (not full Fourier coefficients)

### 3.4.4 Applications

1. **Phase Estimation** (next section)
2. **Shor's Algorithm** (period finding)
3. **Quantum Simulation**
4. **HHL Algorithm** (linear systems)

---

## 3.5 Shor's Algorithm

### 3.5.1 Problem: Integer Factorization

**Input:** Composite number N
**Output:** Non-trivial factor of N

**Classical:** No known polynomial-time algorithm
- Best: General Number Field Sieve, exp(O(∛(ln N ln ln N)))
- Cryptography (RSA) relies on this hardness

**Quantum (Shor's):** Polynomial time O((log N)³)
- Breaks RSA encryption!

### 3.5.2 Reduction to Period Finding

**Key Insight:** Factoring reduces to finding period of modular exponentiation

**Classical Reduction:**
1. Pick random a < N
2. Find period r of f(x) = a^x mod N
3. If r is even and a^(r/2) ≠ -1 (mod N):
   - GCD(a^(r/2) ± 1, N) gives factors
4. Repeat if failed

**Quantum Part:** Find period r efficiently!

### 3.5.3 Quantum Period Finding

**Problem:** Given f(x) = a^x mod N, find smallest r such that a^r ≡ 1 (mod N)

**Algorithm:**

1. **Initialize:**
   ```
   |0⟩^⊗n|0⟩^⊗m  (n ~ 2log₂N qubits, m ~ log₂N qubits)
   ```

2. **Create Superposition:**
   ```
   H^⊗n|0⟩^⊗n ⊗ |0⟩^⊗m
   = (1/√2ⁿ) Σₓ₌₀^(2ⁿ-1) |x⟩|0⟩
   ```

3. **Apply Modular Exponentiation Oracle:**
   ```
   Uₐ,N: |x⟩|0⟩ → |x⟩|a^x mod N⟩
   ```
   
   Result:
   ```
   (1/√2ⁿ) Σₓ |x⟩|a^x mod N⟩
   ```

4. **Measure Second Register:**
   Measures some value y = a^x₀ mod N
   
   First register collapses to superposition of all x where a^x = y:
   ```
   |ψ⟩ ∝ Σₖ |x₀ + kr⟩  (k such that x₀+kr < 2ⁿ)
   ```

5. **Apply QFT to First Register:**
   ```
   QFT|ψ⟩ produces peaks at multiples of 2ⁿ/r
   ```

6. **Measure First Register:**
   Get c such that c ≈ k·2ⁿ/r for some integer k
   
7. **Classical Post-Processing:**
   - Use continued fractions to extract r from c/2ⁿ
   - Verify and use r to find factors

### 3.5.4 Why It Works (Simplified)

**After measurement of second register:**
State is periodic with period r:
```
|ψ⟩ ∝ Σₖ |x₀ + kr⟩
```

**QFT of periodic function:**
Concentrates amplitude at frequencies 1/r, 2/r, 3/r, ...
In our case: 2ⁿ/r, 2·2ⁿ/r, 3·2ⁿ/r, ...

**Measurement gives:** High probability of measuring near these peaks

**Continued Fractions:** Efficiently recovers r from measured value

### 3.5.5 Complete Example (Small)

**Factor N = 15 using a = 7:**

1. Period of f(x) = 7^x mod 15:
   ```
   7¹ = 7
   7² = 49 mod 15 = 4
   7³ = 28 mod 15 = 13
   7⁴ = 91 mod 15 = 1  ← period r = 4
   ```

2. Check: r is even and 7^(r/2) = 7² = 4 ≠ -1 (mod 15) ✓

3. Compute GCD:
   ```
   GCD(7² - 1, 15) = GCD(48, 15) = 3
   GCD(7² + 1, 15) = GCD(50, 15) = 5
   ```

4. **Result:** Factors are 3 and 5!

### 3.5.6 Complexity Analysis

**Steps:**
1. Random selection: O(1)
2. Quantum period finding: O((log N)²) gates
3. Classical post-processing: O((log N)³)
4. Repeat ~O(1) times on average

**Total: O((log N)³)** polynomial in input size

**Comparison:**
- Classical: exponential
- Quantum: polynomial
- **Exponential speedup!**

### 3.5.7 Impact

**Cryptography:**
- Breaks RSA (widely used encryption)
- Breaks Diffie-Hellman key exchange
- Breaks elliptic curve cryptography

**Post-Quantum Cryptography:**
- Lattice-based crypto
- Code-based crypto
- Multivariate crypto
- Hash-based signatures

---

## 3.6 Grover's Algorithm

### 3.6.1 Problem: Unstructured Search

**Input:** Database of N items, one marked item
**Goal:** Find the marked item

**Classical:** Need O(N) queries (check each item)
**Quantum (Grover):** O(√N) queries (quadratic speedup)

### 3.6.2 Algorithm Overview

**Oracle:** 
```
Uω|x⟩ = (-1)^f(x)|x⟩

where f(x) = 1 if x is the marked item, 0 otherwise
```

**Grover Iteration = Oracle + Diffusion:**
```
G = (2|ψ⟩⟨ψ| - I) · Uω
  = Diffusion operator · Oracle
```

Where |ψ⟩ = H^⊗n|0⟩^⊗n = equal superposition

**Algorithm:**

1. **Initialize:**
   ```
   |ψ₀⟩ = H^⊗n|0⟩^⊗n = (1/√N) Σₓ|x⟩
   ```

2. **Repeat ~π√N/4 times:**
   - Apply Oracle Uω
   - Apply Diffusion operator

3. **Measure** → find marked item with high probability

### 3.6.3 Geometric Interpretation

**2D Subspace:**
- |ω⟩: marked state
- |s⟩: equal superposition of unmarked states

**Initial State:**
```
|ψ₀⟩ ≈ |s⟩ + (1/√N)|ω⟩
```

**Each Grover Iteration:**
Rotates state by ~2θ toward |ω⟩, where sin(θ) = 1/√N

**After k iterations:**
State is at angle ~(2k+1)θ from |s⟩

**Optimal k:** 
```
(2k+1)θ ≈ π/2
k ≈ π/(4θ) ≈ π√N/4
```

### 3.6.4 Circuit Implementation

**Oracle (example for specific ω):**
```
For ω = 101 (in 3-qubit system):
|q₀⟩────●────
         │
|q₁⟩────┼────
         │
|q₂⟩────●────
         │
|aux⟩───Z────  (phase flip if all match)
```

**Diffusion Operator:**
```
D = 2|ψ⟩⟨ψ| - I
  = H^⊗n(2|0⟩⟨0| - I)H^⊗n

Circuit:
──H──X──●──X──H──  (repeat for each qubit)
        │
    Multi-controlled-Z
```

### 3.6.5 Mathematical Analysis

**Oracle Action:**
```
Uω|ψ⟩ = |ψ⟩ - 2|ω⟩
```
(Reflects about hyperplane orthogonal to |ω⟩)

**Diffusion Action:**
```
D|ψ⟩ = 2|ψ₀⟩⟨ψ₀|ψ⟩ - |ψ⟩
```
(Reflects about |ψ₀⟩)

**Combined:**
G = D·Uω is rotation in 2D plane spanned by {|ω⟩, |s⟩}

**Success Probability after k iterations:**
```
P(success) = sin²((2k+1)θ)

Maximized when (2k+1)θ ≈ π/2
```

### 3.6.6 Applications

1. **Database Search:** Original problem
2. **SAT Solving:** Find satisfying assignment
3. **Constraint Satisfaction:** Find solution to constraints
4. **Amplitude Amplification:** Boost success probability of any algorithm
5. **Collision Finding:** Birthday paradox applications

### 3.6.7 Optimality

**Theorem (BBBV):** Any quantum algorithm for unstructured search requires Ω(√N) queries.

**Grover's algorithm is optimal** (up to constants)!

---

## 3.7 Superdense Coding

### 3.7.1 Problem

**Goal:** Send 2 classical bits using 1 qubit (with shared entanglement)

**Classical Limit:** 1 qubit can send 1 classical bit

**Quantum:** With prior entanglement, can send 2 classical bits!

### 3.7.2 Protocol

**Setup:**
Alice and Bob share Bell state:
```
|Φ⁺⟩ = (|00⟩ + |11⟩)/√2
```

**Encoding (Alice):**
To send 2 bits b₁b₂, apply gate to her qubit:

```
00 → I    (do nothing)      → |Φ⁺⟩
01 → X    (bit flip)        → |Ψ⁺⟩
10 → Z    (phase flip)      → |Φ⁻⟩
11 → XZ   (both)            → |Ψ⁻⟩
```

Result:
```
00: |Φ⁺⟩ = (|00⟩ + |11⟩)/√2
01: |Ψ⁺⟩ = (|01⟩ + |10⟩)/√2
10: |Φ⁻⟩ = (|00⟩ - |11⟩)/√2
11: |Ψ⁻⟩ = (|01⟩ - |10⟩)/√2
```

**Decoding (Bob):**
Performs Bell measurement (distinguishes four Bell states)

**Circuit:**
```
Alice's qubit:  [encoding]──→──CNOT──H──M₁── → b₁
                               │         
Bob's qubit:    ───────────→───⊕─────M₂── → b₂
```

**Result:** Bob learns both bits b₁ and b₂!

### 3.7.3 Why It Works

**Key:** Bell states are orthonormal basis for 2-qubit space
- Can perfectly distinguish them
- Each state encodes 2 bits of information
- Entanglement allows this "compression"

**Comparison to Classical:**
- Classical: 1 qubit → 1 bit (|0⟩ or |1⟩)
- Quantum with entanglement: 1 qubit → 2 bits

**Important:** 
- Requires pre-shared entanglement
- Total resources: 2 qubits (1 transmitted + 1 pre-shared)
- Not faster-than-light communication (need classical channel for qubit transmission)

---

## 3.8 Implementation with Python and Qiskit

### 3.8.1 Setting Up Environment

**Install Qiskit:**
```bash
pip install qiskit qiskit-aer qiskit-ibm-runtime
pip install matplotlib pylatexenc
```

**Import Libraries:**
```python
from qiskit import QuantumCircuit, QuantumRegister, ClassicalRegister
from qiskit import transpile
from qiskit_aer import AerSimulator
from qiskit.visualization import plot_histogram, plot_bloch_multivector
import numpy as np
```

### 3.8.2 Basic Circuit Creation

**Simple Quantum Circuit:**
```python
# Create circuit with 2 qubits and 2 classical bits
qc = QuantumCircuit(2, 2)

# Add gates
qc.h(0)           # Hadamard on qubit 0
qc.cx(0, 1)       # CNOT: control=0, target=1
qc.measure([0,1], [0,1])  # Measure both qubits

# Draw circuit
print(qc.draw())
```

### 3.8.3 Simulation

**Running on Simulator:**
```python
# Create simulator
simulator = AerSimulator()

# Transpile circuit for simulator
compiled_circuit = transpile(qc, simulator)

# Run simulation
job = simulator.run(compiled_circuit, shots=1000)
result = job.result()

# Get counts
counts = result.get_counts()
print(counts)

# Visualize
plot_histogram(counts)
```

### 3.8.4 Implementing Deutsch-Jozsa

```python
def deutsch_jozsa(n, oracle_type='constant'):
    """
    n: number of input qubits
    oracle_type: 'constant' or 'balanced'
    """
    # Create circuit
    qc = QuantumCircuit(n+1, n)
    
    # Initialize
    qc.x(n)  # Flip ancilla to |1⟩
    qc.h(range(n+1))  # Hadamard on all qubits
    
    # Oracle
    if oracle_type == 'constant':
        # Constant 0: do nothing
        pass
    elif oracle_type == 'balanced':
        # Balanced: CNOT from all inputs to ancilla
        for i in range(n):
            qc.cx(i, n)
    
    # Final Hadamard on input qubits
    qc.h(range(n))
    
    # Measure input qubits
    qc.measure(range(n), range(n))
    
    return qc

# Test
circuit = deutsch_jozsa(3, 'balanced')
print(circuit.draw())

# Simulate
simulator = AerSimulator()
compiled = transpile(circuit, simulator)
result = simulator.run(compiled, shots=1000).result()
counts = result.get_counts()
print(f"Results: {counts}")
# Balanced: never get '000'
# Constant: always get '000'
```

### 3.8.5 Implementing Grover's Algorithm

```python
def grover_oracle(marked_states):
    """Create oracle for Grover's algorithm"""
    n = len(marked_states[0])
    qc = QuantumCircuit(n)
    
    for target in marked_states:
        # Flip qubits that are 0 in target
        for i, bit in enumerate(target):
            if bit == '0':
                qc.x(i)
        
        # Multi-controlled Z
        qc.h(n-1)
        qc.mct(list(range(n-1)), n-1)  # Multi-controlled Toffoli
        qc.h(n-1)
        
        # Unflip qubits
        for i, bit in enumerate(target):
            if bit == '0':
                qc.x(i)
    
    return qc

def diffusion_operator(n):
    """Grover diffusion operator"""
    qc = QuantumCircuit(n)
    
    # H on all qubits
    qc.h(range(n))
    
    # X on all qubits
    qc.x(range(n))
    
    # Multi-controlled Z
    qc.h(n-1)
    qc.mct(list(range(n-1)), n-1)
    qc.h(n-1)
    
    # X on all qubits
    qc.x(range(n))
    
    # H on all qubits
    qc.h(range(n))
    
    return qc

def grovers_algorithm(n, marked_states):
    """Complete Grover's algorithm"""
    # Calculate number of iterations
    N = 2**n
    iterations = int(np.pi/4 * np.sqrt(N))
    
    qc = QuantumCircuit(n, n)
    
    # Initialize to equal superposition
    qc.h(range(n))
    
    # Grover iterations
    for _ in range(iterations):
        # Oracle
        qc.compose(grover_oracle(marked_states), inplace=True)
        # Diffusion
        qc.compose(diffusion_operator(n), inplace=True)
    
    # Measure
    qc.measure(range(n), range(n))
    
    return qc

# Example: Search for '101' in 3-qubit space
circuit = grovers_algorithm(3, ['101'])
print(circuit.draw())

# Simulate
simulator = AerSimulator()
compiled = transpile(circuit, simulator)
result = simulator.run(compiled, shots=1000).result()
counts = result.get_counts()
print(f"Results: {counts}")
plot_histogram(counts)
```

### 3.8.6 Quantum Phase Estimation

**Purpose:** Estimate eigenvalue phase of unitary operator

**Problem:** Given unitary U and eigenstate |ψ⟩ where U|ψ⟩ = e^(2πiφ)|ψ⟩, find φ

**Algorithm:**
```python
def qpe(unitary, eigenstate, n_counting):
    """
    Quantum Phase Estimation
    
    unitary: quantum gate/circuit
    eigenstate: QuantumCircuit preparing eigenstate
    n_counting: number of counting qubits (precision)
    """
    n_state = eigenstate.num_qubits
    
    qc = QuantumCircuit(n_counting + n_state, n_counting)
    
    # Initialize eigenstate
    qc.compose(eigenstate, qubits=range(n_counting, n_counting + n_state), inplace=True)
    
    # Initialize counting qubits to superposition
    qc.h(range(n_counting))
    
    # Controlled-U operations
    repetitions = 1
    for counting_qubit in range(n_counting):
        for _ in range(repetitions):
            # Apply controlled-U
            qc.compose(unitary.control(1), 
                      qubits=[counting_qubit] + list(range(n_counting, n_counting + n_state)),
                      inplace=True)
        repetitions *= 2
    
    # Inverse QFT on counting qubits
    qc.compose(qft_dagger(n_counting), qubits=range(n_counting), inplace=True)
    
    # Measure counting qubits
    qc.measure(range(n_counting), range(n_counting))
    
    return qc

def qft_dagger(n):
    """Inverse QFT"""
    qc = QuantumCircuit(n)
    
    for j in range(n//2):
        qc.swap(j, n-j-1)
    
    for j in range(n):
        for m in range(j):
            qc.cp(-np.pi/float(2**(j-m)), m, j)
        qc.h(j)
    
    return qc

# Example: Phase of T gate (π/4)
t_gate = QuantumCircuit(1)
t_gate.t(0)

eigenstate = QuantumCircuit(1)
eigenstate.x(0)  # |1⟩ is eigenstate of T

qpe_circuit = qpe(t_gate, eigenstate, n_counting=3)
```

---

## 3.9 Key Takeaways for CO3

1. **Deutsch-Jozsa:** Exponential speedup for promise problem, demonstrates quantum parallelism
2. **Bernstein-Vazirani:** Direct readout of hidden string, foundation for period finding
3. **Simon's:** First exponential speedup for structured problem, inspired Shor's
4. **QFT:** Efficient quantum Fourier transform, O(n²) vs classical O(n·2ⁿ)
5. **Shor's:** Breaks RSA, polynomial time factoring, uses period finding + QFT
6. **Grover's:** Quadratic speedup for search, provably optimal, many applications
7. **Superdense Coding:** 2 classical bits from 1 qubit + entanglement
8. **Implementation:** Qiskit provides practical tools for algorithm development

---

# CO4: Quantum Machine Learning and Cryptography {#co4-qml-cryptography}

## 4.1 Introduction to Quantum Machine Learning

### 4.1.1 Why Quantum Machine Learning?

**Classical ML Challenges:**
- High-dimensional data (curse of dimensionality)
- Large training sets required
- Computational bottlenecks in optimization

**Quantum Advantages:**
- Exponential state space (2ⁿ dimensions from n qubits)
- Quantum parallelism for data processing
- Quantum sampling from distributions
- Potential speedups in optimization

**Caveats:**
- Loading classical data into quantum states (input bottleneck)
- Measurement limits information extraction
- NISQ era limitations (noise, limited qubits)

### 4.1.2 Quantum Data Encoding

**Basis Encoding:**
```
Classical: x = [x₀, x₁, ..., x_{N-1}]
Quantum: |x⟩ = Σᵢ xᵢ|i⟩  (requires N = 2ⁿ)

Example: [0.5, 0, 0.5, 0.707] → 0.5|00⟩ + 0.5|10⟩ + 0.707|11⟩
```

**Amplitude Encoding:**
```
Encode data in amplitudes of quantum state
d-dimensional vector → log₂(d) qubits

Advantage: Exponential compression
Challenge: State preparation is non-trivial
```

**Angle Encoding:**
```
Encode features as rotation angles
x = [x₁, x₂, ..., xₙ] → Rᵧ(x₁) ⊗ Rᵧ(x₂) ⊗ ... ⊗ Rᵧ(xₙ)|0⟩^⊗n
```

---

## 4.2 Unsupervised Learning

### 4.2.1 Quantum Clustering

**Quantum k-Means:**

**Classical k-Means:**
1. Initialize k centroids
2. Assign points to nearest centroid
3. Update centroids
4. Repeat until convergence

**Quantum Enhancement:**
Use quantum distance calculation (swap test) to speed up nearest-centroid search

**Swap Test Circuit:**
```
|0⟩ ──H────●────H──M── → measure 0 w/ prob. (1 + |⟨ψ|φ⟩|²)/2
           │
|ψ⟩ ───────×───────────
           │
|φ⟩ ───────×───────────
```

**Distance Calculation:**
After measuring ancilla:
- Prob(0) = (1 + |⟨ψ|φ⟩|²)/2
- Distance ∝ 1 - |⟨ψ|φ⟩|²

**Quantum k-Means Steps:**
1. Encode data points as quantum states
2. Use swap test to find nearest centroids
3. Update centroids classically
4. Repeat

**Theoretical Speedup:** For N data points, d dimensions, k clusters
- Classical: O(Nkd) per iteration
- Quantum: O(k log(Nd)) per iteration (with caveats)

### 4.2.2 Quantum PCA

**Principal Component Analysis:** Find directions of maximum variance

**Quantum Approach:**

**Classical PCA:**
1. Compute covariance matrix C
2. Find eigenvectors (principal components)
3. Project data onto top eigenvectors

**Quantum PCA (Density Matrix Exponentiation):**
1. Prepare density matrix ρ = Σᵢ |xᵢ⟩⟨xᵢ|
2. Use quantum phase estimation to find eigenvectors
3. Measurement gives principal components

**Key Algorithm: HHL (Harrow-Hassidim-Lloyd)**
Solves linear systems Ax = b in O(log N) time (exponential speedup!)

**Application to PCA:**
Finding eigenvectors is linear system problem
Quantum speedup possible for certain matrices

### 4.2.3 Quantum Boltzmann Machines

**Classical Boltzmann Machine:**
Stochastic recurrent neural network
Energy function: E(v,h) with visible (v) and hidden (h) units

**Quantum Boltzmann Machine:**
Replace classical stochastic sampling with quantum sampling

**Advantages:**
- Quantum tunneling helps escape local minima
- Potential speedup in sampling
- Richer correlations through entanglement

**Challenges:**
- Preparing thermal quantum states
- Maintaining coherence
- Limited experimental demonstrations

---

## 4.3 Supervised Learning

### 4.3.1 Quantum Support Vector Machines (QSVM)

**Classical SVM:** Find hyperplane that maximizes margin between classes

**Key Idea:** Kernel trick allows non-linear separation
```
K(x, y) = ⟨φ(x)|φ(y)⟩  (kernel function)
```

**Quantum Kernel Methods:**

**Quantum Feature Map:**
```
U(x)|0⟩^⊗n = |φ(x)⟩  (quantum feature state)
```

**Quantum Kernel:**
```
K_quantum(x, y) = |⟨φ(y)|φ(x)⟩|² 
                = |⟨0|U†(y)U(x)|0⟩|²
```

Measured using swap test or direct overlap measurement

**Advantages:**
- Exponentially large feature space (2ⁿ dimensions)
- Hard to compute classically (potential quantum advantage)
- Can capture complex patterns

**QSVM Algorithm:**
1. Choose quantum feature map U(x)
2. Compute quantum kernel matrix K[i,j] = K_quantum(xᵢ, xⱼ)
3. Train classical SVM with quantum kernel
4. Predict using trained model

**Example Feature Map:**
```python
def feature_map(x):
    """Z-Z feature map"""
    qc = QuantumCircuit(2)
    
    # Encode data
    qc.ry(x[0], 0)
    qc.ry(x[1], 1)
    
    # Entangling layer
    qc.cx(0, 1)
    qc.rz(x[0] * x[1], 1)
    qc.cx(0, 1)
    
    return qc
```

### 4.3.2 Quantum Neural Networks (QNN)

**Variational Quantum Circuits (VQC):**

**Structure:**
```
|0⟩^⊗n ──[Encoding(x)]──[Variational(θ)]──[Measurement]── → prediction
```

**Components:**
1. **Encoding Layer:** Maps input x to quantum state
2. **Variational Layer:** Parametrized gates with trainable parameters θ
3. **Measurement:** Extract classical output

**Example Circuit:**
```python
def qnn_circuit(x, theta):
    """Simple QNN circuit"""
    qc = QuantumCircuit(2)
    
    # Encoding layer
    qc.rx(x[0], 0)
    qc.rx(x[1], 1)
    
    # Variational layer 1
    qc.ry(theta[0], 0)
    qc.ry(theta[1], 1)
    qc.cx(0, 1)
    
    # Variational layer 2
    qc.ry(theta[2], 0)
    qc.ry(theta[3], 1)
    
    return qc
```

**Training:**
1. Initialize parameters θ randomly
2. For each training sample (x, y):
   - Prepare circuit with input x and parameters θ
   - Measure output
   - Compute loss L(y_predicted, y_true)
3. Update θ using gradient descent (parameter shift rule)
4. Repeat until convergence

**Parameter Shift Rule:**
For quantum circuits, gradients can be computed:
```
∂⟨O⟩/∂θᵢ = [⟨O⟩(θᵢ + π/2) - ⟨O⟩(θᵢ - π/2)] / 2
```

**Advantages:**
- Natural representation on quantum hardware
- Can exploit quantum correlations
- Potential quantum advantage for certain problems

**Challenges:**
- Barren plateaus (vanishing gradients in deep circuits)
- Limited expressiveness on NISQ devices
- Input/output bottlenecks

### 4.3.3 Quantum Regression

**Linear Regression:** Find w such that y ≈ w^T x

**Quantum Linear Regression (HHL Algorithm):**

**Problem:** Given A, b, find x such that Ax = b

**HHL Steps:**
1. Prepare state |b⟩
2. Phase estimation on e^(iAt) to find eigenvalues
3. Rotate ancilla proportional to 1/λ (eigenvalues)
4. Uncompute phase estimation
5. Measure ancilla

**Result:** Output state proportional to |x⟩

**Complexity:**
- Classical: O(N log N) for N×N matrix
- Quantum: O(log N) (exponential speedup!)

**Caveats:**
- Requires special matrix properties (sparse, well-conditioned)
- Output is quantum state (not classical vector)
- Need multiple copies for tomography

---

## 4.4 Advanced QML Concepts

### 4.4.1 Quantum Boosting

**Boosting:** Combine weak learners into strong learner

**Quantum Boosting:**
Use quantum algorithms to speed up classical boosting

**Example: Quantum-Enhanced AdaBoost:**
1. Train weak classifiers on quantum computer
2. Combine weights using quantum amplitude amplification
3. Achieve quadratic speedup in number of weak learners

### 4.4.2 Quantum Reinforcement Learning

**Q-Learning with Quantum Speedup:**

**Classical Q-Learning:** Learn Q(s,a) = expected reward

**Quantum Enhancement:**
- Use Grover's to search for optimal action: O(√N) vs O(N)
- Quantum annealing for policy optimization
- Quantum amplitude estimation for value function

### 4.4.3 Quantum Generative Models

**Quantum Generative Adversarial Networks (QGAN):**

**Structure:**
- Quantum Generator: Creates quantum states from random input
- Classical/Quantum Discriminator: Distinguishes real from generated
- Adversarial training

**Applications:**
- Generate quantum states for simulation
- Data augmentation
- Anomaly detection

---

## 4.5 Adiabatic Quantum Computing

### 4.5.1 Principles

**Adiabatic Theorem:** System remains in ground state if Hamiltonian changes slowly

**Algorithm:**
1. Initialize in ground state of simple Hamiltonian H₀
2. Slowly evolve to problem Hamiltonian Hₚ
3. Final ground state encodes solution

**Time Evolution:**
```
H(t) = (1 - t/T)H₀ + (t/T)Hₚ
```

where T is total time (must be large enough)

### 4.5.2 Quantum Annealing

**Problem:** Minimize energy function E(x)

**Approach:**
1. Encode problem in Ising Hamiltonian:
   ```
   Hₚ = Σᵢ hᵢσᵢᶻ + Σᵢⱼ Jᵢⱼσᵢᶻσⱼᶻ
   ```

2. Start with transverse field Hamiltonian:
   ```
   H₀ = -Σᵢ σᵢˣ  (quantum fluctuations)
   ```

3. Slowly decrease transverse field, increase problem Hamiltonian

4. Measure final state → gives approximate solution

**Quantum Advantage:**
- Quantum tunneling helps escape local minima
- Potentially faster than simulated annealing
- Natural for optimization problems

**Applications:**
- Combinatorial optimization
- Portfolio optimization
- Drug discovery
- Traffic flow optimization

**D-Wave Systems:**
Commercial quantum annealers with >5000 qubits
Specialized for QUBO (Quadratic Unconstrained Binary Optimization)

### 4.5.3 Example: Max-Cut Problem

**Problem:** Partition graph vertices to maximize edges between partitions

**Encoding:**
```
Assign xᵢ ∈ {-1, 1} to vertex i
Maximize: Σ_{(i,j)∈E} (1 - xᵢxⱼ)/2

Hamiltonian:
H = -Σ_{(i,j)∈E} (1 - σᵢᶻσⱼᶻ)/2
```

**Annealing finds ground state → optimal partition**

---

## 4.6 Quantum Deep Learning

### 4.6.1 Quantum Convolutional Neural Networks (QCNN)

**Concept:** Quantum analog of classical CNN

**Architecture:**
```
[Quantum Convolution] → [Quantum Pooling] → [Quantum FC] → Output
```

**Quantum Convolution:**
- Apply local quantum gates (like classical filters)
- Share parameters across spatial locations
- Extract local features

**Quantum Pooling:**
- Measure subset of qubits
- Trace out measured qubits (reduce dimension)
- Analogous to max pooling / average pooling

**Example Layer:**
```python
def quantum_conv_layer(qc, params):
    """2-qubit convolution layer"""
    n = qc.num_qubits
    
    for i in range(0, n-1, 2):
        # Entangling gate
        qc.cx(i, i+1)
        
        # Parametrized rotations
        qc.ry(params[i], i)
        qc.ry(params[i+1], i+1)
```

**Advantages:**
- Hierarchical feature learning
- Parameter sharing reduces variational parameters
- Natural for structured data

### 4.6.2 Quantum Autoencoders

**Purpose:** Compress quantum data

**Structure:**
```
|ψ⟩ → [Encoder] → |code⟩ (compressed) → [Decoder] → |ψ'⟩ ≈ |ψ⟩
```

**Training:**
Minimize reconstruction error: ||ψ⟩ - |ψ'⟩||

**Applications:**
- Quantum data compression
- Error correction
- State preparation
- Feature extraction

### 4.6.3 Quantum Transformers

**Self-Attention Mechanism:**

**Classical Attention:**
```
Attention(Q, K, V) = softmax(QK^T/√d)V
```

**Quantum Attention:**
- Encode Q, K, V as quantum states
- Use quantum inner products for attention scores
- Quantum sampling for softmax

**Advantages:**
- Exponential state space for sequence representation
- Potential speedup in attention computation

**Challenges:**
- Output problem (extracting all attention values)
- Limited experimental demonstrations

---

## 4.7 NVIDIA CUDA Quantum

### 4.7.1 Overview

**CUDA-Q:** Platform for hybrid quantum-classical computing

**Features:**
- C++ and Python APIs
- Integration with GPU acceleration
- Hybrid quantum-classical workflows
- Simulator backends + real hardware

### 4.7.2 Basic Usage

**Installation:**
```bash
pip install cuda-quantum
```

**Simple Circuit:**
```python
import cudaq

@cudaq.kernel
def bell_pair():
    qubits = cudaq.qvector(2)
    h(qubits[0])
    cx(qubits[0], qubits[1])
    mz(qubits)

# Simulate
counts = cudaq.sample(bell_pair)
print(counts)
```

### 4.7.3 Hybrid Workflows

**VQE Example:**
```python
import cudaq
from cudaq import spin

@cudaq.kernel
def ansatz(theta: float):
    q = cudaq.qubit()
    ry(theta, q)

# Define Hamiltonian
hamiltonian = spin.z(0)

# Optimize
optimizer = cudaq.optimizers.COBYLA()
energy, params = cudaq.vqe(
    ansatz,
    hamiltonian,
    optimizer,
    parameter_count=1
)

print(f"Ground state energy: {energy}")
```

### 4.7.4 GPU Acceleration

**State Vector Simulation:**
- Leverages NVIDIA GPUs for fast simulation
- Can simulate 30+ qubits efficiently
- Tensor network methods for larger circuits

**Multi-GPU Support:**
- Distribute simulation across GPUs
- Scale to larger quantum circuits
- Integration with CUDA ecosystem

---

## 4.8 Quantum Cryptography

### 4.8.1 BB84 Protocol (Detailed)

**Goal:** Distribute secret key between Alice and Bob

**Protocol:**

**1. Preparation (Alice):**
- Generate random bits: b ∈ {0, 1}
- Choose random basis: r ∈ {+, ×} (Z-basis or X-basis)
- Prepare qubit state:

```
b=0, r=+: |0⟩
b=1, r=+: |1⟩
b=0, r=×: |+⟩ = (|0⟩ + |1⟩)/√2
b=1, r=×: |-⟩ = (|0⟩ - |1⟩)/√2
```

**2. Transmission:**
- Send qubit to Bob through quantum channel

**3. Measurement (Bob):**
- Choose random basis: r' ∈ {+, ×}
- Measure in chosen basis
- Record result

**4. Basis Reconciliation:**
- Alice and Bob compare bases publicly
- Keep bits where bases matched (~ 50%)
- Discard others

**5. Error Check:**
- Publicly compare subset of remaining bits
- If error rate > threshold: abort (eavesdropping detected)
- Otherwise: proceed

**6. Privacy Amplification:**
- Apply classical post-processing
- Extract shorter secure key

**Security:**
- No-cloning theorem prevents copying
- Measurement disturbs state (reveals eavesdropping)
- Information-theoretic security

**Example:**
```
Alice sends:    |0⟩  |+⟩  |1⟩  |-⟩  |0⟩  |+⟩
Alice basis:     +    ×    +    ×    +    ×
Bob basis:       +    +    ×    ×    ×    ×
Bob measures:    0    0    ?    1    ?    0
Match?           ✓    ✗    ✗    ✓    ✗    ✓
Keep bits:       0              1         0

Shared key: 010
```

### 4.8.2 E91 Protocol (Entanglement-Based)

**Uses entangled pairs instead of individual qubits**

**Protocol:**
1. Source creates Bell pairs |Φ⁺⟩
2. Sends one qubit to Alice, one to Bob
3. Alice and Bob measure in random bases
4. Basis reconciliation (like BB84)
5. Additional: Verify entanglement by testing Bell inequality

**Advantages:**
- Doesn't require trusting the source
- Bell inequality violation proves security
- Harder to attack

### 4.8.3 Quantum Digital Signatures

**Goal:** Authenticate messages quantum-mechanically

**Properties:**
- Unforgeable (can't create valid signature without key)
- Non-repudiation (can't deny signing)
- Transferable (can verify with third party)

**Quantum Advantage:**
- Information-theoretic security
- Doesn't rely on computational assumptions
- Uses quantum states as signatures

### 4.8.4 Quantum Secret Sharing

**Goal:** Share secret among n parties such that k parties can recover it

**Example: (2,3) Threshold:**
- Secret distributed to 3 parties
- Any 2 can reconstruct
- 1 alone learns nothing

**Quantum Protocol:**
- Use entangled GHZ states
- Distribute qubits to parties
- Reconstruction via joint measurement

### 4.8.5 Post-Quantum Cryptography

**Threat:** Shor's algorithm breaks RSA, ECC

**Solutions (Classical algorithms resistant to quantum attacks):**

**1. Lattice-Based Cryptography:**
- NTRU, Learning With Errors (LWE)
- Basis: Hard lattice problems
- Post-quantum secure

**2. Code-Based Cryptography:**
- McEliece cryptosystem
- Based on error-correcting codes
- Large keys but fast

**3. Hash-Based Signatures:**
- Merkle signatures, SPHINCS
- Based only on hash function security
- Quantum-resistant

**4. Multivariate Cryptography:**
- Solving systems of multivariate polynomials
- Rainbow, GeMSS

**NIST Standardization:**
- CRYSTALS-Kyber (key exchange)
- CRYSTALS-Dilithium (signatures)
- FALCON (signatures)
- SPHINCS+ (signatures)

---

## 4.9 Practical Implementation

### 4.9.1 QML with Qiskit

**Quantum SVM Example:**
```python
from qiskit_machine_learning.kernels import QuantumKernel
from qiskit_machine_learning.algorithms import QSVC
from qiskit import BasicAer

# Define feature map
feature_map = ZZFeatureMap(feature_dimension=2, reps=2)

# Create quantum kernel
quantum_kernel = QuantumKernel(
    feature_map=feature_map,
    quantum_instance=BasicAer.get_backend('statevector_simulator')
)

# Train QSVM
qsvc = QSVC(quantum_kernel=quantum_kernel)
qsvc.fit(X_train, y_train)

# Predict
y_pred = qsvc.predict(X_test)
```

**VQC Example:**
```python
from qiskit_machine_learning.neural_networks import CircuitQNN
from qiskit_machine_learning.algorithms import NeuralNetworkClassifier

# Build circuit
qc = QuantumCircuit(2)
qc.ry(Parameter('θ0'), 0)
qc.ry(Parameter('θ1'), 1)
qc.cx(0, 1)

# Create QNN
qnn = CircuitQNN(
    circuit=qc,
    input_params=[],
    weight_params=qc.parameters,
    sparse=False
)

# Train
classifier = NeuralNetworkClassifier(
    neural_network=qnn,
    optimizer=COBYLA(),
    loss='cross_entropy'
)
classifier.fit(X_train, y_train)
```

### 4.9.2 Quantum Cryptography Implementation

**BB84 Simulation:**
```python
import numpy as np
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator

def bb84_alice_prepare(bit, basis):
    """Prepare qubit based on bit and basis"""
    qc = QuantumCircuit(1, 1)
    
    if bit == 1:
        qc.x(0)  # Flip to |1⟩
    
    if basis == 1:  # X-basis
        qc.h(0)
    
    return qc

def bb84_bob_measure(basis):
    """Measure in chosen basis"""
    qc = QuantumCircuit(1, 1)
    
    if basis == 1:  # X-basis
        qc.h(0)
    
    qc.measure(0, 0)
    return qc

# Simulation
n_bits = 100
alice_bits = np.random.randint(2, size=n_bits)
alice_bases = np.random.randint(2, size=n_bits)
bob_bases = np.random.randint(2, size=n_bits)

bob_results = []
simulator = AerSimulator()

for i in range(n_bits):
    # Prepare
    qc = bb84_alice_prepare(alice_bits[i], alice_bases[i])
    
    # Measure
    qc_measure = bb84_bob_measure(bob_bases[i])
    qc = qc.compose(qc_measure)
    
    # Simulate
    compiled = transpile(qc, simulator)
    result = simulator.run(compiled, shots=1).result()
    counts = result.get_counts()
    bob_results.append(int(list(counts.keys())[0]))

# Basis reconciliation
matching_bases = alice_bases == bob_bases
key_alice = alice_bits[matching_bases]
key_bob = np.array(bob_results)[matching_bases]

# Check error rate
error_rate = np.mean(key_alice != key_bob)
print(f"Error rate: {error_rate:.2%}")
print(f"Key length: {len(key_alice)}")
```

---

## 4.10 Key Takeaways for CO4

1. **QML Basics:** Quantum encoding, superposition for parallel processing, measurement limitations
2. **Unsupervised:** Quantum clustering, PCA, Boltzmann machines
3. **Supervised:** QSVM (quantum kernels), QNN (variational circuits), HHL for regression
4. **Advanced QML:** Boosting, RL, generative models, deep learning
5. **Adiabatic Computing:** Quantum annealing, optimization, D-Wave systems
6. **Quantum Deep Learning:** QCNN, autoencoders, transformers
7. **CUDA-Q:** Hybrid quantum-classical, GPU acceleration
8. **Cryptography:** BB84 (QKD), E91, quantum signatures, post-quantum crypto
9. **Implementation:** Practical tools (Qiskit, CUDA-Q) for QML and crypto

---

# Resources and Further Reading {#resources}

## Textbooks

1. **"Quantum Computation and Quantum Information"** - Nielsen & Chuang
   - The definitive textbook, comprehensive coverage
   - Mathematical rigor with intuitive explanations

2. **"Quantum Computing: A Gentle Introduction"** - Rieffel & Polak
   - More accessible introduction
   - Good for beginners

3. **"Quantum Computing for Computer Scientists"** - Yanofsky & Mannucci
   - CS perspective, less physics background needed

4. **"An Introduction to Quantum Computing"** - Kaye, Laflamme, Mosca
   - Algorithms and complexity theory focus

## Online Courses

1. **Qiskit Textbook** (qiskit.org/textbook)
   - Interactive, hands-on
   - Free and comprehensive

2. **IBM Quantum Learning** (quantum-computing.ibm.com/learn)
   - Beginner to advanced
   - Real quantum hardware access

3. **Microsoft Quantum Katas** (github.com/microsoft/QuantumKatas)
   - Learn by doing
   - Progressive exercises

4. **Coursera: Quantum Computing**
   - University courses (St. Petersburg, MIT)

## Research Papers

### Foundations
- Deutsch & Jozsa (1992): "Rapid Solution of Problems by Quantum Computation"
- Shor (1994): "Algorithms for Quantum Computation"
- Grover (1996): "A Fast Quantum Mechanical Algorithm for Database Search"

### Quantum Machine Learning
- Lloyd et al. (2013): "Quantum algorithms for supervised and unsupervised machine learning"
- Biamonte et al. (2017): "Quantum machine learning"
- Schuld & Petruccione (2018): "Supervised Learning with Quantum Computers"

### Cryptography
- Bennett & Brassard (1984): "Quantum cryptography: Public key distribution and coin tossing"
- Ekert (1991): "Quantum cryptography based on Bell's theorem"

## Software & Tools

### Quantum SDKs
- **Qiskit** (qiskit.org) - IBM, Python, most popular
- **Cirq** (quantumai.google/cirq) - Google
- **PennyLane** (pennylane.ai) - Xanadu, QML focused
- **Q#** (microsoft.com/quantum) - Microsoft
- **CUDA-Q** (nvidia.com/cuda-quantum) - NVIDIA

### Simulators
- **Qiskit Aer** - High-performance simulator
- **QuEST** - Multi-threaded C simulator
- **ProjectQ** - Python framework

### Cloud Access
- **IBM Quantum** - Free access to real quantum computers
- **Amazon Braket** - Multiple quantum backends
- **Azure Quantum** - Microsoft quantum cloud
- **Google Quantum AI** - Research collaborations

## Visualization Tools

- **Quirk** (algassert.com/quirk) - Browser-based circuit simulator
- **IBM Quantum Composer** - Drag-and-drop circuit building
- **Bloch Sphere Simulators** - Various online tools

## Communities

- **Quantum Computing Stack Exchange** (quantumcomputing.stackexchange.com)
- **Qiskit Slack** - Active developer community
- **r/QuantumComputing** - Reddit community
- **Quantum Open Source Foundation** - Open source projects

## Practice Problems

1. Implement all quantum gates from scratch
2. Build Deutsch-Jozsa for arbitrary n
3. Implement QFT and verify against classical FFT
4. Create custom oracles for Grover's algorithm
5. Build quantum teleportation circuit
6. Implement BB84 with error simulation
7. Train QSVM on iris dataset
8. Build variational quantum eigensolver

## Key Concepts to Master

### CO1 Checklist
- [ ] Understand superposition vs classical probability
- [ ] Calculate with Dirac notation fluently
- [ ] Visualize states on Bloch sphere
- [ ] Compute tensor products
- [ ] Apply measurement postulate
- [ ] Verify unitarity of gates
- [ ] Explain no-cloning theorem

### CO2 Checklist
- [ ] Implement all single-qubit gates
- [ ] Create entangled states with CNOT
- [ ] Design quantum circuits for given functions
- [ ] Decompose multi-qubit gates
- [ ] Understand universal gate sets
- [ ] Analyze circuit depth and width

### CO3 Checklist
- [ ] Prove Deutsch-Jozsa correctness
- [ ] Implement Simon's algorithm
- [ ] Derive QFT circuit
- [ ] Understand Shor's period finding
- [ ] Optimize Grover iterations
- [ ] Implement superdense coding
- [ ] Use Qiskit for all algorithms

### CO4 Checklist
- [ ] Encode classical data in quantum states
- [ ] Understand quantum kernels
- [ ] Train variational quantum circuit
- [ ] Implement quantum PCA concept
- [ ] Simulate BB84 protocol
- [ ] Understand post-quantum cryptography
- [ ] Use CUDA-Q for hybrid algorithms

---

## Final Notes

**Quantum computing is rapidly evolving!**

- Hardware improving exponentially (qubit count, coherence time)
- New algorithms discovered regularly
- NISQ era: noisy intermediate-scale quantum
- Quantum advantage demonstrated for specific problems
- Error correction remains key challenge

**Best Learning Approach:**

1. Master mathematical foundations (linear algebra, complex numbers)
2. Implement algorithms by hand
3. Use simulators to visualize
4. Run on real quantum hardware (IBM Quantum, etc.)
5. Read recent papers (arXiv quant-ph)
6. Join community discussions
7. Build projects

**Career Paths:**

- Quantum algorithm researcher
- Quantum software engineer
- Quantum machine learning specialist
- Quantum cryptographer
- Quantum hardware engineer
- Quantum computing consultant

**The quantum revolution is here - be part of it!**

---

---

# Quick Reference Guide {#quick-reference}

## Quantum Gates Cheat Sheet

### Single-Qubit Gates

| Gate | Symbol | Matrix | Action | Use Case |
|------|--------|--------|--------|----------|
| **Hadamard** | H | (1/√2)[[1,1],[1,-1]] | Creates superposition | Basis transformation |
| **Pauli-X** | X | [[0,1],[1,0]] | Bit flip | Classical NOT gate |
| **Pauli-Y** | Y | [[0,-i],[i,0]] | Bit + phase flip | State transformation |
| **Pauli-Z** | Z | [[1,0],[0,-1]] | Phase flip on \|1⟩ | Phase encoding |
| **S Gate** | S | [[1,0],[0,i]] | π/2 phase | Quarter-phase shift |
| **T Gate** | T | [[1,0],[0,e^iπ/4]] | π/4 phase | Eighth-phase (non-Clifford) |
| **Rx(θ)** | Rx | Rotation around X | Arbitrary rotation X | Parameter control |
| **Ry(θ)** | Ry | Rotation around Y | Arbitrary rotation Y | Parameter control |
| **Rz(θ)** | Rz | Rotation around Z | Arbitrary rotation Z | Parameter control |

### Multi-Qubit Gates

| Gate | Symbol | Qubits | Action | Use Case |
|------|--------|--------|--------|----------|
| **CNOT** | ●─⊕ | 2 | Controlled-X | Entanglement creator |
| **SWAP** | ×─× | 2 | Exchange states | Qubit reordering |
| **CZ** | ●─● | 2 | Controlled-Z | Phase entanglement |
| **Toffoli** | ●─●─⊕ | 3 | Controlled-controlled-X | Reversible AND |
| **CPHASE** | ●─● | 2 | Controlled phase | Quantum algorithms |

### Gate Families

**Clifford Group:** {H, S, CNOT} - Efficiently simulatable classically
**Universal Set:** {Clifford + T} - Full quantum computation
**Native to Hardware:** Varies by platform (IBM: {U3, CX}, Rigetti: {RX, RZ, CPHASE})

---

## Key Algorithms Quick Reference

| Algorithm | Problem | Input | Output | Complexity | Speedup |
|-----------|---------|-------|--------|-----------|---------|
| **Deutsch-Jozsa** | Promise problem | Function f | Constant/Balanced | 1 query | Exponential |
| **Bernstein-Vazirani** | Find hidden string s | Linear function | String s | 1 query | Exponential |
| **Simon's** | Find period s | Periodic function | Period s | O(n) | Exponential |
| **Shor's** | Factor number N | Integer N | Prime factors | O((log N)³) | Exponential |
| **Grover's** | Search N items | Oracle | Marked item | O(√N) | Quadratic |
| **QFT** | Fourier transform | State \|j⟩ | Fourier state | O(n²) | Exponential |
| **VQE** | Ground state energy | Hamiltonian H | Min eigenvalue | Variable | Potential |
| **QAOA** | Optimization | Max-cut problem | Solution | Variable | Potential |

---

## Quantum States Quick Reference

### Common Basis States (2-qubit examples)

```
Computational Basis (Z-basis):
|00⟩, |01⟩, |10⟩, |11⟩

Bell States (Maximally Entangled):
|Φ⁺⟩ = (|00⟩ + |11⟩)/√2  - correlated
|Φ⁻⟩ = (|00⟩ - |11⟩)/√2  - anti-correlated with phase
|Ψ⁺⟩ = (|01⟩ + |10⟩)/√2  - swapped correlation
|Ψ⁻⟩ = (|01⟩ - |10⟩)/√2  - swapped anti-correlated

Hadamard Basis (X-basis):
|+⟩ = (|0⟩ + |1⟩)/√2    - equal superposition (+)
|-⟩ = (|0⟩ - |1⟩)/√2    - equal superposition (-)

GHZ State (3-qubit):
|GHZ⟩ = (|000⟩ + |111⟩)/√2  - all same

W State (3-qubit):
|W⟩ = (|001⟩ + |010⟩ + |100⟩)/√3  - one excited
```

---

## Circuit Design Tips

### Optimization Rules

1. **Merge consecutive gates:**
   ```
   H·H = I  (Hadamard is self-inverse)
   X·X = I  (All Paulis are self-inverse)
   ```

2. **Commuting gates can be reordered:**
   ```
   Single-qubit gates on different qubits commute
   [H₀, H₁] = 0  (both act on different qubits)
   ```

3. **Gate decomposition:**
   ```
   H = (X + Z) / √2  (conceptually)
   T² = S, S² = Z
   Toffoli = 6 CNOTs + phases
   ```

4. **Minimize T-gates** (hardest to implement fault-tolerantly)

### Common Circuit Patterns

**Creating Superposition:**
```
|0⟩ ──H── → (|0⟩ + |1⟩)/√2
```

**Creating Entanglement:**
```
|00⟩ ──H──●── → (|00⟩ + |11⟩)/√2
       ───⊕──
```

**Bell Measurement:**
```
|ψ₁⟩ ────────●────H──M  → b₁
            │
|ψ₂⟩ ────────⊕────M  → b₂
```

---

## Measurement Cheat Sheet

### Measurement Bases

**Computational Basis (Z-basis):** Default measurement
```
Eigenstates: |0⟩, |1⟩
Eigenvalues: +1, -1
```

**Hadamard Basis (X-basis):** Apply H before measuring Z
```
Eigenstates: |+⟩, |-⟩
Eigenvalues: +1, -1
Apply H then measure Z
```

**Circular Basis (Y-basis):** Apply S†H before measuring Z
```
Eigenstates: |+i⟩, |-i⟩
Eigenvalues: +1, -1
Apply S†H then measure Z
```

### Measurement Properties

- **Destructive:** State collapses after measurement
- **Random:** Can't predict single outcome (only probabilities)
- **Irreversible:** Can't recover original state
- **Basis-dependent:** Different bases give different info

---

## Complexity Classes

### Classical Complexity
- **P:** Polynomial time solvable
- **NP:** Polynomial time verifiable
- **PSPACE:** Polynomial space
- **EXP:** Exponential time

### Quantum Complexity
- **BQP:** Quantum Polynomial time (bounded error)
- **QMA:** Quantum Merlin-Arthur (quantum NP)
- **QCMA:** Classical verifier, quantum proof
- **PP:** Probabilistic Polynomial

### Key Facts
- **BQP ⊆ PSPACE** (proven)
- **BQP contains FACTORING** (Shor's algorithm)
- **BQP ⊄ NP** (believed, no quantum NP-solvers)
- **FACTORING ∉ NP** (believed, breaks RSA if solved)

---

## Hardware Platforms Comparison

| Platform | Type | Qubits | Error | Native Gates | Status |
|----------|------|--------|-------|--------------|--------|
| **IBM** | Superconducting | 5-433 | 10^-3 | U3, CX | Cloud available |
| **IonQ** | Trapped ion | 11-32 | 10^-3 | All single-qubit, MS | Cloud available |
| **Rigetti** | Superconducting | 8-80 | 10^-3 | RX, RZ, CPHASE | Cloud available |
| **D-Wave** | Annealing | 5000 | Variable | Ising model | Specialized |
| **Google** | Superconducting | 54-72 | 10^-3 | FSim, CZ | Research only |
| **Atom Computing** | Neutral atoms | ~100 | Improving | Custom | Development |

### Choosing a Platform

- **General algorithms:** IBM, IonQ, Rigetti
- **Optimization:** D-Wave (quantum annealing)
- **High gate fidelity:** IonQ (trapped ions)
- **QAOA/VQE:** Any cloud platform
- **Research:** Google (Sycamore)

---

## Common Mistakes & How to Avoid Them

| Mistake | Why It's Wrong | Correct Approach |
|---------|---|---|
| Measuring all qubits immediately | Destroys superposition before algorithm runs | Measure only at end of circuit |
| Copying unknown quantum states | Violates no-cloning theorem | Use entanglement instead |
| Assuming you can read full state | Measurement only gives one bit per qubit | Use amplitude amplification/interference |
| Not accounting for global phase | Global phase is unobservable but affects gates | Careful with S, T, rotation angles |
| Forgetting normalization | Probabilities must sum to 1 | Check: \|α\|² + \|β\|² = 1 |
| CNOT in wrong direction | Control ≠ Target (not symmetric) | Remember: ●─⊕ means first controls second |
| Ignoring decoherence | Real hardware not ideal | Keep circuits shallow, use error mitigation |

---

## Study Tips by Level

### Beginner (Starting CO1)
1. Focus on: Superposition, entanglement, Bloch sphere
2. Don't worry about: Tensor products, formal Hilbert spaces
3. Use: Visual tools, simulators
4. Practice: Basic state preparation

### Intermediate (CO2-CO3)
1. Focus on: Circuits, gates, algorithms
2. Don't worry about: Quantum error correction
3. Use: Qiskit, develop circuit intuition
4. Practice: Implement 1-2 algorithms

### Advanced (CO4+)
1. Focus on: Optimization, machine learning, cryptography
2. Don't worry about: Scaling beyond NISQ
3. Use: Hardware libraries, variational methods
4. Practice: Design custom algorithms

---

## Resources and Further Reading {#resources}

### Official Documentation
- **Qiskit:** https://qiskit.org/documentation/
- **IBM Quantum:** https://quantum-computing.ibm.com/
- **Cirq (Google):** https://quantumai.google/cirq
- **Ocean (D-Wave):** https://docs.ocean.dwavesys.com/

### Textbooks & References
- **Nielsen & Chuang** - "Quantum Computation and Quantum Information" (bible)
- **Rieffel & Polack** - "Quantum Computing: An Applied Approach"
- **Preskill** - Quantum Computing MOOC (free online)
- **Yanofsky & Mannucci** - "Quantum Computing for Computer Scientists"

### Online Courses
- **MIT 8.370** - Introduction to Quantum Computing (lecture notes free)
- **Coursera** - Multiple quantum computing specializations
- **Edx** - Berkeley quantum computing courses
- **YouTube** - 3Blue1Brown, Minutephysics (great intuition)

### Research Papers
- **Shor, P. W.** - "Polynomial-Time Algorithms for Prime Factorization" (1994)
- **Grover, L. K.** - "A Fast Quantum Mechanical Algorithm for Database Search" (1996)
- **Preskill, J.** - "Quantum Computing in the NISQ era" (2018)

### Simulators & Tools
- **Qiskit Aer:** Full simulator, GPU support
- **Cirq Simulator:** Google's simulator
- **Q#:** Microsoft Quantum Development Kit
- **ProjectQ:** High-performance simulator
- **Quirk:** Visual quantum circuit simulator (browser)

### Practice Problems
- **ProjectQ tutorials:** Step-by-step exercises
- **Quantum Challenge (IBM):** Quarterly competitions
- **Qiskit Textbook:** Interactive Jupyter notebooks
- **CodeSignal:** Quantum programming challenges

### Community Resources
- **Stack Exchange - Quantum Computing:** Q&A
- **Reddit r/QuantumComputing:** Community discussions
- **Quantum Computing meetups:** Local communities
- **Quantum Computing Stack:** News and updates

### Real Hardware Access
- **IBM Quantum:** Free access to 5+ backends
- **IonQ:** Cloud access (some free credits)
- **AWS Braket:** Pay-per-use quantum computing
- **Microsoft Azure Quantum:** Various backends
- **Rigetti QCS:** Quantum cloud services

### Books for Deep Dives
- CO1: "Quantum Mechanics: The Theoretical Minimum" (Leonard Susskind)
- CO2: Circuit design in Nielsen & Chuang
- CO3: Algorithm design in Nielsen & Chuang, Preskill's notes
- CO4: "Machine Learning for Quantum Designers" (Zenkevich)

---

## Exam Preparation Checklist

### CO1 Exam Topics
- [ ] Superposition definition & examples
- [ ] Entanglement & Bell states
- [ ] Bloch sphere visualization
- [ ] Tensor products & Kronecker products
- [ ] Measurement postulates
- [ ] Unitary operations
- [ ] No-cloning theorem proof sketch
- [ ] Quantum parallelism concept
- [ ] Quantum tunneling applications
- [ ] Quantum teleportation protocol

### CO2 Exam Topics
- [ ] All single-qubit gates & matrices
- [ ] Hadamard gate properties
- [ ] Phase gates (S, T)
- [ ] Multi-qubit gates (CNOT, SWAP, Toffoli)
- [ ] Circuit notation & depth
- [ ] Universal gate sets
- [ ] Bell measurement
- [ ] Gate decomposition
- [ ] Cryptographic protocols (BB84 basics)
- [ ] Quantum logic functions

### CO3 Exam Topics
- [ ] Deutsch-Jozsa: problem, circuit, analysis
- [ ] Bernstein-Vazirani: algorithm & why it works
- [ ] Simon's algorithm: period finding
- [ ] Quantum Fourier Transform: definition & circuit
- [ ] Shor's algorithm: reduction, period finding, complexity
- [ ] Grover's algorithm: oracle, diffusion, complexity
- [ ] Superdense coding: 2 bits from 1 qubit
- [ ] Implementation details in Qiskit
- [ ] Quantum phase estimation basics
- [ ] Algorithm complexity analysis

### CO4 Exam Topics
- [ ] QML: data encoding methods
- [ ] Unsupervised learning: quantum clustering
- [ ] Supervised learning: QSVM, variational methods
- [ ] Quantum neural networks & training
- [ ] Support vector machines: kernel method
- [ ] Adiabatic quantum computing
- [ ] Quantum cryptography: BB84, E91
- [ ] Post-quantum cryptography
- [ ] Quantum machine learning algorithms
- [ ] Applications & limitations

---

*This study guide covers the fundamentals through advanced topics in quantum computing and quantum information science. Practice with code, visualize with simulators, and most importantly: experiment on real quantum hardware. The field is yours to explore!*