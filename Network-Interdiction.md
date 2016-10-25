The [network_interdiction](https://github.com/Pyomo/PyomoGallery/tree/master/network_interdiction) examples directory contains several examples of network interdiction models.  From least complicated to most complicated, they are:

1. [Shortest path interdiction](https://github.com/Pyomo/PyomoGallery/tree/master/network_interdiction/shortest_path)
2. [Max flow interdiction](https://github.com/Pyomo/PyomoGallery/tree/master/network_interdiction/max_flow)
3. [Min cost flow interdiction](https://github.com/Pyomo/PyomoGallery/tree/master/network_interdiction/min_cost_flow)
4. [Multi commodity flow interdiction](https://github.com/Pyomo/PyomoGallery/tree/master/network_interdiction/multi_commodity_flow)

Each of the examples is structured in a similar way.  There is a main class that contains the Pyomo model.  That class takes as input several CSV files, describing the network structure and its associated data, as well as the number of attacks for the interdiction model.  Calling the solve `solve()` and `printSolution()` methods solves the model, and prints the solution in a human legible format.

Each directory includes example input files and an `.ipynb` file that contains an example run of the network interdiction model.