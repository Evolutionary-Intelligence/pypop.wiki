# Reference List of All Optimizers

```
“It is both enjoyable and educational to hear the ideas directly from the creators”.
From Hennessy, J.L. and Patterson, D.A., 2019. Computer architecture: A quantitative approach (Sixth Edition). Elsevier.
```

**Here we thank all the authors/coders very much for making their source code openly available**, which makes this library more easier to develop.

## Particle Swarm Optimizer (PSO)

The Particle Swarm Optimizer ([PSO](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/pso/pso.py)) class is the base class of all PSO variants, including Particle Swarm Optimizer with Global Topology ([PSOGT](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/pso/psogt.py)), Particle Swarm Optimizer with Ring Topology ([PSORT](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/pso/psort.py)), Comprehensive Learning Particle Swarm Optimizer ([CLPSO](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/pso/clpso.py)).

* Kennedy, J. and Eberhart, R., 1995, November. Particle swarm optimization. In Proceedings of International Conference on Neural Networks (Vol. 4, pp. 1942-1948). IEEE.

* Shi, Y. and Eberhart, R., 1998, May. A modified particle swarm optimizer. In IEEE World Congress on Computational Intelligence (pp. 69-73). IEEE.

### ```CLPSO```

* Liang, J.J., Qin, A.K., Suganthan, P.N. and Baskar, S., 2006. Comprehensive learning particle swarm optimizer for global optimization of multimodal functions. IEEE Transactions on Evolutionary Computation, 10(3), pp.281-295.

* https://github.com/P-N-Suganthan/CODES/blob/master/2006-IEEE-TEC-CLPSO.zip (thanks to [Suganthan, P.N.](https://www3.ntu.edu.sg/home/epnsugan/) for making its MATLAB source code open)

## Random (Stochastic) Search (RS)

The Random Search ([RS](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/rs/rs.py)) class is the base class of all individual-based random search optimizers, including Pure Random Search ([PRS](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/rs/prs.py)), Random Hill Climber ([RHC](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/rs/rhc.py)).

* Brooks, S.H., 1958. A discussion of random methods for seeking maxima. Operations Research, 6(2), pp.244-251.

```
“While pure random search (the Monte Carlo method), the simplest of all optimization techniques, is universally applicable,
it is also much too inefficient to be taken seriously.”
From Preuss, M., 2015. Multimodal optimization by means of evolutionary algorithms. Springer International Publishing.
```

### ```PRS```

* Zabinsky, Z.B., 2003. Pure random search and pure adaptive search. In Stochastic Adaptive Search for Global Optimization (pp. 25-54). Springer, Boston, MA.
* Towfighi, S., 2020. PyGOURGS-global optimization of n-ary tree representable problems using uniform random global search. Journal of Open Source Software, 5(47), p.2074.

### ```RHC```

* https://github.com/pybrain/pybrain/blob/master/pybrain/optimization/hillclimber.py
* Mühlenbein, H., Schomisch, M. and Born, J., 1991. The parallel genetic algorithm as function optimizer. Parallel Computing, 17(6-7), pp.619-632.
* Goldberg, D.E., 1994. Genetic and evolutionary algorithms come of age. Communications of the ACM, 37(3), pp.113-120.
* Levine, D., 1997. Commentary—Genetic algorithms: A practitioner's view. INFORMS Journal on Computing, 9(3), pp.256-259.
* Silva, L., Bellon, O.R.P. and Boyer, K.L., 2005. Precision range image registration using a robust surface interpenetration measure and enhanced genetic algorithms. IEEE Transactions on Pattern Analysis and Machine Intelligence, 27(5), pp.762-776
