## Spatial Dimension

* Check domain size and dimension issues
> * Don’t assume 1D, 2D, and 3D results will be the same

In setting up a problem to perform numerical simulation, it is important for to understand the role of spatial dimensions in the underlying physics and its impact on the simulation results. Phase-field models describe microstructures in either 1D, 2D or 3D domains. Fraction of interface region relative to bulk phase region governs physical properties. 
In classical sharp-interface description, interfaces have one dimension lower than the dimension of the system.

In many cases, simulations are performed in reduced dimensions to reduce computational costs. Important in comparing or predicting simulation results with reality or experimentation. Do the reduced dimension simulations capture reality? How can results of reduced dimension simulation be extrapolated to 3D?
In other situations, it might be appropriate to model the problem in 1D or 2D. (due to symmetry)

For example, the force due to interfacial tension, nucleation barrier due to energy required to create the interface
Difference in driving force, force balance, critical size, evolution (growth or coarsening) kinetics
Morphologies in 2D vs. 3D

Do not assume that 1D, 2D and 3D simulations will be identical. 

### Example
[Nucleation benchmark](https://www.sciencedirect.com/science/article/abs/pii/S0927025621000963?via%3Dihub)

We consider the example where the ratio of total interfacial energy to volume free energy of the bulk phase nucleus.

To demonstrate an example, let's consider a 
simple possible phase field model with a single non-conserved order parameter, which describes an isothermal pure substance with one liquid phase (order parameter = 0) and one solid (order parameter = 1) phase. 
$\Delta f$ is the nucleation driving force for the solid phase. $\gamma$ is the free energy of the interface.
The radius and nucleation barrier can be determined from the classical nucleation theory under the sharp-interface limit.
The free energy of the nucleus particle is a balance between the energy cost in forming the interface, and the free energy from the driving force which is released when the particle forms. When the rate of change of free energy with respect to particle size is negative, the particle grows, otherwise it shrinks and dissolves. 

<img width="285" alt="2D_7-5radius" src="https://user-images.githubusercontent.com/25884461/197355829-2e295a88-b92b-4f22-b9bc-3722c2795dfb.png">

<img width="288.5" alt="3D_7-5radius" src="https://user-images.githubusercontent.com/25884461/197356194-7a3eb2f6-3c33-476c-a69f-03bf5c8eaec1.png">

Nucleus evolution in 2D vs. 3D: 

<img width="430.5" alt="nucleusOP_evol_2D_vs_3D" src="https://user-images.githubusercontent.com/25884461/197358726-06315509-226b-4468-bd86-2f136e20b425.png">
<img width="430.5" alt="radius_evol_2D_vs_3D" src="https://user-images.githubusercontent.com/25884461/197358886-d16a1d8d-cf02-4e12-8ab2-cc58dbe09a5e.png">

We consider a 2D simulation domain of size 100$\times$100 units centered at x=y=0; 3D simulation domain of size 40$\times$40\times\40 units centered at x=y=0. Neumann boundary conditions. The driving force for nucleation is set to $\Delta f = sqrt(2)/30$. This corresponds to a critical radius $r^* = 5$ units in 2D and $r^* = 10$ units in 3D. We place a seed nucleus at the center of the domain: circular in 2D and spherical in 3D. When the seed is at the critical radius, it is close to (an unstable) equilibrium. 
Critical radius: $r^* = (n-1) \gamma/{\Delta f} $

$r^* = 5$ units in 2D, $r^* = 10$ units in 3D. 

Evolution of nucleus in 2D for different initial radius:

<img width="433" alt="radius_2D" src="https://user-images.githubusercontent.com/25884461/197375095-ecc6ac10-b11e-4eb3-a389-c6a28fa5df47.png">
<img width="433" alt="radius_3D" src="https://user-images.githubusercontent.com/25884461/197375102-7b506ee6-1626-44ee-bb98-da5765bd8cb0.png">


