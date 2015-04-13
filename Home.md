Welcome to the LiBatterySim++ wiki!

The goal of LiBatterySim++ is to create a single software package capable of handling both standard industry models as well as new research models. By exploiting C++ features, such as operator overloading, automatic differentiation and class templating, a framework that offers speed and flexibility can be created to generate results from current models as well as newly developed ones.

The current plan for this software is as follows:
* The main function will tie the pieces together, initializing variables and objects, and coordinating the input, output, and non-linear solver functions
* The non-linear solver computes the update values for different variables (e.g. [Li+], [Li], phi) by Newton's method or other applicable methods (e.g BDF)
* The linear solver solves Ax=b for x, to calculate the update vector for the system
* An automatic differentiation package will allow the Jacobian to be performed quickly and allow new models to be tested quickly and easily
* The output can be sent to other software (e.g. MATLAB via .mat files) for analysis and plotting

For more information about what is completed and what is left to do, [please see the "To Do" page.](https://github.com/trf86/LiBatterySimCpp/wiki/To-Do)
