# Robotic Assembly Planning & Control Installation

**Quick links:** [COMPAS](https://compas.dev/compas/latest/index.html), [Ladybug Tools](https://www.ladybug.tools/)

## Additional Requirements

* [Docker Desktop](https://www.docker.com/products/docker-desktop)
* potentially: [Microsoft Visual C++](https://www.scivision.dev/python-windows-visual-c-14-required/)

## Dependencies

* [UR Fabrication Control](https://github.com/augmentedfabricationlab/ur_fabrication_control)
* [Mobile Robot Control](https://github.com/augmentedfabricationlab/mobile_robot_control)

## Installation

### 1. Cloning and installing the repositories

Open Github Desktop and clone the following repositories into your workspace folder:

* [this repository](https://github.com/augmentedfabricationlab/ur_fabrication_control) and
* [assembly_information_model](https://github.com/augmentedfabricationlab/mobile_robot_control)

!!! In the GitHub Desktop, change the current branch to "compas2" for both repositories.

### 2. Install the repositories in editable mode

Open Rhino, Grasshopper and a Python3 block. Go to Tools/Options and below add the following paths:

* C:\Users\your_user_name\workspace\ur_fabrication_control\src
* C:\Users\your_user_name\workspace\mobile_robot_control\src

### 3. Install Docker extension

* On VS Code, open extensions, find the docker extension and install it.

## Start

* Open Docker Desktop.
* Open VS Code, find ..\robotic_bricklaying\docker\ros-systems\rbvogui-xl-ur20-noetic\docker-compose.yml file, right click, click Compose Up. First time it will take a while. Eventually, you should see your images running on Docker Desktop.

_**Now you are ready to open up your Grasshopper file and play!**_

## Credits

This package was created by Julia Fleckenstein <julia.fleckenstein@tum.de> at `@augmentedfabricationlab` [augmentedfabricationlab](https://github.com/augmentedfabricationlab)
