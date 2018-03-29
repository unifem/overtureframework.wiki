In general, when Overture applies BCs, it will pass in a forcing object, which can be constant or scalar field array. In order to interact with CG solvers, the key is to create a forcing array for a boundary and drive the array from some external functions.

For conjugate heat transfer problems, we already know that this can be done by extending a "user boundary type" and write driver routines that can be called by external libraries. This provides us the abilities to assign Dirichlet (temperature) and Neumann (heat flux) interfaces, i.e. T = g or dT/dn = g/kappa, where g is the forcing array. However, this does not solve the problem of applying Robin BC, which reads a*T+b*dT/dn=g. For CHT, the coefficients of the Robin setting (a, b, g) are in general not constant (heat transfer coefficient, ambient temperature, etc.). In order to make Cgins be aware of this specific Robin setting, we need to apply variable coefficients.

This can be done through an Overture object--BoundaryData, defined in Overture/op/src/BoundaryData.h. This class is the actual object that holds the forcing array, and this time, we need to call its getVariableCoefficientBoundaryConditionArray method, which will return an array of dimension 4, say varCoeff. Then varCoeff(X,Y,Z,0)=a, varCoeff(X,Y,Z,1)=b, with the forcing array g, we can apply the Robin BC for CHT.

TODO test this!

We probably need to explicit add setVariableCoefficientOption in insBC.C??
