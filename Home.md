![HIRo banner](https://raw.githubusercontent.com/olinrobotics/olinrobotics.github.io/master/images/irl.png)
# Overview
Documentation in HIRo occurs in 3 different places: Github wiki, [HIRo website](https://olinrobotics.github.io/hiro), and project's repo.

## Github Wiki
This is where you can find all official documentation about our system. It includes all the essential, up-to-date tutorials and instructions to operate the hardware and manage the software. 

It also provides a temporary place to document the [current project(s)](https://github.com/olinrobotics/hiro/wiki#active-projects) because it's easier for all project members to find documentation on Github Wiki. However, Github wiki is not a place to document previous projects (old projects' documentation should stay within their own repos). That said, after each project ends, its documentation on Github Wiki has to be re-organized and then moved to the project's repo page via a pull request. Old projects on Github Wiki will be deleted when the next semester starts. 

## HIRo website
The [team website](https://olinrobotics.github.io/hiro) is hosted on Github page using Forestry.io as a middle-man service to build and maintain the site. The site is used to showcase our team's previous projects to the outside audience. A project post on this site needs to explain the high-level implementation of the project with polished videos and images and provide a project's repo URL (source code).

Branch hosted: [hiro/gh-pages](https://github.com/olinrobotics/hiro/tree/gh-pages)

Forestry.io instruction: https://github.com/olinrobotics/hiro/wiki/Github-Page-with-Forestry.io

Post example: https://olinrobotics.github.io/hiro/projects/math-problem-solving/

Please contact the current team leader to gain permission to the Forestry platform.

## Project's repo
Old projects' repos should stay in [hiro_archive folder](https://github.com/olinrobotics/hiro/tree/master/hiro_archive). This is where the source code of your project lives. Each project should have a README that 
- describes the program (with a link to the project on Github page)
- explains the structure of the code (for example, what are the classes, and how are they related?) 
- describes how to install and run the program including versions of required software and the OS you tested on
- lists contributors

Project README example: https://github.com/olinrobotics/hiro/tree/master/hiro_archive/Spring_2018_Project_Gemini/Perception

# Basic tutorials
## General Markdown Basics
Github Wiki pages are written in the Markdown language. The language is a format-based language, much like HTML. It's fairly easy to write, and most of the work involves looking up what you want to do and copying the formatting of the code that you find. Github has a nice bar with buttons for quite a few different functions that you can use. Additionally, [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) has a general page for basic Markdown commands that is useful. To access the Markdown file for a given GitHub page, click the "Edit" button (next to the "New Page" button) on the right-hand side of the website.

## Getting Started
- [Install Ubuntu 16.04](https://github.com/olinrobotics/hiro/wiki/Tutorial:-Ubuntu-Installation)
- [How to use Linux Terminal](https://github.com/olinrobotics/hiro/wiki/Tutorial:-Linux-Terminal)
- [Learn Robot Operating System (ROS)](https://github.com/olinrobotics/HIRo/wiki/Tutorial:-ROS)
- [Atom & Pycharm](https://github.com/olinrobotics/hiro/wiki/Tutorial:-Atom-&-Pycharm-IDE)
- [Intro to Git](https://github.com/olinrobotics/HIRo/wiki/Tutorial:-Git)

# Advanced Tutorials
To understand how **Perception** and **Path Planning and Control** are connected, check out [Architechture Overview for XAMYAB](https://github.com/olinrobotics/hiro/wiki/Architechture-Overview-for-XAMYAB).

## Perception
- [Learn OpenCV](https://github.com/olinrobotics/hiro/wiki/Tutorial:-Basic-OpenCV)
- [How to work with depth cameras](https://github.com/olinrobotics/hiro/wiki/How-to-work-with-depth-cameras%3F)
- [HIRo Perception](/olinrobotics/HIRo/wiki/HIRo-Perception)

## Path Planning and Control
- [HIRo Path Planning & Control](/olinrobotics/HIRo/wiki/HIRo-Path-Planning-&-Control)
- [Configuring MoveIt! for Your Robot](https://github.com/olinrobotics/HIRo/wiki/Tutorial:-Configuring-MoveIt!-for-Your-Robot)

## Machine Learning

# Hardware Documentation
- [Universal Robot (UR5)](/olinrobotics/HIRo/wiki/Tutorial:-Setting-up-and-running-the-UR5-Robotic-Arm)
- [2F-140 Gripper](/olinrobotics/hiro/wiki/Tutorial:-Setting-up-the-Robotiq-2F-140-Gripper)
- [Kinect for XBox One Camera](/olinrobotics/hiro/wiki/Tutorial:-Kinect-for-XBox-One-camera)
- [Intel RealSense Camera](/olinrobotics/hiro/wiki/Tutorial:-Install-ROS-Wrapper-2.0-for-Intel-RealSense-Devices)

# Software Documentation
- [Architechture Overview for XAMYAB](https://github.com/olinrobotics/hiro/wiki/Architechture-Overview-for-XAMYAB)
- [HIRo Perception](/olinrobotics/HIRo/wiki/HIRo-Perception)
- [HIRo Path Planning & Control](/olinrobotics/HIRo/wiki/HIRo-Path-Planning-&-Control)

If you want to learn about how to create URDF models and configure your robot in MoveIt!, check out these posts:
- [Tutorial: Creating a URDF For Your Robot](https://github.com/olinrobotics/hiro/wiki/Tutorial:-Creating-a-URDF-For-Your-Robot)
- [Tutorial: Configuring MoveIt! for Your Robot](https://github.com/olinrobotics/HIRo/wiki/Tutorial:-Configuring-MoveIt!-for-Your-Robot)

# Active Projects
Links to active projects should be listed here.

# Archive
These are archive pages that are hidden and cannot be found on Github Wiki. To make a page hidden, put underscore _ in front of the page title.
- [Archive pages (hidden)](/olinrobotics/hiro/wiki/Archive-Pages-(Hidden))