Welcome to the LabView-Controls-AMS wiki!

LabView Controls for the AMS beam line as of April 21, 2016. Many of the components on the beam line at the Nuclear Science Laboratory at the University of Notre Dame need to be controlled remotely and safeguarded against vacuum or power failures. These components include beam line vacuum readings, Wien Filter settings, target ladder positions, detector voltages, and shield positions. Some settings, such as the vacuum readings, need to be monitored at all times because if the values move outside of a safe range, other steps will need to be followed in order to prevent catastrophic failure of the whole system. Other settings, such as target ladder positions, shield positions, and detector voltages, need to be controlled during an experiment remotely when it is not safe to enter the room due to radiation safety regulations. 

Many of these files were initially written by Daniel Robertson, then edited by Matthew Bowers, and then edited by me. In my edits, I wanted to be able to separate controls that needed to be running constant versus those that only needed to be running during an experiment.

Briefly the file CriticalComponents.vi handles things like vacuum readings, gate valves, and the Wien Filter (things that rely on the vacuum reading being within a certain range). DetectorOnly.vi handles changing the voltage on the two detectors (PGAC and IC). ShieldOnly.vi handles the moving of the shield. SCOnly.vi handles things in the scattering chamber (the target ladder and the silicon detector). WriteGlobalVariables.vi handles writing some values to a text file. If you save the text file in Dropbox, for example, you can access this information away from the computer/campus. There is also ways to, within the program, email or text group members with issues or if the vacuum readings change from "good" (within range) to "bad" (out of range) or vis-versus. 

Also, some codes are industry created such as 937APressure.vi, which is for a particular vacuum indicator. 

The following is a screenshot of the code:
![Screenshot of LabView Code](https://github.com/kostdiek/LabView-Controls-AMS/blob/master/Controls_LV16/Screenshot2.jpg)

There are multiple windows open in this screenshot. The white background window has the critical components and can also open the other windows on command. The grey, green, and blue windows are separate codes for controlling components needed only during an experiment. 