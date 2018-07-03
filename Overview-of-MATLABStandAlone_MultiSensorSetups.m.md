# Multi-Sensor Implementation
To model multi-sensor DiffuserCam designs, our implementation of OpticStudio does not actually incorporate multiple sensors in the Zemax lens file itself. Instead, we move a single sensor (2cm x 2cm) to different positions on the image plane according the sensor arrangement we desire to test. We can also tilt the aperture to model non-planar sensor configurations. Two addenda regarding this implementation are also noteworthy:

1. In NS mode sensor *objects* can be included in the optical system that gather irradiance information. This object does not exist as a surface in Sequential mode. However, the Sequential mode equivalent is the image plane, which extends to the size of the system aperture. Hence, to model a single sensor we use a smaller square aperture overlaying the image plane. This aperture creates a square region on the image plane where rays from the analyses are registered.

2. In this implementation, the total number of times a single analysis runs is equal to the number of sensors in the Array configuration multiplied by the number of positions the modeled point source traverses. The data collection procedure is as follows. 

An alternative and simpler implementation enables users to explore 2D sensor configurations (i.e. all sensors located in one depth plane). Rather than move the aperture representative of the sensor at each iteration of the program, one can simply collect a measurement and delete the points that would never have been registered to begin with in the MatLab matrix that contains the output of the Zemax analysis. 

**NOTE:** Generating multi-sensor configurations in NS mode is not advised. The analyses take much longer to run and retrieving detector data is not as straightforward as with sequential analyses. In addition, Mixed mode has less analytical functionality than both NS and Sequential mode due to the inability to run Detector View analyses on sequential rays. 

