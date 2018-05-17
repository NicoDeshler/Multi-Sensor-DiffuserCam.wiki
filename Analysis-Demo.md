## Running an Analysis in the Standalone Application
Here we will be using the Standalone interface with Zemax OpticStudio to conduct a Physical Optics Propogation analysis on a simple DiffuserCam setup. The demo DiffuserCam utilizes only a single sensor.  You can start by downloading the AnalysisDemo.zip folder.

## Workflow in the Standalone Application 
Once the script connects successfully to Zemax all your future programming will likely take place below the comment that says *Boilerplate Code Begins Below*. Here is where all the analysis routines and management functions appear. Each major function in the provided MATLAB code performs one of three tasks: Connect to Zemax, File and Error Handling, and Running Analyses.

*Connect to Zemax:*
- `MATLABStandaloneApplication()`
- `InitConnection()`

*File and Error Handling*
- `BeginApplication()`
 
*Running Analyses*
- `PhysicalOpticsProp()`
- `SpotDiagram()`

### Adjusting Overhead Parameters
All pertinent parameters can be abstractly adjusted in the body of the `BeginApplication()` function. These parameters include the specific analyses that run, which lens file to use, and where to save the results. To change which analyses to run, simply add or remove the desired analysis variable in the `toRun` array. To specify a lens on which to conduct analyses, set the `lensFile` variable equal to your lens file pathname. The same goes for the save folder.

### Adjusting Analysis Parameters
All of the analyses available in OpticStudio as well as their respective attributes can be found in the ZOS-API documentation.


### Creating a New Analysis Routine
To generate your own analysis routine, it is recommended that you package the OpticStudio analysis you will be using in a separate function (see how the `PhysicalOpticsProp()` function contains the ZOS-API commands for). Packaging your analysis in this retains the following benefits: 

- Allows you to adjust the optical components independently for different analyses.
- Allows you to run only the analyses you want rather than all of them at once. 
- Preserves the clarity of your code.

take in two variables: TheApplication and TheLDE


Once you create your analysis function, add a function handle (example: `@myNewFunc()`) to the list of functions defined in the overhead, `BeginApplication()` function. You will then   

