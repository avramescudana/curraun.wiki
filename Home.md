These wiki pages contain a compact documentation and tutorial for the `curraun` solver. 

### Description
This code performs the numerical evolution of the glasma fields produced in the early stage of heavy-ion collisions. It is based on real-time lattice gauge theory and uses the leapfrog solver to update the fields. More details about the numerical implementation may be found in the theses [David Mülller - Simulations of the Glasma in 3+1D](https://inspirehep.net/literature/1728934) and [Dana Avramescu - Hybrid simulations of relativistic heavy-ion collisions](https://github.com/avramescudana/Master-Thesis).

### Modules 
The code has 3 main modules, with more features currently under development.

1. `main` branch (as originally forked from David Mülller)
- Numerical solver for glasma fields in terms of gauge links
- MV model initial conditions
- SU(2) and SU(3) gauge groups
- Energy density of the glasma
- Energy momentum tensor of the glasma
- Landau matching for coupling to hydrodynamics
- Spatial electric and magnetic field correlators  
- Transport coefficients $\hat{q}$ for eikonal jets and $\kappa$ for infinitely massive quarks

2. `wong` branch 
- Wong solver for classical transport of test particles in the glasma fields
- Transport coefficients $\hat{q}$ for jets and $\kappa$ for heavy quarks
- Spatial and temporal electric and magnetic field correlators 
- Two-particle correlations of $Q\overline{Q}$ heavy quark pairs
- Nuclear modification factor for heavy quarks

3. `jets` branch (work in progress)
- Gauge transformation of the glasma fields from temporal to light-cone gauge 

### Installation

### Usage

### Papers

### Contact
The `curraun` code was developed by David Mülller on [GitLab](https://gitlab.com/openpixi/curraun). I, Dana Avramescu, am currently maintaining it. For any questions, contact me at [dana.d.avramescu@jyu.fi](mailto:dana.d.avramescu@jyu.fi)