## Introduction
The current best direct solver available is PyPARDISO. The PARDISO solver does not run on ARM processors like with the new Mac computers.

To remedy this there is a fast implementation of the SuperLU solver that will be automatically activated if you run on an ARM chip. SuperLU does not use PARDISO's distributed processing algorithm and it also doesn't optimize the algebraic factorization which means that it is slightly slower. However, there is a current implementation for the frequency domain method that is parallized.

# How to set it up
Running the `GMSH` API already requires you to put your code in an indented environment. This will get worse. To run parallel processes you **have** to put your entire simulation in a `main()` function. Therefore, to run your parallel simulation, your file should look like this.

```python
import fem

def main():
    with fem.Simulation3D(...) as m:
        # Generate your geometry
        # Setup your physics
        data = m.physics.frequency_domain_par(njobs=3) 

if __name__ == "__main__":
    main()
```