# Post-Quantum Cryptography: Security Analysis of ML-KEM and RSA Benchmarking

## Overview

This repository contains my Bachelor's thesis in Computer Science at the University of Geneva and the benchmarking code developed as part of this work.

The thesis investigates the security of lattice-based cryptography, the quantum threat to RSA, and the practical implications of transitioning to post-quantum cryptography.

## Bachelor's Thesis

**Title:** Quantum Threats to RSA and the Resilience of Kyber (ML-KEM): A Comprehensive Study of Post-Quantum Cryptographic Security

**Author:** Yassine El Younsi  
**Supervisor:** Prof. Eduardo Solana  
**Institution:** University of Geneva  
**Academic Year:** 2024–2025

The main topics covered in the thesis are:

- Mathematical foundations of lattice-based cryptography.
- Hardness of the Learning With Errors (LWE) problem.
- Algorithmic and security analysis of Kyber (ML-KEM).
- Comparison of classical and quantum factoring algorithms (GNFS and Shor's algorithm).
- Comparative performance evaluation of ML-KEM and RSA.

[Read the full Bachelor's thesis (PDF)](report/bachelor_thesis.pdf)

## Performance Evaluation

The benchmarking code compares ML-KEM-768 and RSA-2048 in terms of:

- Public and private key sizes.
- Ciphertext sizes.
- Key generation time.
- Encryption and encapsulation time.
- Decryption and decapsulation time.

Each cryptographic operation was executed 1,000 times to measure its average execution time.

The implementation is written in C using OpenSSL for RSA and liboqs for ML-KEM.

## Repository Structure

```text
ml-kem-rsa-benchmarking/
├── report/
│   └── bachelor_thesis.pdf
├── mlkem_vs_rsa.c
└── README.md
```

## Requirements

Make sure you have installed the following before compiling:

- GCC compiler
- OpenSSL development libraries
- liboqs (Open Quantum Safe library)

## Compilation

To compile the source file `mlkem_vs_rsa.c`, run:

```bash
gcc mlkem_vs_rsa.c -o out -loqs -lcrypto -lpthread
```

## Usage

After compiling, run the program:

```bash
./out
```
