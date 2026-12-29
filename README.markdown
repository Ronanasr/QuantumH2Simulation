# QuantumH2Simulation

Computes the ground-state energy of the H₂ molecule with the Variational Quantum Eigensolver (VQE), using a two-qubit Hamiltonian and a one-parameter circuit in Qiskit.

![VQE energy landscape and convergence](h2_vqe.png)

## Method

1. **Hamiltonian:** H₂ at a bond length of 0.735 Å in the STO-3G basis, mapped to two qubits (parity mapping with two-qubit reduction). The coefficients are the standard literature values.
2. **Trial state:** |ψ(θ)⟩ = cos(θ/2)|01⟩ + sin(θ/2)|10⟩. At θ = 0 this is the Hartree–Fock state.
3. **Optimization:** SciPy varies θ to minimize the energy.

## Results

| Method | Energy (Hartree) |
|---|---|
| Hartree–Fock | −1.116999 |
| VQE | −1.137306 |
| Exact diagonalization | −1.137306 |

## Limitations

- The energy is computed from an ideal statevector, without shot noise or hardware noise.
- STO-3G is a minimal basis, so "exact" means exact within this basis.
- Only one bond length is computed.

The notebook also contains a short appendix that shows single-qubit gates on the Bloch sphere.

## How to run

```bash
git clone https://github.com/Ronanasr/QuantumH2Simulation.git
cd QuantumH2Simulation
pip install qiskit scipy numpy matplotlib qutip jupyterlab
jupyter lab QuantumH2Simulation.ipynb
```

## License

MIT License, see [LICENSE](LICENSE).

## Contact

ronasr82@gmail.com
