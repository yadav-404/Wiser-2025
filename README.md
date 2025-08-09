##  Project Name: Quantum Walks and  Monte Carlo
# Team Name: oneQubit
# Team Member: Yadav Raj Dahal (Enrollment ID: gst-EzaBQbbUr6e0Juo)


## Summary
# Introduction
This project includes:
1. Summary of the paper (Universal Statistical Simulator,  Mark Carney, Ben Varco,https://arxiv.org/pdf/2202.01735)
2. Generalized algorithm that generates quantum circuit for any level of Galton Box.
3. Modified function(unbiased) for exponential distribution and Hadamard quantum walk

In this project a quantum analog of the classical Galton Board (GB) using Qiskit is implemented, demonstrating how quantum circuits can simulate statistical distributions with exponential speedup. The classical GB models binomial distributions through ball dropping experiments, while our Quantum Galton Board (QGB) leverages superposition and interference to compute all possible trajectories simultaneously. This project highlights the advantage of quantum statistical sand explores extensions to biased distributions and quantum walks.
For Unbiased QGB (Gaussian Distribution) circuit design is carried by n+1 working qubits for n level QGB. Control qubit is used for mid circuit resets and core operation includes CSWAP-CNOT-CSWAP per peg.This mimics classical Galton Board Behaviour with hadamrd gates for 50/50 branching, producing binomial distributions that approximate Gaussian for large n. For biased QGB (Exponential Distribution) circuit is modified by replacing hadamard gates with Rx(θ) rotations to skew probabilities.As a result asymmetric output distribution is obtained. And Hadamard Quantum Walk uses a dedicated coin qubit that is put into superposition by a hadamard gate at each step, followed by conditional shifts left or right, with no resets so that past amplitudes interfere with the future ones. This interference produese a non classical distribution with high peaks at the edges and dips in the center.


# Implementation
Tools: Qiskit for circuit design, IBM Quantum for simulation runs.
Key Features:
    -Scalability: Generalized for any n levels (tested up to n=5).
    -Verification: Unbiased QGB matched binomial distribution and  Biased QGB showed exponential distribution.

# Links
- [Presentation](Presentation.pdf)
- [Summary](Summary.pdf)