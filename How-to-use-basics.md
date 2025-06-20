## Introduction

In this wiki page I'd like to discuss how to use the fem library.

## Installation

To install, currently download the repository and place the "fem" folder in whatever folder you want to put your Python scripts in. Then you can import it as
```python
import emerge as em
```
And use it

## Basic usage
The CAD and meshing library GMSH requires you to start and finalize the API. To automate this process and be sure that the API is closed even if your code crashes, all CAD and simulation interaction should be done inside the Simulation3D's context manager.

```python
import emerge as em

with em.Simulation3D("file_name", loglevel='INFO) as m:
    pass
```

You can set the loglevel to `DEBUG` if you need more information.

# Display features
Viewing your geometries, solutionts etc will be done through an interface class called `BaseDisplay`. A comprehensive class will be made for different plotting libraries like Pyvista, Mayavi etc. Matplotlib is quite slow in 3D. GMSH also has its own viewer. To view your geometry you can call the `model.view()` function. There currently exists a setup of a fairly well working viewing interface called the PVDisplay. To use it in your model you initialize it as:

```python
import emerge as em
from emerge.plotting.pyvista import PVDisplay

with em.Simulation3D('Combline_DEMO', PVDisplay, loglevel='DEBUG') as m:
    pass
```
If you want, you can also create your own Display class.

If a mesh is not generated yet, you can still call the .view() method of your Simulation3D model. This will then default to the GMSH viewer. Just click it away, its only for viewing purposes.

## Help/How to use
If you use a modern IDE with auto-completion and documentation you can call the following methods on your Simulation3D model:

```python
import emerge as em
from emerge.plotting.pyvista import PVDisplay

with em.Simulation3D('Combline_DEMO', PVDisplay, loglevel='DEBUG') as m:
    m.step1(...
```
In software like VSCode this should show you how to proceed in the simulation (what to do next). There currently is not much instruction yet.  You can use the following template file for new simulations.

```python
import emerge as em
import numpy as np
from emerge.plotting.pyvista import PVDisplay

## DEFINE CONSTANTS HERE
with em.Simulation3D('project_name_that_is_not_used', PVDisplay, loglevel='DEBUG') as m:
    
    # CREATE GEOMETRIES USING THE FEM.MODELING OPTIONS
    box = em.modeling.Box(...)
    
    # DEFINE MATERIALS AND ASSIGN THEM
    my_material = em.Material(er=4, color=(...))
    box.material = my_material
    
    # PASS ALL RESULTANT GEOMETRIES TO THE DEFINE_GEOMETRY() METHOD
    m.define_geometry(box, feed1out, feed2out)
    
    # YOU CAN VIEW YOUR RESULT
    m.view()
    
    # DEFINE YOUR SIMULATION FREQUENCY
    m.physics.set_frequency(np.linspace(6e9, 8e9, 41))

    # OPTIONALLY SET YOUR MESHING RESOLUTION (0.25 means 0.25 of a wavelength)
    m.physics.resolution = 0.25

    # GENERATE THE MESH
    m.generate_mesh()

    # VIEW THE MESH
    m.view()

    # CREATE BOUNDARY CONDITION OBJECTS
    # First create a selection of faces
    my_face m.select.face.near(...)
    # Then use them
    port1 = fem.bc.ModalPort(m.select.face.near(my_face, 1, True)
    pec = fem.bc.PEC(stripline_stuff)
    
    # PASS THE BOUNDARY CONDITIONS TO THE PHYSICS
    m.physics.assign(port1, pec)

    # (OPTIONAL) EXECUTE A MODAL ANALYSIS FOR ALL MODAL PORTS
    m.physics.modal_analysis(port1, 1, direct=True, TEM=True)
    
    # EXECUTE THE FREQUENCY DOMAIN SIMULATION
    data = m.physics.frequency_domain()
    
    # EXTRACT YOUR SPARAMETERS
    f, S11 = data.ax('freq').S(1,1)
    f, S21 = data.ax('freq').S(2,1)
    
    # CREATE SAMPLE POINTS TO FIND THE E-FIELD
    xs = np.linspace(0, Lbox, 41)
    ys = np.linspace(-a/2, a/2, 11)
    zs = np.linspace(0, b, 15)

    X, Y, Z = np.meshgrid(xs, ys, zs, indexing='ij')
    X = X.flatten()
    Y = Y.flatten()
    Z = Z.flatten()
    
    # INTERPOLATE THE RESULTS
    Ex, Ey, Ez = data.item(11).interpolate(X,Y,Z,data.item(11).freq).E


```
