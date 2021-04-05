# How to Develop ```pypop```

## How to Code the ```Optimizer``` Class

The [```Optimizer```](https://github.com/Evolutionary-Intelligence/pypop/blob/main/optimizers/core/optimizer.py) class is the **super-class** of all derived optimizers, including individual-based and population-based (aka evolutionary) algorithms. Here we give some **basic design principles** that need to follow:

* Use ```def __init__(self, problem, options):``` to initialize all the meta-parameters (aka hyper-parameters) of the optimizer.

* Use ```def initialize(self):``` to initialize the starting search point (which is individual or population, depending on the optimizer).

* Use [numpy.array](https://numpy.org/doc/stable/reference/generated/numpy.array.html) as the basic data structure of population **preferentially**.
