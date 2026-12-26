# Final summary — no strict beat achieved

Outcome: tie with the published best (1.502743486709583, unchanged reference omitted). Nothing scored below 1.5026648331747963, nor below the published value.

Search results (basin hopping, sequential LP + HiGHS IPM):
- n=512: best 1.5042041 (block-shift hop, seed 32); 84 hops, optima cluster 1.50421–1.50440 for gentle perturbations, 1.505–1.52 for violent ones.
- n=1024: best 1.5035267 (plain SLP optimum, 120 iterations); 18 hops, all worse.
- n=2048: 1.5030502 after 20 unconverged iterations.
- Upsampling these to n=65536 keeps their scores exactly (block-constant steps).

Interpretation: the published vector behaved like a local optimum under the methods tested. In its basin the discrete optimum follows roughly 1.5026648 + 5.15/n, which suggests a possible limit but does not establish one. Gentle perturbations returned to similar values. Strong ones did worse. A different basin was sought, which none of the tried methods (EG with softmax smoothing, truncated Newton with FFT Hessians, sequential LP at n<=2048, block/sliver-restricted LPs at n=65536/131072, Levenberg-Marquardt equalisation, reflections/shifts/mixtures) found within the run. HiGHS presolve made dense SLPs at n>=4096 take >15 min per LP, which blocked the refinement chain at higher resolution.

See results-log.md for the score formula and measurements.
