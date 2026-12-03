# Quantum-simulations

A Julia library for subsystem-level quantum operations and numerical simulations of multi-qubit systems, with a focus on reusable algorithms and computational efficiency.

## Overview

Quantum Simulations originated from my graduate research in computational physics and quantum computing at the University of Guadalajara.

The project explores how the structure of composite quantum systems can be exploited to perform local operations and compute reduced quantum states without relying on unnecessary global matrix constructions.

Rather than aiming to provide a general-purpose quantum computing framework, the library focuses on fundamental numerical operations that can serve as building blocks for scientific simulations.

## Motivation

The dimension of the Hilbert space of an $N$-qubit system grows as $2^N$. An explicit dense operator acting on the entire system contains $4^N$ elements, even when the operation affects only a small subset of qubits.

This motivates algorithms that exploit subsystem structure and the binary representation of basis-state indices to perform local operations directly on quantum states.

The same subsystem-based reasoning can also be applied to the computation of reduced density matrices through partial traces.

## Core Functionality

| Component | Description |
|---|---|
| Subsystem indexing | Identification of basis-state indices associated with selected qubits. |
| Local operator application | Application of quantum operators to selected subsystems of a multi-qubit state. |
| Quantum gate operations | Numerical operations used to construct and simulate quantum circuits. |
| Partial trace | Computation of reduced quantum states using subsystem-based indexing. |

The scope of this repository is focused on these reusable numerical operations. Detailed function signatures, supported input representations, and indexing conventions will be documented as the existing implementation is organized for public use.

## Computational Approach

For a system of $N$ qubits, a pure quantum state is represented by a vector of $2^N$ complex amplitudes.

Applying a local operator can be expressed as

$$
|\psi'\rangle = (A_S \otimes I_{\bar S})|\psi\rangle,
$$

where $S$ denotes the target subsystem and $\bar S$ its complement. The tensor-product expression assumes the corresponding subsystem ordering.

The computational approach is based on identifying the relevant groups of amplitudes and applying the local transformation without explicitly constructing a dense global operator.

For reduced-state computation, the corresponding mathematical operation is

$$
\rho_S = \operatorname{Tr}_{\bar S}(\rho).
$$

Both operations motivate the reuse of subsystem-indexing strategies across different numerical tasks.

## Research Applications

The computational tools underlying this project have been used in graduate research involving:

- **Quantum spin dynamics:** Suzuki–Trotter simulation of an eight-qubit spin chain and comparison with exact quantum evolution.
- **Quantum noise simulation:** Modeling quantum circuits under Markovian noise channels.
- **Quantum error mitigation:** Numerical investigation of Probabilistic Error Cancellation and its statistical cost.

These are research applications of the underlying tools, not a guarantee that complete experiment implementations are included in this repository.

## Validation & Performance

Previous research applications included comparisons between Suzuki–Trotter approximations and exact quantum evolution for an eight-qubit spin chain.

The standalone library documentation will distinguish these research-level comparisons from function-level verification. Planned evaluation includes:

- Comparison of local operator application against explicit tensor-product calculations for small systems.
- Verification of partial traces against reference calculations and known quantum states.
- Execution-time and memory-allocation benchmarks.
- Scaling analysis with system size and target subsystem size.

No benchmark speedups or maximum supported system sizes are claimed at this stage. State-vector simulation retains exponential memory scaling with the number of qubits.

## Technologies & Methods

| Category | Tools & Methods |
|---|---|
| Programming | Julia |
| Mathematical foundations | Linear Algebra, Tensor Products, Quantum Mechanics |
| Algorithmic methods | Subsystem Indexing, Bitwise Operations, State-Vector Manipulation |
| Scientific computing | Numerical Simulation, Quantum Dynamics |
| Planned evaluation | Numerical Verification, Computational Complexity, Performance Benchmarking |

## Development & Personal Contributions

The library builds on computational methods developed and adapted during my graduate research, with academic guidance on the core approach to local quantum operations.

My contributions include adapting these methods into reusable Julia routines, extending the subsystem-based approach to partial-trace calculations, and applying the computational tools to quantum simulation problems.

## Project Status

Research-origin code is being prepared for a standalone, documented library. The current priorities are to clarify the public API, document dependencies and usage, provide reproducible examples, and establish function-level tests and performance benchmarks.

The project is intended as a focused scientific computing library rather than a production-ready general-purpose quantum simulator.
