# An Open-Source Pure-Python Library for Population-based Black-Box Optimization (BBO), Particularly Large-Scale BBO

## Library Dependency

The ```pypop7``` library depends heavily on the following core Python library: 

* **[NumPy](https://numpy.org/)**: Harris, C.R., Millman, K.J., van der Walt, S.J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N.J., Kern, R., et al., 2020. [Array programming with NumPy](https://www.nature.com/articles/s41586-020-2649-2). Nature, 585(7825), pp.357-362.

## How to Code the ```Optimizer``` Class

### Common Definitions

```fitness_function```: objective/cost/fitness/loss/reward/energy/quality function to be minimized (optimization problem / energy potential).

```x```: decision vector (offspring) / candidate solution, aka a set of decision/control/object variables (parameters).

```y```: objective function (fitness) value.

### Base Class

The [```Optimizer```](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/core/optimizer.py) class is the **super-class** of all derived optimizers, including individual-based and population-based (aka evolutionary) algorithms. Here we give some **basic design principles** that need to follow when writing a new Optimizer class:

* Use [numpy.array](https://numpy.org/doc/stable/reference/generated/numpy.array.html) as the basic data structure of both individual (1-D array) and population (2-D array) **preferentially**.

* Use ```def __init__(self, problem, options):``` to initialize all the meta-parameters (aka hyper-parameters) of the optimizer.

* Use ```def initialize(self):``` to initialize the starting search point (which may be individual or population, depending on the optimizer).

* Use ```def iterate(self):``` to control the computing flow of one iteration (generation).

* Use ```def optimize(self, fitness_function=None)``` to control the entire computing flow including ```def initialize(self)``` and ```def iterate(self)``` (in a ```while``` loop). Here ```fitness_function``` (aka objective function in the optimization community) will be automatically assigned to ```self.fitness_function``` if not ```None```.

* Use ```def _evaluate_fitness(self, x):``` to evaluate each individual's fitness, which also includes the update of best-so-far solution and fitness.

* Use ```def _check_terminations(self):``` to check all possible termination conditions in ```def optimize(self, fitness_function=None):``` (and if necessary ```def iterate(self):```).

## How to Control Repeatability of Randomized Optimizers

According to the latest guideline of ```numpy```, we **strictly** employ [Generator](https://numpy.org/doc/stable/reference/random/generator.html) to ensure the **repeatability** of numerical experiments on randomized optimizers.

* For flexibility, we provide two options, ```self.rng_initialization``` (based on ```self.seed_initialization```) and ```self.rng_optimization``` (based on ```self.seed_optimization```), to control the random number generation for two different optimization stages (*initialization* and *optimization*), respectively.

* For simplicity, in practice we can use ```self.rng``` (based on ```self.seed_rng```) to generate both ```self.seed_initialization``` and ```self.seed_optimization``` at one time.
