# Computational Theory: SHA-256

This is my project for the Computational Theory module at ATU Galway.
I built the [SHA-256](https://doi.org/10.6028/NIST.FIPS.180-4) hash function step by step using Python and NumPy, with short explanations and tests in a Jupyter notebook.

All six problems are complete. The final `sha256()` function gives the same hash as Python's `hashlib` on every input I tested.

## Contents

- [Repository structure](#repository-structure)
- [Progress](#progress)
- [Example](#example)
- [How to run](#how-to-run)
- [Dependencies](#dependencies)
- [References](#references)
- [Author](#author)

## Repository structure

| File | Purpose |
| --- | --- |
| `problems.ipynb` | The notebook with all my work |
| `requirements.txt` | Python packages needed to run the notebook |
| `AGENTS.md` | Rules for AI tools used in this repository |
| `.gitignore` | Files that Git should not track |

## Progress

| Problem | Topic | Status | Issue |
| --- | --- | --- | --- |
| 1 | Data representations | Complete | [#1](https://github.com/kkostia/comp-theory-labs/issues/1) |
| 2 | Bitwise functions | Complete | [#2](https://github.com/kkostia/comp-theory-labs/issues/2) |
| 3 | Round constants | Complete | [#3](https://github.com/kkostia/comp-theory-labs/issues/3) |
| 4 | Message padding and blocks | Complete | [#4](https://github.com/kkostia/comp-theory-labs/issues/4) |
| 5 | Compression function | Complete | [#5](https://github.com/kkostia/comp-theory-labs/issues/5) |
| 6 | Full SHA-256 | Complete | [#6](https://github.com/kkostia/comp-theory-labs/issues/6) |

## Example

After running the notebook, `sha256` takes bytes and returns 64 lowercase hex characters:

```python
>>> sha256(b"abc")
'ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad'
```

This is the example from the standard, and the same as `hashlib.sha256(b"abc").hexdigest()`.

## How to run

Install [Python](https://www.python.org/) and [Git](https://git-scm.com/), then run:

```sh
git clone https://github.com/kkostia/comp-theory-labs.git
cd comp-theory-labs
python -m pip install -r requirements.txt
jupyter notebook problems.ipynb
```

If the `jupyter` command is not found, Jupyter is installed but not on your `PATH`. Start it through Python instead:

```sh
python -m notebook problems.ipynb
```

In Jupyter, choose **Kernel → Restart Kernel and Run All Cells**. The cells must run from top to bottom, because later problems use functions from earlier ones. The whole notebook runs in under a minute. Most of that time is the test that hashes one million bytes.

## Dependencies

| Package | Purpose |
| --- | --- |
| [NumPy](https://numpy.org/) | 32-bit unsigned integers and arrays |
| [Jupyter Notebook](https://jupyter.org/) | Opening and running the notebook |
| [ipykernel](https://ipykernel.readthedocs.io/) | Running Python inside Jupyter |

## References

- [Secure Hash Standard (FIPS 180-4)](https://doi.org/10.6028/NIST.FIPS.180-4): the official definition of SHA-256.
- [NumPy scalar types](https://numpy.org/doc/stable/reference/arrays.scalars.html): how `uint32` works.
- [Python `int` methods](https://docs.python.org/3/library/stdtypes.html#int.from_bytes): converting between integers and big-endian bytes.
- [Course notes on prime numbers](https://github.com/ianmcloughlin/computational-theory/blob/main/notes/prime-numbers.ipynb): the approach I followed for `primes(n)`.
- [MD4 (RFC 1320)](https://www.rfc-editor.org/rfc/rfc1320): an older hash, used to compare byte order and the `F` and `G` functions.
- [UTF-8 (RFC 3629)](https://www.rfc-editor.org/rfc/rfc3629): how many bytes a character takes.
- [MD5 (RFC 1321)](https://www.rfc-editor.org/rfc/rfc1321): another hash whose constants come from a known formula.
- [Gilbert and Handschuh, Security Analysis of SHA-256 and Sisters](https://doi.org/10.1007/978-3-540-24654-1_13): an analysis of SHA-256 and weak simplified versions.
- [Nothing-up-my-sleeve number](https://en.wikipedia.org/wiki/Nothing-up-my-sleeve_number): why constants like these are used.
- [Bernstein et al., How to manipulate curve standards](https://ia.cr/2014/571): the limits of that idea.
- [Python floating point tutorial](https://docs.python.org/3/tutorial/floatingpoint.html): the 53 bits of precision in a float.
- [Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes): a faster way to find primes.
- [Real Python: generators and `yield`](https://realpython.com/introduction-to-python-generators/): how `block_parse` gives one block at a time.
- [Course notes on padding](https://github.com/ianmcloughlin/computational-theory/blob/main/notes/padding.ipynb): reading data in 64-byte blocks with a generator.
- [Merkle–Damgård construction](https://en.wikipedia.org/wiki/Merkle%E2%80%93Damg%C3%A5rd_construction): the block-by-block design SHA-256 follows.
- [Damgård, A Design Principle for Hash Functions](https://doi.org/10.1007/0-387-34805-0_21) and [Merkle, One Way Hash Functions and DES](https://doi.org/10.1007/0-387-34805-0_40): why the length is added in the padding.
- [Length extension attack](https://en.wikipedia.org/wiki/Length_extension_attack) and [HMAC (RFC 2104)](https://www.rfc-editor.org/rfc/rfc2104): what the padding does not protect against.
- [NIST worked examples for one block](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256.pdf) and [for two blocks](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/SHA256_2.pdf): the values I check each round and each block against.
- [Davies–Meyer](https://en.wikipedia.org/wiki/One-way_compression_function#Davies%E2%80%93Meyer): why the old hash state is added back after the 64 rounds.
- [Avalanche effect](https://en.wikipedia.org/wiki/Avalanche_effect): why one changed bit should change about half of the output.
- [SHA-2 cryptanalysis](https://en.wikipedia.org/wiki/SHA-2#Cryptanalysis_and_validation): the best known attacks only work on reduced versions.
- [Python hashlib](https://docs.python.org/3/library/hashlib.html): the SHA-256 I compare my version with.
- [Intel SHA Extensions](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sha-extensions.html): CPU instructions that make SHA-256 fast.
- [Nakamoto, Bitcoin: A Peer-to-Peer Electronic Cash System](https://bitcoin.org/bitcoin.pdf): proof of work with SHA-256.
- [Git hash function transition](https://git-scm.com/docs/hash-function-transition): Git moving from SHA-1 to SHA-256.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html): why passwords need slow hashes, not SHA-256.

## Author

Kostiantyn Panasenko — g00436001

AI assistance tools (ChatGPT and Claude) were used during this project.
