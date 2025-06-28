## Introduction

Displaying the geometry can be done in three ways.
 - When only a geometry is defined, only the GMSH display feature works currently. call .view() on your model object.
 - Using a BaseDisplay class instance such as the PVDisplay in `emerge.plot.pyvista`.
 - Using your own methods.

# The philosophy
The goal will be to port all "viewing" actions through a base class called the `BaseDisplay`. This is defined in `emerge.plot.display.py`. The BaseDisplay class describes what kind of plotting features there are. Different derived classes such as `PVDisplay` can inherit from BaseDisplay. It thus functions as a Protocol or AbstractBaseClass.

Eventually, anyone can design their own BaseDisplay implementation how they like it. Currently, the PyVista version is by far the best. Its load time is short and its fast for larger geometries (Matplotlib also has one that i'm working on but its really really slow).

# The PVDisplay class
The PVDisplay class inherits from BaseDisplay. As of version 0.2.0, the PVDisplay is used as the default display and no longer has to be manually included.

Thus if you run:
```python
model = emerge.Simulation3D('Demo1_SIF')
```
Then, the Simulation3D class will be automatically created which can then be accessed with `model.display`. This will automatically be used after meshing when you call `m.view()`.

Another way is to manually create one. To do so, you must pass it with the models `Mesh3D` objecct.

```python
model = emerge.Simulation3D('Demo1_SIF')
# Some code
display = PVDisplay(model.mesh)
display.add_object(my_shape, opacity=0.3, show_edges=True)
display.show()
```
or directly using the automatically created display:
```python
model = emerge.Simulation3D('Demo1_SIF', PVDisplay)
# Some code
model.display = PVDisplay(model.mesh)
model.display.add_object(my_shape, opacity=0.3, show_edges=True)
model.display.show()
```
You can look at the different methods of thee PVDisplay class to see what is available. The `add.object()` method is a wrapper around pyvistas `add_mesh()` function so all keyword arguments can be used here as well. 