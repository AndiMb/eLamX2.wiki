## General

## Structure

### 1. layer data

In this module, the layer data (e.g. material, failure criterion and thickness) are specified first. 

[[images/layer_data.png|Layer data]]

### 2nd constraint definition

1 - In the first step, select between calculation and plate buckling.

2 - Then confirm the constraint definition.

3 - Plate buckling and calculations are listed in the constraint list.

4 - The properties of the constraint are defined in this area.

[[images/constraint_definition.png|Constraint definition]]

### 3rd algorithm

This is where you define the optimization algorithm (Branch and Bound Algorithm, Genetic Algorithm, Sequential Decision Algorithm or Todoroki Algorithm).

[[images/algorithm.png|Algorithm]]

### 4th optimization

1 - Summary of the input data

The data entered in the first steps is listed again here.

2 - Optimize button

Confirming this button starts the optimization.

3 - Edit button

By editing you can add new laminate.

4 - Cancel button

The button is used to cancel the optimization.

5 - Result summary

This field shows the results (best laminate, reserve factor, number of layers, number of restriction evaluations).

6 - Optimization history

The diagram gives information about the progress of the optimizaiton by plotting the number of layers and the minimum reserve factor over the number of constraint evaluations.

[[images/optimization.png|Optimization]]
