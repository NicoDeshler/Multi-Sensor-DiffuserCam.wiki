## Running an Analysis in the Standalone Application
Here we will be using the Standalone interface with Zemax OpticStudio to conduct a Physical Optics Propogation analysis on a simple DiffuserCam setup. This setup utilizes only a single sensor. Start by downloading the AnalysisDemo.zip folder.

### Adjustable Parameters
All overhead parameters can be adjusted in the body of the `BeginApplication()` function. These parameters include the specific analyses that run, which lens file to use, and where to save the results, are all adjustable in the body of the `BeginApplication()` function. 

### Adjusting Analysis Parameters



### Creating New Analyses
To generate your own analysis, it is recommended that you package the OpticStudio analysis you will be using in a separte function (see how the `PhysicalOpticsProp()` function contains the ZOS-API commands for). Packaging your analysis in this retains the following benefits: 

- Allows you to adjust the optical components independently for different analyses.
- Allows you to run only the analyses you want rather than all of them at once. 
- Preserves the clarity of your code.

Once you create your analysis function, add a function handle (example: `@myfunction()`) to the list of functions defined overhead `BeginApplication()` function. You will then   

