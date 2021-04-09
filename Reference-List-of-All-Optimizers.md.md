# Reference List of All Optimizers

```
“It is both enjoyable and educational to hear the ideas directly from the creators”.
From Hennessy, J.L. and Patterson, D.A., 2019. Computer architecture: A quantitative approach (Sixth Edition). Elsevier.
```

## Particle Swarm Optimizer (PSO)

The Particle Swarm Optimizer ([PSO](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/pso/pso.py)) class is the base class of all PSO variants, including Particle Swarm Optimizer with Global Topology ([PSOGT](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/pso/psogt.py)) and Particle Swarm Optimizer with Ring Topology ([PSORT](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/pso/psort.py)).

* Shi, Y. and Eberhart, R., 1998, May. A modified particle swarm optimizer. In IEEE World Congress on Computational Intelligence (pp. 69-73). IEEE.

## Random (Stochastic) Search (RS)

The Random Search ([RS](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/rs/rs.py)) class is the base class of all individual-based random search optimizers, including Pure Random Search ([PRS](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/rs/prs.py)), Random Hill Climber ([RHC](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/rs/rhc.py)).

* Brooks, S.H., 1958. A discussion of random methods for seeking maxima. Operations Research, 6(2), pp.244-251.

### ```RHC```

* https://github.com/pybrain/pybrain/blob/master/pybrain/optimization/hillclimber.py
* Levine, D., 1997. Commentary—Genetic algorithms: A practitioner's view. INFORMS Journal on Computing, 9(3), pp.256-259.
