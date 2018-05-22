# Analysis Settings

Settings for every analysis in Zemax should be first adjusted *and saved* through the OpticStudio UI after opening your lens file. The reason for modifying settings in this order is two-fold: 

1. In the UI you are able to check how your settings affect the output image before implementing the analysis in the Standalone Application

2. There are more settings available through the UI than are accessible through the Standlalone application so configuring all possible settings prior to running the Standalone Application can achieved by adjusting the first in the UI  

Zemax stores all analysis settings in a configuration file (.CFG file type) that is linked to you lens file. Thus, clicking *save* after adjusting your settings in the UI effectively modifies the configuration file

Below you will find three examples analyses that one might perform to retrieve PSFs (caustic patterns in the case of a diffuser) using ray optic models, wave optic models, and a combination of the two. These examples are designed to walk you through configuring the settings for each analysis in the UI and the Standalone Application:
 
Physical Optics Propagation

[POP Settings](http://customers.zemax.com/os/resources/learn/knowledgebase/using-physical-optics-propagation-(pop),-part-2)


### Modelling a Point Source with Guassian Beam Settings
- Set to beam type to *Gaussian Angle + Size*
- Set angle to 89 degrees (Zemax will not accept 90)
- Set beam size to 1x10^-6 (which for all intents and purposes is a point source since the beam size is nanometer)
- Disregard X-Y width for the time being (will be adjusted in Matlab code until the )

**POP Settings - UI Screenshot**
![POP Settings - UI Screenshot](https://github.com/NicoDeshler/Multi-Sensor-DiffuserCam/blob/master/Images/POP%20Settings.png)

**POP Settings - .CFG Variables**
![POP Settings - .CFG Vars](https://github.com/NicoDeshler/Multi-Sensor-DiffuserCam/blob/master/Images/POP%20Settings%20-%20.CFG%20Variables.png)