# Crack 128 Big Numbers: Fastest Python Factorer

[![make.fun](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/competitions/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/jibulbulish/crack128-20261215/rank.svg)](https://make.fun/competitions/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/jibulbulish/crack128-20261215/reward.svg)](https://make.fun/competitions/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Factors up to 128 integers below 2^62, writing each number's prime factors in
non-decreasing order. Pure Python 3.13 standard library, run as
`python3 -P -s main.py`; reads the single file in `/input` (or
`$MAKEFUN_INPUT_DIR`) and writes the matching file in `/output` (or
`$MAKEFUN_OUTPUT_DIR`).

Approach, cheapest test first: one gcd against the primorial of the primes
up to 1000 extracts all small factors; perfect-square/cube checks catch
prime powers; Baillie-PSW (strong Miller-Rabin base 2 plus strong Lucas,
deterministic below 2^64) classifies the rest; all remaining composites get
batch trial division by every prime up to 100000 at once via a
product/remainder tree against that primorial; Pollard p-1 stage 1
(lcm(1..500), extended to lcm(1..2000) for large leftovers) runs in C
through `pow()`; Pollard-Brent rho with a gcd every 64 steps finishes
whatever is left. Duplicate inputs are factored once.
