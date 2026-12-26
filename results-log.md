# First autocorrelation inequality search results

All scores computed offline with the arena formula `max(numpy.convolve(f,f)*dx)/((sum f)*dx)^2`, `dx = 0.5/n` (reproduces the published 1.502743486709583 exactly on the declared input).

## Reference points
| construction | n | score |
|---|---|---|
| published (Atris 2615, unchanged) | 65536 | 1.502743486709583 |
| published, upsampled x2 / x4 (step function) | 131072 / 262144 | 1.502743486709583 (identical, as expected for a step function with flat maximum) |
| published, block-summed (coarse) | 4096 / 1024 / 512 / 256 | 1.5596 / 1.6024 / ~1.65 / ~1.9 |

## Sequential LP (HiGHS IPM, linearised minimax with trust region), basin of the published
| n | reported score (2,048 unfinished) |
|---|---|
| 256 | 1.5057056423 |
| 512 | 1.5041830798 |
| 1024 | 1.5035696582 |
| 1536 | 1.5035192444 |
| 2048 | 1.5030463416 |
| 4096 | not reached (one LP > 25 min: HiGHS presolve on the dense 4000x4097 model) |

Random starts at n=512 (4 seeds): 1.5198, 1.5220, 1.5260, 1.5225 (far worse basins).

## First-order methods from the published point (n=65536 and x2 upsampled)
Exponentiated gradient with softmax smoothing, beta in {2e3, 1e5, 1e6}, eta in {2e-6 .. 5e-4}: the max first rises to 1.5029-1.5036 and then creeps back down towards 1.5027434 from above; never below. Truncated Newton on the smoothed objective (exact Hessian via FFT, verified by finite differences): reduced gradient ~3e-5, no admissible descent step. No improving step was observed at n=65536. The published vector’s self-convolution is flat to 1e-9 over 31,160 shifts.

## Structural facts used
- Individual convolution coefficients can be nonconvex on the simplex. This observation alone does not establish nonconvexity of their maximum or the number of local optima.
- Quantisation model: in the published basin the discrete optimum behaves like ~1.5026648 + 5.15/n (fits n=65536 exactly); this fit is an extrapolation. The limiting score remains unknown.
- Block-restricted LPs at n=65536 (block sizes 8-64) and sliver-restricted LPs at n=131072: too slow with HiGHS (minutes per LP, presolve dominated) and the trust-region steps are either destructive (>1% relative change raises the score to 1.54-1.59) or negligible.

## Deliverable
The submitted vector was the unchanged published reference, omitted here. There was no improvement.
