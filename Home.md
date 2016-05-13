# Welcome to the hector_tracker_install wiki!

Follow the install instructions to start using hector tracker software

[Install Instructions](https://github.com/tu-darmstadt-ros-pkg/hector_tracker_install/blob/master/README.md)


# Optional Packages

Hector Tracker Install provides all the default packages you need to get up and running.

However, additional packages may be installed to extend development. 

## Object Template Manager

To install the Object Template Manager:

1. Open a new terminal and type:
> roscd
2. Merge the object_templates.rosinstall to the workspace with:
> wstool merge ../optional/object_templates.rosinstall
3. Update your workspace:
> wstool update
4. Build your workspace:
> catkin build 
