# 128 Big Numbers Divisor Sum

[![make.fun](https://img.shields.io/badge/make.fun-bounty-ff69b4)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![Python](https://img.shields.io/badge/Python-3.13-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Sum of all positive divisors sigma(X) for up to 128 integers X up to 2^62-1.

Method: trial division by the primes below 1000, a deterministic
Miller-Rabin test exact below 2^64, Pollard's rho with Brent's cycle
search (gcd batched every 128 steps, next constant on a shut cycle),
a perfect-square shortcut, and a factor cache. Sigma is built from
prime exponents as the product of (p^(e+1)-1)/(p-1) in exact integers.

Reads the single input file from MAKEFUN_INPUT_DIR (fallback /input)
and writes answers to MAKEFUN_OUTPUT_DIR (fallback /output).
