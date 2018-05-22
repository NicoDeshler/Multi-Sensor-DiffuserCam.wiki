# Analysis Settings
The settings for every analysis in Zemax should be first adjusted *and saved* through the OpticStudio UI after opening your lens file. The reason for this is two-fold: 

1. There are a greater variety of adjustable settings available through the UI than are accessible through the Standlalone application

2. You can check how your settings affect the output image in the UI before implementing the analysis in the Standalone application


 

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