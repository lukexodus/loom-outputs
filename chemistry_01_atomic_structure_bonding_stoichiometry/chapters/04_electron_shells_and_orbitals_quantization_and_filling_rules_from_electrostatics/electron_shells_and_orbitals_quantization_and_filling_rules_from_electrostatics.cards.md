---
deck: Learning::chemistry_01_atomic_structure_bonding_stoichiometry
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Line Spectra · Causal] Why do excited atoms emit a few sharp wavelengths instead of a continuous rainbow?
A: Only certain electron energies are allowed. Each drop between levels releases one photon with a fixed gap energy, so each drop gives one fixed wavelength.
Extra: Discrete levels → discrete gaps → discrete lines. Sharp lines are direct evidence that levels are quantized.

---

Q: [Ch4 / Line Spectra · Contrast] Two downward jumps in the same atom have a large gap and a small gap. Which photon has the higher frequency and the shorter wavelength?
A: The large-gap jump. Its photon has the higher frequency and the shorter wavelength.
Extra: $E = h\nu = hc/\lambda$, so a bigger $E$ means a bigger $\nu$ and a smaller $\lambda$.

---

Q: [Ch4 / Line Spectra · Transfer] Hydrogen's electron drops from $n=3$ to $n=2$. Using $E_n = -2.179\times10^{-18}\,\text{J}/n^2$, what is the photon's wavelength?
A: The gap is $2.179\times10^{-18}(1/4 - 1/9) \approx 3.03\times10^{-19}$ J, so $\lambda = hc/E \approx 656$ nm (red).
Extra: Subtract the two $E_n$ values to get the gap, then convert the gap to $\lambda$.

---

Q: [Ch4 / Line Spectra · Transfer] The $3\to2$ photon in hydrogen carries $3.03\times10^{-19}$ J. What is the energy per mole of such photons?
A: $\approx 1.82\times10^{5}$ J/mol, or about 182 kJ/mol.
Extra: Multiply the per-photon energy by $6.022\times10^{23}$ to scale it to one mole of photons.

---

Q: [Ch4 / Line Spectra · Causal] Why is every hydrogen level $E_n$ negative, with energies approaching 0 as $n$ increases?
A: Zero is the reference where the electron is free. A bound electron has lower energy than that, and higher $n$ means less tightly bound, so $E_n$ rises toward zero.
Extra: $E_n = -2.179\times10^{-18}\,\text{J}/n^2$ shrinks in magnitude as $n^2$ grows.

---

Q: [Ch4 / Line Spectra · Boundary] Which part of Bohr's model survives in the modern picture, and which part is dropped?
A: Kept: the quantized energy levels, $E_n \propto -1/n^2$. Dropped: electrons travelling on circular paths.
Extra: The energy results match the line spectra. The orbit picture is replaced by probability-density orbitals.

---

Q: [Ch4 / Confinement · Causal] Why does confining a wave, such as a string fixed at both ends, produce only certain allowed energies?
A: Only patterns that fit the boundary (nodes at the ends) survive, e.g. $\lambda_k = 2L/k$. Each allowed pattern has its own energy, so the energies come in discrete steps.
Extra: The same logic carries over to an electron confined near a nucleus: confinement → allowed standing patterns → allowed energies.

---

Q: [Ch4 / Confinement · Boundary] The string's level spacing is not the atom's level spacing. What does carry over from the string model?
A: Only the reason levels are discrete: confinement allows only certain standing-wave patterns.
Extra: The atom's $E_n \propto -1/n^2$ comes from the Coulomb attraction, which changes the spacing.

---

Q: [Ch4 / Confinement · Contrast] How does an orbital differ from an orbit?
A: An orbit is a path. An orbital is a probability-density map of where the electron is likely to be found, with no trajectory.
Extra: Quantization comes from standing-wave patterns, not from tracks the electron follows.

---

Q: [Ch4 / Confinement · Boundary] What does the 90% contour drawn around an orbital mean?
A: It is a chosen outline enclosing about 90% of the probability. The cloud fades smoothly beyond it.
Extra: It is not a hard wall, and the electron can be found outside it.

---

Q: [Ch4 / Confinement · Causal] What balance sets an atom's size?
A: A smaller electron cloud lowers the potential energy but raises the energy of motion. The size where these balance is the atom's size.
Extra: This is the same confinement logic as for the string: tighter confinement means higher energy of motion.

---

Q: [Ch4 / Confinement · Causal] Why does the energy of hydrogen's electron move closer to zero as $n$ increases?
A: Higher $n$ means the electron is farther from the nucleus on average, so the attraction is weaker and the energy is closer to zero.
Extra: Size grows roughly as $n^2$, and $a_0 = 52.9$ pm is the scale for $n=1$.

---

Q: [Ch4 / Quantum Numbers · Transfer] For $n=4$, which $l$ values are allowed and what are the subshell names?
A: $l = 0, 1, 2, 3$, i.e. 4s, 4p, 4d, 4f.
Extra: $l$ runs from 0 to $n-1$. The letters s, p, d, f correspond to $l = 0, 1, 2, 3$.

---

Q: [Ch4 / Quantum Numbers · Transfer] Why can't a 2d or 3f subshell exist?
A: $l$ can only go up to $n-1$. For $n=2$ the maximum is $l=1$ (p), and for $n=3$ it is $l=2$ (d).
Extra: d needs $l=2$, so $n \ge 3$. f needs $l=3$, so $n \ge 4$.

---

Q: [Ch4 / Quantum Numbers · Causal] Why does a subshell with quantum number $l$ contain $2l+1$ orbitals?
A: $m_l$ runs from $-l$ to $+l$ in integer steps, and each $m_l$ value is one orbital.
Extra: This gives 1, 3, 5, 7 orbitals for s, p, d, f. The allowed-value rules come from the wave equation and are taken as given here.

---

Q: [Ch4 / Quantum Numbers · Causal] Why does shell $n$ contain $n^2$ orbitals and hold at most $2n^2$ electrons?
A: Summing $(2l+1)$ over $l = 0$ to $n-1$ gives $n^2$ orbitals. Each holds at most 2 electrons because $m_s = \pm\tfrac12$.
Extra: For $n=3$ that is 9 orbitals and 18 electrons.

---

Q: [Ch4 / Quantum Numbers · Boundary] Does $2n^2$ tell you the order in which electrons fill shells?
A: No. $2n^2$ is only the maximum capacity of each shell. Filling order depends on subshell energies.
Extra: This is why 4s fills before 3d even though shell 3 is not yet full.

---

Q: [Ch4 / Quantum Numbers · Boundary] What does $m_s = \pm\tfrac12$ describe, and what does it not describe?
A: It labels two spin states of the electron, which limits each orbital to 2 electrons. It does not describe literal rotation.
Extra: Treat spin as an intrinsic two-valued property, not a spinning ball.

---

Q: [Ch4 / Quantum Numbers · Contrast] Why are 2s and 2p the same energy in hydrogen but different in lithium?
A: Hydrogen has one electron, so only the nucleus's attraction acts and the subshells of one shell share an energy. Lithium has added electron–electron repulsion, and that repulsion affects s and p differently.
Extra: Subshell splitting only appears when there are several electrons.

---

Q: [Ch4 / Shielding · Causal] In lithium, why is 2s lower in energy than 2p?
A: 2s penetrates closer to the nucleus, so it is screened less. That gives it a larger $Z_{\text{eff}}$, a stronger pull, and a lower energy.
Extra: The same-$n$ ordering is s < p < d < f.

---

Q: [Ch4 / Shielding · Transfer] First pass, $Z_{\text{eff}} \approx Z - (\text{inner-shell electrons})$ for lithium's 2s electron gives what value? How does it compare with the data value?
A: $3 - 2 = 1$. The data value is $\approx 1.3$, a bit higher, and far below the full $Z=3$.
Extra: The first-pass rule under-counts the pull on s electrons because 2s penetrates the inner cloud.

---

Q: [Ch4 / Shielding · Boundary] In lithium, the 1s electrons feel $Z_{\text{eff}} \approx 2.7$, not 3. What does this refute?
A: It refutes "same-shell electrons do not shield at all". The other 1s electron screens a little.
Extra: $Z_{\text{eff}}$ is a fitted model parameter, not a measured charge.

---

Q: [Ch4 / Shielding · Causal] Why does potassium's last electron go into 4s rather than 3d?
A: 4s penetrates enough that its lower screening and larger $Z_{\text{eff}}$ outweigh its larger $n$, so 4s lies below 3d.
Extra: The $n + l$ rule summarizes this as a heuristic for neutral ground-state atoms.

---

Q: [Ch4 / Configurations · Transfer] How many unpaired electrons does ground-state nitrogen have, and why?
A: Three, because 2p³ puts one electron in each of the three p boxes with parallel spins.
Extra: Hund's rule: fill singly across a subshell's boxes before pairing.

---

Q: [Ch4 / Configurations · Contrast] In oxygen's 2p⁴, why is the fourth electron paired in a box rather than put in a fourth box?
A: A p subshell has only three boxes and none are empty after three electrons. Pauli then allows pairing, with opposite spins.
Extra: Hund says go singly first. Pauli says a shared box needs opposite spins.

---

Q: [Ch4 / Configurations · Transfer] What is the ground-state configuration of S²⁻, and how do you check it?
A: S²⁻ has $16 + 2 = 18$ electrons: $1s^2 2s^2 2p^6 3s^2 3p^6$. The superscripts sum to 18.
Extra: Anions add electrons to $Z$. Always check that the superscripts sum to the electron count.

---

Q: [Ch4 / Configurations · Transfer] What is the configuration of Fe²⁺, given Fe is $[\text{Ar}]\,4s^2 3d^6$?
A: $[\text{Ar}]\,3d^6$. The two 4s electrons are removed first.
Extra: Cations lose electrons from the highest $n$ first, even though 4s fills before 3d.

---

Q: [Ch4 / Configurations · Boundary] Which elements up to $Z=36$ break the simple filling ladder in the d block, and what are their valence configurations?
A: Cr (Z=24): $[\text{Ar}]\,4s^1 3d^5$. Cu (Z=29): $[\text{Ar}]\,4s^1 3d^{10}$.
Extra: 4s and 3d are close in energy, so moving one electron gives a half-filled or filled 3d. Do not generalize this to other elements in this range.
