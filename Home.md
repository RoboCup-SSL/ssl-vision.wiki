# Introduction
In the past, RoboCup Small Size League rules allowed every team to set up their own global vision system as a primary sensor. This option beared several organizational limitations and costs for the teams, thus impairing the league's progress. Additionally, most teams had converged on similar solutions and produced few significant research results to this global vision problem over the last years.

In 2009, the league committees decided to migrate to a shared vision system (including hardware) that could be used by all teams. This system - named SSL-Vision - is currently developed by volunteers from participating teams. This manual describes the current state and usage of SSL-Vision.

A paper describing SSL-Vision is available [[here|http://www.informatik.uni-bremen.de/agebv/downloads/published/zickler_rs_09.pdf]] (Bibtex file available [[here|http://szickler.net/bibtex.php?id=263]]).

# Example Configuration
If you are new to ssl-vision and want to get used to it, you can start with a ready to use [config](https://drive.google.com/open?id=1Z3Cg-Lv4Tt-yofx4LY7qTmFxoJ-0QC2m) with images from a real field. Note, that the field has the dimensions of the single sized field, but with four cameras (due to limited room height).

# Standard Marker Colours
As of RoboCup 2015, teams are required to purchase their own coloured paper for robot markers instead of receiving it at the competition (for teams who are unable to purchase paper ahead of time, the OC can purchase paper for the team and bring it to the competition at the team’s expensive, if advised in advance). The standard marker papers are:
- [[Pink|http://www.theroyalstore.com/pink-fluorescent-neon-poster-boards-size-14-in-x-22-in-p-11242.html]]
- [[Green|http://www.theroyalstore.com/green-fluorescent-neon-poster-boards-size-14-in-x-22-in-p-11241.html]]
- [[Blue|http://www.theroyalstore.com/dark-blue-poster-boards-size-14-in-x-22-in-p-11165.html]]
- [[Yellow|http://www.theroyalstore.com/yellow-poster-boards-size-14-in-x-22-in-p-11168.html]]

# Contents
[[Requirements and Installation|requirements-installation]]  
[[Capturing Images|capturing-images]]  
[[Field Configuration and Camera Calibration|camera-calibration]]  
[[Color Segmentation Configuration|color-segmentation-configuration]]  
[[Team Configuration|team-configuration]]  
[[Communication and Sample Clients|communication]]  
[Open Issues](https://github.com/RoboCup-SSL/ssl-vision/issues)  
[[Development Processes|Development]]