# Multi-Sensor Implementation
In modelling multi-sensor configurations, our implementation of OpticStudio does not actually incorporate multiple sensors in the Zemax lens file itself. Instead, we move a single sensor (2cm x 2cm) around the image plane according the sensor arrangement we desire to test. Hence, when writing your ow

**NOTE:** For those of you interested in using generating multi-sensor configurations in NS mode, I would highly advise against it. The analyses take much longer to perform and retrieving detector data is not as straightforward as with 
