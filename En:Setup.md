Welcome to the setup guide!

Here you will find all necessary information to locally setup all robot software.

Generally, there are two use cases:
- simulation
- real-world application

Those two scenarious differ in terms of setup. In the simulation, sensor data is provided by the simulation software Gazebo. In real-worl, sensor data is provided by real sensors. Accordingly, those need to be set up properly.

Anyway, the setup of the core software is independent of the given scenario as both the simulation and real-world data appear not different to the core software.

# core software

# Simulation

For proper simulation, we realized that a GPU is necessary for a fluent workflow. Hence, you will either need
- a powerful local workstaton with sufficient CPU, RAM, and a decent Nvidia GPU
- a Cloud Desktop with sufficient CPU, RAM, and a decent Nvidia GPU

You find instructions on how to set up a Cloud Desktop in Google's Cloud Platform [here](https://github.com/fieldrobot/field_robot/wiki/Remote-Development-Server).

# real-world

...