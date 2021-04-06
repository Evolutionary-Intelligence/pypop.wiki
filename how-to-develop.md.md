# How to Develop ```pypop```

## How to Code the ```Optimizer``` Class

The [```Optimizer```](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/core/optimizer.py) class is the **super-class** of all derived optimizers, including individual-based and population-based (aka evolutionary) algorithms. Here we give some **basic design principles** that need to follow when writing a new Optimizer class:

* Use [numpy.array](https://numpy.org/doc/stable/reference/generated/numpy.array.html) as the basic data structure of both individual (1-D array) and population (2-D array) **preferentially**.

* Use ```def __init__(self, problem, options):``` to initialize all the meta-parameters (aka hyper-parameters) of the optimizer.

* Use ```def initialize(self):``` to initialize the starting search point (which may be individual or population, depending on the optimizer).

* Use ```def iterate(self):``` to control the computing flow of one iteration (generation).

* Use ```def optimize(self, fitness_function=None):``` to control the entire computing flow including ```def initialize(self):``` and ```def iterate(self):``` (in a ```while``` loop).

* Use ```def _evaluate_fitness(self, x):``` to evaluate each individual's fitness, which also includes the update of best-so-far solution and fitness.

* Use ```def _check_terminations(self):``` to check all possible termination conditions in ```def optimize(self, fitness_function=None):``` (and if necessary ```def iterate(self):```).
