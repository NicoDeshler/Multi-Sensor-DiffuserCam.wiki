# Multi-Sensor Implementation
To model multi-sensor DiffuserCam designs, our implementation of OpticStudio does not actually incorporate multiple sensors in the Zemax lens file itself. Instead, we move a single sensor (2cm x 2cm) over the image plane according the sensor arrangement we desire to test. We can also tilt the aperture to model non-planar sensor configurations. Two addenda regarding this implementation are also noteworthy:

1. A square aperture overlapping the image plane effectively serves as our sensor. To model the sensor array, we simply adjust the lateral coordinates of the aperture.

2. In this implementation, the total number of times a single analysis runs is equal to the number of sensors in your configuration times the number of positions the modeled point source traverses.   

An alternative (yet more complex) implementation would be to create numerous apertures in the Standalone application and re-position each one individually before running an analysis. This would reduce the number of runs for a single analysis down Depending on the settings of your analysis and the time it takes to complete, this method may be favorable.

**NOTE:** For those of you interested in using generating multi-sensor configurations in NS mode, I would highly advise against it. The analyses take much longer to perform and retrieving detector data is not as straightforward as with 
