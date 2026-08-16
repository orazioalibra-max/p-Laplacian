# p-Laplacian solver for large p (FreeFem++)

Solver for the Dirichlet problem for the $p$-Laplacian,

$$-\nabla \cdot \left( |\nabla u|^{p-2} \nabla u \right) = f ,$$

solved in its variational form as the minimisation of the energy

$$J(u) = \frac{1}{p} \int |\nabla u|^p - \int f u .$$

The starting point was a FreeFem++ code by Prof. Marco Caliari, which converged for moderate exponents (up to about $p = 8$). The problem becomes degenerate as $p$ grows: the tangent operator is badly conditioned, and a solver started from scratch at large $p$ does not converge. We rebuilt the solution strategy to reach $p \approx 2000$ thanks to an adaptive continuation in $p$: rather than solving at the target exponent directly, $p$ is increased gradually and each converged solution is used as the initial guess for the next one. When an increment fails to converge, the step is halved and the increment retried.

## Files

- `Project/init_square.edp` — mesh, problem data and parameters.
- `Project/pLaplacianM.edp` — solver and continuation loop.

## Credits

Base code: Prof. Marco Caliari (University of Verona).

Continuation strategy and extension to large $p$: Ruben Franchetto and Orazio Alibrandi.
