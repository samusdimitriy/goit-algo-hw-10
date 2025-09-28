# Run the project

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python main.py
```

# Coin Change Problem: Greedy vs Dynamic Programming

## Algorithms
- **Greedy Algorithm**  
  Picks the largest coin denomination at each step until the amount is formed.  
  - Time complexity: **O(n)**, where `n` is the number of coin denominations.  
  - Extremely fast, even for very large amounts.  
  - Always optimal only for *canonical coin systems* (like `[50, 25, 10, 5, 2, 1]`).

- **Dynamic Programming (Minimum Coins)**  
  Finds the true minimum number of coins for any coin system.  
  - Time complexity: **O(amount × n)**.  
  - Guarantees optimality for all coin systems.  
  - Much slower for large amounts and uses more memory.

---

## Experiments

We tested both algorithms with the canonical coin system `[50, 25, 10, 5, 2, 1]` for a range of amounts.

| Amount | Greedy result | DP result | Greedy time (ms) | DP time (ms) |
| ---: | --- | --- | ---: | ---: |
| 1 | `{1: 1}` | `{1: 1}` | 0.006 | 0.007 |
| 123 | `{50: 2, 10: 2, 2: 1, 1: 1}` | `{1: 1, 2: 1, 10: 2, 50: 2}` | 0.0019 | 0.0478 |
| 1,000 | `{50: 20}` | `{50: 20}` | 0.0014 | 0.3866 |
| 10,000 | `{50: 200}` | `{50: 200}` | 0.0012 | 4.0757 |
| 200,000 | `{50: 4000}` | `{50: 4000}` | 0.0055 | 89.5400 |


---

## Observations
1. For this canonical coin system, **both algorithms produce identical coin combinations**, confirming greedy optimality here.
2. Greedy finishes in microseconds and scales with the number of denominations (`O(k)`), so runtime stays flat as the amount grows.
3. The DP method guarantees the minimum coin count but scales with the target amount (`O(amount × k)`), reaching ~90 ms for 200 000 even with only six denominations.
4. For non-canonical systems greedy can miss the optimum (e.g. coins `[1, 3, 4]`, amount `6` → greedy `4+1+1` vs optimal `3+3`).

---

## Conclusions
- Use **Greedy** when:
  - The coin system is canonical (like common currency denominations).
  - Performance is critical and optimality is guaranteed.
- Use **Dynamic Programming** when:
  - The coin system is arbitrary and greedy may fail.
  - Exact minimum number of coins is required.

In summary:  
**Greedy is faster but limited.**  
**DP is slower but always correct.**

# Monte Carlo Integration

This project demonstrates how to approximate definite integrals using the **Monte Carlo method** and compare the results against the exact solution computed with SciPy’s `quad` function.

---

## Method Explanation

The goal is to estimate the integral

`I = ∫[a,b] f(x) dx`

using random sampling.

1. **Generate random samples**  
   Draw `N` random points uniformly in the interval `[a, b]`.

2. **Evaluate the function**  
   Compute `f(x)` for each random point.

3. **Compute the mean**  
   Approximate the expected value of the function:  
   mean ≈ (1 / N) · Σ f(xᵢ),  i = 1..N

4. **Scale by interval length**  
   Multiply the average by the interval width:  
   I ≈ (b − a) · mean

5. **Accuracy**  
   - Improves as the number of samples increases (`N → ∞`).  
   - Error decreases roughly as `1 / √N`.

### Experiment results

- Function: `f(x) = x²`, interval `[0, 2]`
- Samples: `200 000`
- Monte Carlo estimate: `2.66645452` with standard error `±0.00533505`
- `scipy.integrate.quad`: `2.66666667` (reported error `≈2.96e-14`)
- Analytical solution: `2.66666667`
- Absolute Monte Carlo error: `0.00021214` (≈0.008%) — well within one standard error, matching the expected statistical accuracy.
