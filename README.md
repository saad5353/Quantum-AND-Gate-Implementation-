# Quantum AND Gate Implementation

This notebook/script demonstrates how to implement a reversible **AND Gate** in Qiskit using a 3-qubit **Toffoli (CCX)** gate.

---

## 🛠️ How It Was Built

1. **Qubit Allocation:**
   - `q_0`: Input $A$
   - `q_1`: Input $B$
   - `q_2`: Target / Ancilla (initialized to $\vert{}0\rangle$)
2. **Input Preparation:** Applied Pauli-$X$ gates conditionally to set input qubits to $\vert{}1\rangle$.
3. **Logic Computation:** Executed `ccx(q0, q1, q2)` to compute $A \cdot B$ into target qubit `q_2`.
4. **Measurement:** Measured `q_2` into classical bit `c_0`.

---

## 🧪 Verified Truth Table

| Input A (`q_0`) | Input B (`q_1`) | Target Init (`q_2`) | Gates Applied | Final Target State (`q_2`) | Measured Output (`c_0`) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `0` | `ccx(0, 1, 2)` | $\vert{}0\rangle$ | **`0`** |
| `0` | `1` | `0` | `x(1)` $\to$ `ccx(0, 1, 2)` | $\vert{}0\rangle$ | **`0`** |
| `1` | `0` | `0` | `x(0)` $\to$ `ccx(0, 1, 2)` | $\vert{}0\rangle$ | **`0`** |
| `1` | `1` | `0` | `x(0)` $\to$ `x(1)` $\to$ `ccx(0, 1, 2)` | $\vert{}1\rangle$ | **`1`** |

---

## 📐 All 4 Quantum Circuit Diagrams

### Case 1: Input $A=0, B=0 \implies \text{Output } 0$
```text
q_0: ───────■──
            │  
q_1: ───────■──
     ┌───┐┌─┴─┐
q_2: ┤ M ├┤ X ├
     └───┘└───┘
c: 1/══════════
```

### Case 2: Input $A=0, B=1 \implies \text{Output } 0$
```text
q_0: ───────────■──
     ┌───┐      │  
q_1: ┤ X ├──────■──
     └───┘┌───┐┌─┴─┐
q_2: ─────┤ M ├┤ X ├
          └───┘└───┘
c: 1/═══════════════
```

### Case 3: Input $A=1, B=0 \implies \text{Output } 0$
```text
     ┌───┐      
q_0: ┤ X ├──────■──
     └───┘      │  
q_1: ───────────■──
     ┌───┐┌───┐┌─┴─┐
q_2: ┤ M ├┤ X ├┤ X ├
     └───┘└───┘└───┘
c: 1/═══════════════
```

### Case 4: Input $A=1, B=1 \implies \text{Output } 1$
```text
     ┌───┐      
q_0: ┤ X ├──────■──
     ├───┤      │  
q_1: ┤ X ├──────■──
     └───┘┌───┐┌─┴─┐
q_2: ─────┤ M ├┤ X ├
          └───┘└───┘
c: 1/═══════════════
```
