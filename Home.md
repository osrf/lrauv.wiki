Welcome to the LRAUV wiki!

This wiki contains the documentation for the simulation of the Tethys-class Long-Range AUV (LRAUV) from the Monterey Bay Aquarium Research Institute (MBARI).

<p align="center">

  <img width="50%" src="https://user-images.githubusercontent.com/3855564/179676613-96541496-65f3-4d9a-9832-156094a0a8bf.png" alt="Gazebo Sim LRAUV">

</p>

Source files, models, and plugins relevant to a general audience are upstreamed on an irregular basis to Ignition libraries, the top-level library being [ign-gazebo](https://github.com/ignitionrobotics/ign-gazebo/). Upstreamed files may eventually be removed from the repository.

Standalone, the repository contains the environment and plugins necessary to simulate an underwater vehicle in Ignition Gazebo. Integrated with the real-world LRAUV controller code, the binaries of which are provided to the public on MBARI's DockerHub, the simulated robot can be controlled using the same code executed on the real robot. This enables the validation of scientific missions for oceanography research.

DISCLAIMER: The repository is in active development. Stability is not guaranteed.