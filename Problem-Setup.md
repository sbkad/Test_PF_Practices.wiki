## Spatial Dimension

* Check domain size and dimension issues
> * Don’t assume 1D, 2D, and 3D results will be the same

In setting up a phase-field simulation, it is important to understand the role of spatial dimensions in the physics governing the problem, and how it might impact the simulation results and its interpretation. This is particularly important if simulations are being performed in reduced dimensions compared to the actual dimension of the problem, which is a common practice employed to reduce the computational costs.

It is likely that the physical behavior of a certain phenomenon might scale differently in 1D, 2D and 3D. This could be related to the physical processes in the bulk regions of the system or at the interfacial regions or both. 
For instance, the amount of interfacial region relative to the bulk phase region differs in 1D, 2D and 3D, and also governs many physical aspects of material behavior. 

Therefore, it is important to determine how reduced dimensionality affects comparison of simulation results with reality. In certain situations, on the other hand, it might be appropriate to setup the problem in reduced dimensions of 1D or 2D due to the inherent symmetry or directionality in the problem. Under simple microstructural geometries, as will be used in the example below, it might be possible to setup the model in cylindrical or spherical coordinates, which allow the simplicity of 1D computations while also capturing 2D and 3D behavior of the model accurately.


### Example

To demonstrate a case where simulation outcomes can significantly differ in different dimensions, we consider the [single seed case](https://pages.nist.gov/pfhub/benchmarks/benchmark8.ipynb/#Part-%28a%29) of the [homogeneous nucleation](https://www.sciencedirect.com/science/article/abs/pii/S0927025621000963?via%3Dihub) benchmark problem. A simple phase-field model with a single non-conserved order parameter describes an isothermal pure substance with one liquid phase (order parameter = $0$) and one solid phase (order parameter = $1$). The nucleation driving force for the solid phase is $\Delta f=\sqrt2/30$. The free energy of the diffuse interface is $\gamma = 1/3\sqrt2$.

We consider a seed nucleus of $7.5$ unit radius in 2D and 3D. The 2D simulation domain is of size $100\times100$, and the 3D simulation domain is of size $40 \times 40 \times 40$. The nucleus is centered at $x=y=z=0$. Uniform mesh of element size $\Delta x = 0.09765$ is used. Neumann boundary conditions, given by the zero normal-derivative of the order parameter, are applied on all domain boundaries. Figure below shown the starting geometry of the nucleus in 2D (left) and 3D (right). 

<img width="285" alt="2D_7-5radius" src="https://user-images.githubusercontent.com/25884461/197355829-2e295a88-b92b-4f22-b9bc-3722c2795dfb.png">
<img width="288.5" alt="3D_7-5radius" src="https://user-images.githubusercontent.com/25884461/197356194-7a3eb2f6-3c33-476c-a69f-03bf5c8eaec1.png">

The time evolution of the order parameter, given by the Allen-Cahn equation, was solved using the MOOSE framework. Details of the numerical method can be found in [Wu et al. (2021)](https://www.sciencedirect.com/science/article/abs/pii/S0927025621000963?via%3Dihub).
The simulations results of nucleus evolution are shown in the figures below: (left) order parameter profile measured radially from the center of domain at different evolution times; (right) radius as a function of evolution time. We see that the seed of same starting radius $r_\circ = 7.5$ units evolves starkly differently in 2D and 3D. While the nucleus grows in 2D, it shrinks and dissolves in 3D.

<img width="430.5" alt="nucleusOP_evol_2D_vs_3D" src="https://user-images.githubusercontent.com/25884461/197358726-06315509-226b-4468-bd86-2f136e20b425.png">
<img width="430.5" alt="radius_evol_2D_vs_3D" src="https://user-images.githubusercontent.com/25884461/197358886-d16a1d8d-cf02-4e12-8ab2-cc58dbe09a5e.png">
<br/><br/>

The role of dimensionality in homogeneous nucleation can be understood from the classical nucleation theory where the solid-liquid interface is modeled as a mathematically sharp interface. The interface is a 1D line in a 2D system and a 2D plane in a 3D system. The free energy of the nucleus particle $\Delta G(r)$ is a balance between the energy cost in forming the interface, and the energy released due to the driving force in forming the bulk particle. For a 2D system, $\Delta G(r) = 2\pi r\gamma - \pi r^2 \Delta f$. For a 3D system, $\Delta G(r) = 4 \pi r^2 \gamma - (4 \pi /3) r^3 \Delta f$.  When the rate of change of free energy with respect to particle size is negative, the particle is favored to grow; otherwise it will shrink and dissolve. By setting $d \Delta G / d r = 0$, we obtain the critical radius as $r^* = \gamma/ \Delta f$ in 2D and $r^* = 2\gamma/ \Delta f$ in 3D.

We can now apply the above sharp-interface analysis to our diffuse interface approximation in the phase-field model. For the given model parameters, we obtain $r^* = 5$ units in 2D and $r^* = 10$ units in 3D. In our simulation setup of $r_\circ = 7.5$ units above, we see $r_\circ > r^* $, whereas $r_\circ $ in 3D. Therefore, the nucleus is expected to grow in 2D but shrink in 3D as was indeed observed in the simulations. 

<img width="433" alt="radius_2D" src="https://user-images.githubusercontent.com/25884461/197375095-ecc6ac10-b11e-4eb3-a389-c6a28fa5df47.png">
<img width="433" alt="radius_3D" src="https://user-images.githubusercontent.com/25884461/197375102-7b506ee6-1626-44ee-bb98-da5765bd8cb0.png">

The dependence on dimensionality is further illustrated by considering cases where the initial radius is close to the critical radius: $r_\circ = 0.99 r^* $, $r_\circ = r^* $ and $r_\circ = 1.1 r^* $. The simulation results of radius evolution are shown above for 2D (left) and 3D (right). As expected from the the classical homogeneous nucleation theory, the sub-critical nucleus with $r_\circ = 0.99 r^* $ shrinks and the super-critical nucleus with $r_\circ = 1.1 r^* $ grows. Since the nucleus in the phase-field model is a diffuse-interface approximation of the classical sharp interface nucleus, $r_\circ = r^* $ is fairly close to an unstable equilibrium. Ideally, the radius would remain constant with time. However, since the system is unstable, small numerical errors accumulate with time, eventually leading to growth or shrinkage of the nucleus.


