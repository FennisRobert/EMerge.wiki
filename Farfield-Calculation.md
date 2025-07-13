# Introduction
In many applications you wish to compute the radiation far-field. This can easily be done in EMerge after defining an integration boundary. The boundary must either be the boundary between an air-domain and PML domain or the same boundary (or a subset of) an absorbing boundary. Integrating boundaries that are PEC for example will yield strange results.

## The basics
A far-field calculation is currently done only possible in a single phi/theta slice (no 3D plots). This will be added soon. To compute the far-field you simply use the following formula.

```python
import emerge as em
from emerge.plot import plot_ff

m = em.Simulation3D('ffsim')

## setup domain

abc_selection = air_box.outside()

m.mw.bc.AbsorbingBoundary(abc_selection)

data = m.mw.frequency_domain()

theta, E, H = data.field[0].farfield_2d((0,0,1),(1,0,0), boundary_selection)
plot_ff(theta, em.norm(E))
```
A little bit about the `farfield_2d(...)` function arguments
 * `ref_direction: tuple[float, float, float]`: The direction defined as `angle=0`
 * `plane_normal: tuple[float, float, float]`: An axis vector normal to the scan plane. For angles in the YZ-plane you give the normal as (1,0,0).
 * `faces: FaceSelection`: The boundary to integrate

Optionally you can define the angular range and step size. In the example above the farfield is computed for the first frequency sweep point (`data.field[0]`). The function returns the angles, E and H vector. If the angles have shape `(N,)` The E and H vectors both have the shape `(3,N)` where the X-component is in `[0,:]`, the Y-component in `[1,:]` and the Z-component in `[2,:]`. 