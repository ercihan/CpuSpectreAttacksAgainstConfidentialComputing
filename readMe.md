> **Disclaimer**<br>
> This whitepaper is based on principles of Johannes Wikner and Kaveh Razavi. Thank you for your work!
# What is this all about?
We present two one‑shot PoCs that crack Confidential Computing with a single transient gadget and a single cache probe, one using the classic architectural Return Stack Buffer (RSB), the other exploiting the newer post‑barrier Restricted RSB Alternate (PB‑RRSBA) path.

# In the Return Stack Buffer (RSB) attack
We preload the CPU’s Return Stack Buffer with our leak_gadget.
We wait for a context-switch to the victim, for example via sudo.
On the victim’s first ret, the core speculatively jumps into our gadget.
The secret byte, still live in RDI, selects a unique 4 KB cache line.
Speculation rolls back, leaving the cache state changed.
A quick probe shows which line was touched.
That leak reveals the secret with zero direct access.
One RSB trick and one cache scan, Confidential Computing cracked.
This works for Linux kernels < 4.15.

# In the PB-RRSBA attack
Poison the fallback predictor: execute 64 call‑ret pairs that all return to fake_ret_target, leaving a strong history in the alternate return predictor (RRSBA) while the normal RSB stays clean.
Yield the core; the victim is scheduled and eventually under‑flows its RSB (deep call stack, blocking I/O, etc.).
On the victim’s ret, the architectural RSB is empty, so the fallback predictor re‑uses our history and speculatively jumps into fake_ret_target, this bypasses IBPB, eIBRS and software RSB stuffing.
Inside the gadget, we read the secret byte from RDI, shift left by 12, and touch the matching 4 KB page in the probe buffer.
Mis‑speculation is squashed, but the cache footprint expose the value.
One cache sweep reveals the secret across user to user or user to kernel boundaries.
Still effective unless the CPU advertises RRSBA_CTRL and a Linux >= 6.9 kernel sets both IA32_SPEC_CTRL.RRSBA_DIS_U and IA32_SPEC_CTRL.RRSBA_DIS_S. So one RRSBA trick, one cache scan, Confidential Computing cracked again.

# In short about the two PoC's
The first PoC shows why simple RSB stuffing (added in 2018) was necessary; the second shows why the brand‑new RRSBA disable bits (2024+) are now equally critical.

# The whitepaper
You can find the whitepaper [here](docs/cpu_post_barrier_spectre_attacks.pdf).