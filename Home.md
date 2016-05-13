# Welcome to the hector_tracker_install wiki!

Follow the install instructions to start using hector tracker software

[Install Instructions](https://github.com/tu-darmstadt-ros-pkg/hector_tracker_install/blob/master/README.md)


# Optional Packages

Hector Tracker Install provides all the default packages you need to get up and running.

However, additional packages may be installed to extend development. 

This is currently implemented in the branch "optional_packages"

1. Type
`roscd`
2. and then type:
`git checkout optional_packages` to start working with additional packages. 

## Object Template Manager

_Currently, the Object Template Manager is under reorganization to be less dependent from the original code._

To install the Object Template Manager:

1. Open a new terminal and type:
`roscd`
2. Merge the object_templates.rosinstall to the workspace with:
`wstool merge ../optional/object_templates.rosinstall`
3. Update your workspace:
`wstool update`
4. Build your workspace:
`catkin build`