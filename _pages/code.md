---
layout: page
permalink: /code/
title: code & data
description: Open-source simulation codes and datasets from the group.
nav: true
nav_order: 4
---

We share the codes behind our simulations so that others can reproduce our results and build on them. Codes are released under the MIT licence on the group's GitHub organization, [turbulencedns-uca-esi](https://github.com/turbulencedns-uca-esi), and every release is archived on Zenodo with its own DOI. If you use one, please cite the version you ran (each repository's "Cite this repository" button gives the citation) together with the method papers listed in its README.

## Codes

### AFiD

A massively parallel, second-order finite-difference solver for direct numerical simulation (DNS) of wall-bounded turbulence. This is the standard version, for Rayleigh–Bénard convection, and it comes in CPU and GPU flavours. More on its history on the [AFiD project page]({{ '/projects/afid-code/' | relative_url }}); the numerical methods and build instructions are also covered on [Richard Stevens's AFiD page](https://stevensrjam.github.io/Website/afid.html).

- CPU code: [github.com/PhysicsofFluids/AFiD](https://github.com/PhysicsofFluids/AFiD) (also at [afid.eu](https://www.afid.eu/)). Please cite: E. P. van der Poel, R. Ostilla-Mónico, J. Donners and R. Verzicco, "A pencil distributed finite difference code for strongly turbulent wall-bounded flows", _Computers & Fluids_ 116, 10–16 (2015), [doi:10.1016/j.compfluid.2015.04.007](https://doi.org/10.1016/j.compfluid.2015.04.007).
- GPU code: [github.com/PhysicsofFluids/AFiD_GPU_opensource](https://github.com/PhysicsofFluids/AFiD_GPU_opensource). Please cite: X. Zhu, E. Phillips, V. Spandan, J. Donners, G. Ruetsch, J. Romero, R. Ostilla-Mónico, Y. Yang, D. Lohse, R. Verzicco, M. Fatica and R. J. A. M. Stevens, "AFiD-GPU: a versatile Navier–Stokes solver for wall-bounded turbulent flows on GPU clusters", _Computer Physics Communications_ 229, 199–210 (2018), [doi:10.1016/j.cpc.2018.03.026](https://doi.org/10.1016/j.cpc.2018.03.026).

### Variants

Codes for other flows, derived from or closely related to AFiD, and developed in the group or by people closely related to the group and my PhD lineage.

#### Taylor–Couette (cylindrical coordinates)

DNS of incompressible Taylor–Couette flow on a staggered cylindrical grid. This is the variant with a rotating reference frame (Re<sub>s</sub>, R<sub>Ω</sub>), as used in our work on Taylor rolls; the lab-frame formulation is also included. Fortran 90, MPI + OpenMP.

- Reference frame as in: F. Sacco, R. Verzicco and R. Ostilla-Mónico, "Dynamics and evolution of turbulent Taylor rolls", _Journal of Fluid Mechanics_ 870, 970–987 (2019), [doi:10.1017/jfm.2019.317](https://doi.org/10.1017/jfm.2019.317).
- Code: [github.com/turbulencedns-uca-esi/Taylor-Couette-AFiD](https://github.com/turbulencedns-uca-esi/Taylor-Couette-AFiD)
- Archive (all versions): [doi:10.5281/zenodo.25529461](https://doi.org/10.5281/zenodo.25529461)

#### Internally heated convection in a cylinder

DNS of convection driven by uniform internal heating in a closed cylinder, with optional rotation about the axis. The domain is a full cylinder, so the axis is included; in the Taylor–Couette code the flow is bounded by an inner cylinder wall and the axis is avoided. Fortran 90, MPI + OpenMP.

- Used in: G. A. Tarditti, R. Ostilla-Mónico and A. Arslan, "Wall modes in rotating penetrative internally heated convection", arXiv preprint (2026), [arXiv:2610.36928](https://arxiv.org/abs/2610.36928).
- Code: [github.com/turbulencedns-uca-esi/3DIH-Cylinder](https://github.com/turbulencedns-uca-esi/3DIH-Cylinder)
- Archive (all versions): [doi:10.5281/zenodo.25568426](https://doi.org/10.5281/zenodo.25568426)

#### Rayleigh–Bénard with point particles (Cartesian geometry)

DNS of Rayleigh–Bénard convection in a horizontally periodic domain with one- or two-way coupled Lagrangian point particles, parallelized with a slab domain decomposition. Fortran 90, MPI + OpenMP.

- Code: [github.com/turbulencedns-uca-esi/RB_Slab_PointPart](https://github.com/turbulencedns-uca-esi/RB_Slab_PointPart)
- Archive (all versions): [doi:10.5281/zenodo.25529424](https://doi.org/10.5281/zenodo.25529424)

#### Inflow/outflow with immersed boundaries (Cartesian geometry)

DNS of inflow/outflow flows with a Fadlun-type immersed boundary method that ray-casts STL geometries, so complex objects such as rooms or buildings can be dropped into the flow. Includes an advected scalar with buoyancy, age of air and 3D statistics. Fortran 90, MPI + OpenMP.

- Immersed boundary method: E. A. Fadlun, R. Verzicco, P. Orlandi and J. Mohd-Yusof, "Combined immersed-boundary finite-difference methods for three-dimensional complex flow simulations", _Journal of Computational Physics_ 161, 35–60 (2000), [doi:10.1006/jcph.2000.6484](https://doi.org/10.1006/jcph.2000.6484).
- Used in: G. A. Tarditti and R. Ostilla-Mónico, "Direct numerical simulations of single room ventilation", _Proceedings of the 15th REHVA HVAC World Congress – CLIMA 2025_, Lecture Notes in Civil Engineering 763, 118–124 (2026), [doi:10.1007/978-3-032-06810-1_12](https://doi.org/10.1007/978-3-032-06810-1_12).
- Code: [github.com/turbulencedns-uca-esi/Inflow_FadlunIBM_Raycasting](https://github.com/turbulencedns-uca-esi/Inflow_FadlunIBM_Raycasting)
- Archive (all versions): [doi:10.5281/zenodo.25529453](https://doi.org/10.5281/zenodo.25529453)

## Data

Datasets supporting our publications will be listed here as they are released, each with its own DOI. In the meantime, if you need data from one of our papers, please contact us.
