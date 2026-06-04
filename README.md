# Artificial_Neural_Networks_for_Solving_Ordinary_and_Partial_Differential_Equations

Authored a project modernizing the Lagaris et al. framework by implementing neural network solvers for ordinary and partial differential equations using PyTorch. Analyzed the usability of the framework on modern hardware, benchmarking performance and solution fidelity against the traditional Galerkin Finite Element Method. This repository contains the code for training and benchmarking the neural network solver. Below is an overview of the included files and how to use the code.

## File Structure

* **nns.ipynb**: The primary Jupyter notebook containing the full implementation of the custom neural network architectures (`DEnet`), trial solution structures, loss minimization algorithms across diverse problem domains, and evaluation benchmarks.

## Running the Code

To run the simulation, follow these steps:
1. Open the `nns.ipynb` notebook in a Jupyter environment.
2. Ensure you have the necessary libraries installed (`numpy`, `torch`, `matplotlib`, `time`, and `copy`).
3. Locate the configuration sections where execution environments and grid discretization constraints are defined.
4. Modify parameters within the code cells to alter performance testing setups or matching grid nodes according to your analysis requirements:
5. Execute the cells sequentially to minimize operator residuals, track execution scaling, and plot benchmarks.