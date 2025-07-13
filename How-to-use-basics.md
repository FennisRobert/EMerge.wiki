## Introduction

In this wiki page I'd like to discuss how to use the fem library.

## Installation

To install, currently download the repository and place the "fem" folder in whatever folder you want to put your Python scripts in. Then you can import it as
```python
import emerge as em
```
And use it

## Basic usage
Since version 0.2.0, you can simply create a `Simulation3D` object for your model. It will automatically handle closing the GMSH API on the background.

```python
import emerge as em

model = em.Simulation3D("file_name", loglevel='INFO) # loglevel argument is optional
```

You can set the loglevel to `DEBUG` if you need more information.

# Display features
Viewing your geometries, solutionts etc will be done through an interface class called `BaseDisplay`. A comprehensive class will be made for different plotting libraries like Pyvista, Mayavi etc. Matplotlib is quite slow in 3D. GMSH also has its own viewer. To view your geometry you can call the `model.view()` function. The current version of EMerge default to the PVDisplay but your own display class can be made and passed if you want to.

If a mesh is not generated yet, you can still call the .view() method of your Simulation3D model. This will then default to the GMSH viewer. Just click it away, its only for viewing purposes.

## Help/How to use
If you use a modern IDE with auto-completion and documentation you can call the following methods on your Simulation3D model:

```python
import emerge as em

model = em.Simulation3D('Combline_DEMO')
model.step1(...
```
In software like VSCode this should show you how to proceed in the simulation (what to do next). There currently is not much instruction yet.  You can use the following template file for new simulations.

```python
import emerge as em
import numpy as np

## DEFINE CONSTANTS HERE
m = em.Simulation3D('project name')
    
# CREATE GEOMETRIES USING THE FEM.MODELING OPTIONS
box = em.modeling.Box(...)

# DEFINE MATERIALS AND ASSIGN THEM
my_material = em.Material(er=4, color=(...))
box.material = my_material

# PASS ALL RESULTANT GEOMETRIES TO THE DEFINE_GEOMETRY() METHOD
m.define_geometry(box, some_other_geometry, some_final_geometry)
    
# YOU CAN VIEW YOUR RESULT
m.view()
    
# DEFINE YOUR SIMULATION FREQUENCY
m.physics.set_frequency(np.linspace(6e9, 8e9, 41)

# OPTIONALLY SET YOUR MESHING RESOLUTION (0.25 means 0.25 of a wavelength)
m.mw.resolution = 0.25

# GENERATE THE MESH
m.generate_mesh()

# VIEW THE MESH
m.view()

# CREATE BOUNDARY CONDITION OBJECTS
# First create a selection of faces
my_face = m.select.face.near(...)

# Then use them
port1 = em.mw.bc.ModalPort(m.select.face.near(my_face, 1, True)
pec = em.mw.bc.PEC(stripline_stuff)

# (OPTIONAL) EXECUTE A MODAL ANALYSIS FOR ALL MODAL PORTS
m.mw.modal_analysis(port1, 1, direct=True, TEM=True)

# EXECUTE THE FREQUENCY DOMAIN SIMULATION
data = m.mw.frequency_domain()

# EXTRACT YOUR SPARAMETERS
f = data.scalar.grid.freq
S11 = data.scalar.grid.S(1,1)
S21 = data.scalar.grid.S(2,1)

# CREATE SAMPLE POINTS TO FIND THE E-FIELD
xs = np.linspace(0, Lbox, 41)
ys = np.linspace(-a/2, a/2, 11)
zs = np.linspace(0, b, 15)

X, Y, Z = np.meshgrid(xs, ys, zs, indexing='ij')
X = X.flatten()
Y = Y.flatten()
Z = Z.flatten()

# INTERPOLATE THE RESULTS
Ex, Ey, Ez = data.field[11].interpolate(X,Y,Z,data.item(11).freq).E


```
# The Simulation3D data structure
The following is a summary of all relevant attributes of the Simulation3D class object.

```python
import emerge as em

model = em.Simulation3D('name')

model: Simulation3D                     # The simulation object
model.mesh: Mesh3D                      # The mesh object
model.mesher: Mesher                    # The mesher class with mesh command functions
model.mw: Microwave3D                   # The Microwave physics class object
model.mw.bc: BoundaryConditions         # The boundary condition container/manager
model.display: PVDisplay                # The PyVista display interface
model.data: SimulationDataset           # The container for all simulation data
model.data.mw: MWData                   # All Microwave physics related data
model.data.mw.field: BaseDataset        # All 3D E-field data
model.data.mw.scalar: BaseDataset       # All scalar data like S-parameters
model.data.mw.field[0]: MWField         # A representation of field solution. Has convenient methods for cutplanes etc.
model.data.mw.scalar.grid: MWScalarGrid # Gritted scalar data. 
model.geo: Builder                      # A novel geometry builder interface
model.select: Selector                  # A selector object with easy selection methods.
```

# EMerge module
The following is a quick overview of most important features/sub-modules in emerge

```python
emerge                 # The main namespace for EMerge
emerge.geo             # Most geometry functions/objects/classes
emerge.plot            # Convenient plot functions for emerge
emerge.lib             # A collection of constants and materials

# Objects, Classes and Functions
emerge.Simulation3D                   # The main simulation object
emerge.GCS                            # The global coordinate system
emerge.CS, emerge.CoordinateSystem    # The coordinate system constructor
emerge.Axis                           # A 3D axis/vector object
emerge.XAX/YAX/ZAX                    # Defaults for the common axes
emerge.HexCell/RectCell               # Interface for rect or hexagonal tilings
emerge.Material                       # The Material class constructor
emerge.howto                          # The _HowToClass instance that contains methods for tutorial/documentation.
```