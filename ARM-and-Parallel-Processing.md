## Introduction
The current best direct solver available is PyPARDISO. The PARDISO solver does not run on ARM processors like with the new Mac computers.

To remedy this there is a fast implementation of the SuperLU solver that will be automatically activated if you run on an ARM chip. SuperLU does not use PARDISO's distributed processing algorithm and it also doesn't optimize the algebraic factorization which means that it is slightly slower. However, there is a current implementation for the frequency domain method that is multi-threaded. For more information on SuperLU optimisation, check the relevant wiki page.

# How to set it up
To run parallel processes, all you have to do is simply call the `frequency_domain_par` method:

```python
import fem

with fem.Simulation3D(...) as m:
    # Generate your geometry
    # Setup your physics
    data = m.physics.frequency_domain_par(njobs=3) 

if __name__ == "__main__":
    main()
```