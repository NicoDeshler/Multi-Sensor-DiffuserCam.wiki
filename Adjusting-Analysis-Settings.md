# Analysis Settings

Settings for every analysis in Zemax should be adjusted and saved through the OpticStudio UI *before* adjusting them in the code for the Standalone Application. There are two reasons for adjusting the settings in this order: 

1. In the UI you are able to check how your settings affect the output image before implementing the analysis in the Standalone Application. Thus, changing them first in the UI serves as a way verifying your analysis outputs.

2. There are more settings available through the UI than are accessible through the Standlalone application. Configuring all settings in the UI prior to running the Standalone Application will give you more control over the available analysis parameters. 


Zemax stores all analysis settings in a unique configuration file (.CFG file type) that is linked to your .ZMX lens file. This is why your analysis settings always reappear the same way you left them after reopening a lens file. Clicking *save* after adjusting settings in the UI effectively modifies the configuration file attributed to your optical design. Thus, to adjust analysis settings through the Standalone Application we will be directly modifying the configuration file using the commands provided in the ZOS API. 

Below you will find two example analyses that one might perform to retrieve PSFs (caustic patterns in the case of a diffuser). These examples are designed to walk you through configuring the settings for an analysis in both the UI and the Standalone Application:
 
# Ray Optics: Geometric Image

This analysis performs a standard ray trace through the optical system. The figure rendered in the UI indicates where  a set of analysis rays were incident on the image plane.

### Modelling a Point Source
This [article](http://customers.zemax.com/os/resources/learn/knowledgebase/how-to-generate-cross-section-and-moment-data-for) provides a details on how to model a point source for the Geometric Image Analysis. The abbreviated steps are as follows...
- Set field size to 0
- Change image file to circle.IMA
- Set reference to 'vertex'

**Geometric Image Analysis - Configuring Settings in UI**
![Geometric Image Analysis - Configuring Settings in UI](https://github.com/NicoDeshler/Multi-Sensor-DiffuserCam/blob/master/Images/GEOM%20Analysis%20-%20UI%20Settings.png)

**GEOM Settings - .CFG Variables**
![GEOM Settings- .CFG Variables](https://github.com/NicoDeshler/Multi-Sensor-DiffuserCam/blob/master/Images/GEOM%20-%20.CFG%20Vars.png)

# Ray/Wave Optics: Physical Optics Propogation



### Modelling a Point Source with Guassian Beam Settings
- Set to beam type to *Gaussian Angle + Size*
- Set angle to 89 degrees (Zemax will not accept 90)
- Set beam size to 1x10^-6 (which for all intents and purposes is a point source since the beam size is nanometer)
- Disregard X-Y width for the time being (will be adjusted in Matlab code until the )


**POP Analysis - Configuring Settings in UI**
![POP Analysis - Configuring Settings in UI](https://github.com/NicoDeshler/Multi-Sensor-DiffuserCam/blob/master/Images/POP%20Analysis%20-%20UI%20Settings.png)

**POP Settings - .CFG Variables**
![POP Settings - .CFG Vars](https://github.com/NicoDeshler/Multi-Sensor-DiffuserCam/blob/master/Images/POP%20-%20.CFG%20Vars.png)

[Zemax Knowledgebase - POP Settings 3 Part Guide](http://customers.zemax.com/os/resources/learn/knowledgebase/using-physical-optics-propagation-(pop),-part-2)


# Modifying Analyses in Standalone Application

![ModifySettings() ZOSAPI method](https://github.com/NicoDeshler/Multi-Sensor-DiffuserCam/blob/master/Images/ModifySettings.png)