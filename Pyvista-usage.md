## Introduction

Displaying the geometry can be done in three ways.
 - When only a geometry is defined, only the GMSH display feature works currently. call .view() on your model object.
 - Using a BaseDisplay class instance such as the PVDisplay in `emerge.plotting.pyvista`.
 - Using your own methods.

# The philosophy
The goal will be to port all "viewing" actions through a base class called the `BaseDisplay`. This is defined in `emerge.plotting.display.py`. The BaseDisplay class describes what kind of plotting features there are. Different derived classes such as `PVDisplay` can inherit from BaseDisplay. It thus functions as a Protocol or AbstractBaseClass.

Eventually, anyone can design their own BaseDisplay implementation how they like it. Currently, the PyVista version is by far the best. Its load time is short and its fast for larger geometries (Matplotlib also has one that i'm working on but its really really slow).

# The PVDisplay class
The PVDisplay class inherits from BaseDisplay. There are two ways to use it.

In method 1 you pass the class type to the Simulation3D constructor in the beginning:
```python
with emerge.Simulation3D('Demo1_SIF', PVDisplay, 'DEBUG') as m:
```
Then, the Simulation3D class will create an instance that can be accessed in the above example as `m.display`. This will automatically be used after meshing when you call `m.view()`.

Another way is to manually create one. To do so, you must pass it with the models `Mesh3D` objecct.

```python
with emerge.Simulation3D('Demo1_SIF') as m:
    # Some code
    display = PVDisplay(m.mesh)
    display.add_object(my_shape, opacity=0.3, show_edges=True)
    display.show()
```
or directly using the automatically created display:
```python
with emerge.Simulation3D('Demo1_SIF', PVDisplay) as m:
    # Some code
    m.display = PVDisplay(m.mesh)
    m.display.add_object(my_shape, opacity=0.3, show_edges=True)
    m.display.show()
```
You can look at the different methods of thee PVDisplay class to see what is available. The `add.object()` method is a wrapper around pyvistas `add_mesh()` function so all keyword arguments can be used here as well. 