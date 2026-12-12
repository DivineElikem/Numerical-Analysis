# Numerical Analysis Methods in Python

Python implementations of the numerical methods from my numerical analysis course. Each script prints every iteration, so you can check it step by step against a hand calculation.

| Script | Method | Solves |
|---|---|---|
| `jacobi.py` | Jacobi iteration | 3×3 linear system *Ax = b* |
| `seidel.py` | Gauss–Seidel iteration | 3×3 linear system (uses updated values immediately, so it converges faster than Jacobi) |
| `sornew.py` | Successive over-relaxation (SOR) | 3×3 linear system with relaxation factor ω |
| `kutta-simpson.py` | 4th-order Runge–Kutta start + Milne–Simpson corrector | ODE initial-value problem *y′ = f(x, y)* |
| `bashford-moulton.py` | Modified Euler start + Adams–Bashforth–Moulton predictor–corrector | ODE initial-value problem |
| `svm.py` | Support vector machine classifier (scikit-learn) | Diabetes outcome prediction (needs `Diabetes.csv`) |

## Run

```bash
python seidel.py
```

Only `sornew.py` (NumPy) and `svm.py` (pandas, scikit-learn) need extra packages.

---

**Author:** Ackah Divine Elikem · [GitHub](https://github.com/DivineElikem)
