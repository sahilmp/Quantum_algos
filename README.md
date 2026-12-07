# Quantum_algos

Learning notebooks on the move from classical to post-quantum cryptography: the quantum threat
to RSA, BB84 quantum key distribution, toy lattice encryption (LWE), Falcon signatures, and
classical baselines (RSA-OAEP, AES, SHA-256) applied to tabular datasets.

**These are educational notebooks, not a cryptographic library.** Parameters are toy-sized,
randomness is not always cryptographically secure, and nothing here is audited. In real systems,
use vetted implementations of NIST-standardised algorithms. Each notebook's limits are listed
below.

The notebooks were written while learning, partly with reference code and AI assistance. Code
adapted from elsewhere is credited where it is used.

---

## Contents

| Notebook | What it does | Built with | Known limits |
|---|---|---|---|
| `Shor_vs_textbook_RSA_demo.ipynb` + `RSA_module.py` | Generates a small textbook RSA key pair, encrypts a message, then tries to recover the private key by factoring the modulus. | Python, Qiskit (Aer simulator) | **The quantum part is a placeholder.** The circuit does not perform period finding, so factoring currently succeeds only when the random base shares a factor with N. A real order-finding circuit for N = 15 is planned. Textbook RSA encrypts one character at a time with no padding, which is insecure. |
| `LWE_encryption_toy.ipynb` | Single-bit public-key encryption based on Learning With Errors (Regev-style), the problem behind ML-KEM: key generation, encryption, decryption. | NumPy | Toy parameters (q = 127, n = 8). Randomness from `np.random`, not a CSPRNG. The decryption-failure rate is not yet measured. |
| `Falcon.ipynb` | Falcon signatures (NTRU lattices, fast-Fourier sampling, SHAKE256 hash-to-point) used to sign and verify a pandas DataFrame. | Adapted from the Falcon Python reference implementation, PyCryptodome (SHAKE256) | Needs the reference modules (`common`, `fft`, `ntt`, `ffsampling`, `ntrugen`, `encoding`, `rng`) alongside it; see Setup. Runs n = 256 in the example, not the standard Falcon-512. The DataFrame is signed, not encrypted. It is serialised with pickle, which must never be used on untrusted data. |
| `BB84_QKD_text.ipynb` | BB84 key distribution simulated in Qiskit: random bits and bases, sifting, then the sifted key used as a one-time pad for a text message. Interactive widgets. | Qiskit, ipywidgets | No eavesdropper and no error-rate (QBER) estimate yet. Fails if sifting leaves fewer key bits than the message needs. |
| `BB84_QKD_coordinates.ipynb` | The same BB84 flow, used to encrypt three floating-point coordinates (192 bits). | Qiskit, ipywidgets | Same limits as above. Uses `.most_frequent()` on the counts, which needs replacing before it runs. |
| `Hybrid_RSA-OAEP_AES-GCM_tests_benchmark.ipynb` | Hybrid encryption: an AES-GCM data key wrapped with RSA-OAEP (2048-bit). Includes a `unittest` suite (correct round trip, wrong key, tampered ciphertext) and runtime-versus-dataset-size plots. | PyCryptodome | Uses a 128-bit AES key. (Earlier versions of this notebook were misleadingly named "Isogeny"; it contains no isogeny cryptography.) |
| `Baseline_RSA-OAEP_AES-CFB_hybrid.ipynb` | RSA-OAEP (SHA-256) wrapping an AES-256 key, used to encrypt a dataset column by column, timed. | `cryptography` | AES-CFB gives confidentiality only, with no integrity protection. |
| `Baseline_AES-256-CBC.ipynb` | AES-256-CBC with PKCS7 padding on the same dataset, timed. | `cryptography` | No MAC, so ciphertexts can be modified undetected. Authenticated encryption (AES-GCM) is the right choice in practice. |
| `Baseline_SHA-256_hashing.ipynb` | SHA-256 of every cell, plus a re-hash check. | `cryptography` | Detects accidental changes only. Against an attacker who can modify the data, use HMAC or a signature. |
| `archive/Haraka_sketch_incomplete.ipynb` | An unfinished attempt at the Haraka hash used in SPHINCS+. | NumPy | **Not a hash function:** the permutation (AES rounds) was never implemented, so the output is a linear function of the input. Kept only as a record. |

---

## Setup

```bash
python -m venv venv
venv\Scripts\activate          # Windows; on macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

- **Python 3.9–3.11 and Qiskit < 1.0.** The QKD and Shor notebooks use `execute()` and
  `qiskit.providers.aer`, which were removed in Qiskit 1.0.
- **Falcon** needs the reference implementation's modules in the same folder. Get them from the
  Falcon reference implementation (see References) and keep its licence file with them.
- **Datasets** are not included. They are public datasets you can download, for example from Kaggle:
  - `fraudTrain.csv` (credit-card fraud transactions): RSA-OAEP and AES-CBC baselines
  - `creditcard.csv` (credit-card fraud): SHA-256 baseline and the hybrid notebook
  - `elliptic_txs_features.csv` (Elliptic Bitcoin transactions): hybrid notebook benchmark,
    Falcon, Haraka sketch

---

## Planned fixes

- Real order finding with quantum phase estimation for N = 15, then breaking a textbook RSA key
  with N = 15.
- LWE: uniform sampling of A over Z_q, and a measured decryption-failure rate versus noise.
- BB84: intercept-resend eavesdropper with QBER estimation and abort.
- Falcon: reference modules vendored with their licence, Falcon-512/1024 benchmarks, no pickle.
- Baselines: authenticated encryption (AES-GCM or encrypt-then-MAC) and HMAC.

---

## References

- NIST Post-Quantum Cryptography project: <https://csrc.nist.gov/projects/post-quantum-cryptography>
- FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), NIST, 2024
- Falcon specification and reference implementation: <https://falcon-sign.info/>
- O. Regev, *On Lattices, Learning with Errors, Random Linear Codes, and Cryptography*, 2005
- C. H. Bennett and G. Brassard, *Quantum Cryptography: Public Key Distribution and Coin Tossing*, 1984
- P. W. Shor, *Algorithms for Quantum Computation: Discrete Logarithms and Factoring*, 1994
- S. Kölbl et al., *Haraka v2 — Efficient Short-Input Hashing for Post-Quantum Applications*, 2016
- W. Castryck and T. Decru, *An Efficient Key Recovery Attack on SIDH*, 2022

## Licence

MIT, see [LICENSE](LICENSE). Code adapted from the Falcon reference implementation stays under
its original licence.
