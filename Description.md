# Description

This software simulates SKIM observations of nadir sea surface height (SSH) and radial currents that can be applied to an ocean general circulation model (OGCM), allowing the exploration of ideas and methods to optimize information retrieval from the proposed SKIM Mission. From OGCM inputs, the software generates SKIM-like L2a and L2b outputsalong the orbit ground track and adds measurement error and noise. L2c and L2d can also be generated out of L2b using simple optimal interpolation methods. Not designed to directly simulate the payload instrument performance, this SKIM simulator aims at providing statistically realistic outputs for the science community with a simple software package released as an open source in Python. The software is scalable and designed to support future evolution of orbital parameters, error budget estimates from the project team and suggestions from the science community.

# Manual

Refer to [Full manual](https://github.com/oceandatalab/skimulator/blob/master/doc/source/science.rst) for more details.
