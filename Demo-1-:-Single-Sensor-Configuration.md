## Running Analyses in the Standalone Application
Here we will be using the Standalone interface with Zemax OpticStudio to compile a z-stack of caustic patterns formed by a point source approaching the diffuser axially. The analysis we will be running to observe the caustic patterns is the Physical Optics Propagation. We will be loading in the *Basic DiffuserCam* lens file which contains only a single sensor.  



**(Optional)**:
To learn more about adjusting Gaussian Beam parameters for the POP analysis visit [this page](http://customers.zemax.com/os/resources/learn/knowledgebase/using-physical-optics-propagation-(pop),-part-1) on the Zemax Knowledgebase.


### Step-by-Step Instructions
1. Start by downloading and extracting the AnalysisDemo.zip file. Then follow the instructions on _CREATING A DIFFUSER LENS IN ZEMAX_ 

2. Try running the *MATLABStandalone.m* file in MATLAB to ensure the program succcessfully connects with Zemax. If it errors check the file paths set in the preceding function calls. Additionally, ensure no other instances of Zemax are running on your system.

3. If the program did not error, you should see figures appear in MATLAB depicting caustic pattern formation as the the image plane translates axially relative to the diffuser. 

4. Explore the body of the `PhysicalOpticsProp()` function, namely the maxDist and minDist parameters and alter the range of axial distances traversed by the image plane.


## Workflow in the Standalone Application 
In practice, all your programming will likely take place below the comment: *Boilerplate Code*. Here is where the analysis routines and management functions appear. Each major function in the provided MATLAB code performs one of three tasks: 

*Connect to Zemax:*
- `MATLABStandaloneApplication()`
- `InitConnection()`

*File and Error Handling*
- `BeginApplication()`
 
*Running Analyses*
- `PhysicalOpticsProp()`
- `SpotDiagram()`

### Adjusting Overhead Parameters
All pertinent parameters can be abstractly adjusted in the body of the `BeginApplication()` function. The adjustable parameters are defined below:the specific analyses to be run, the lens file to use, and where to save the results. To change which analyses to run, simply add or remove the desired analysis variable in the `toRun` array. To specify a lens on which to conduct analyses, set the `lensFile` variable equal to your lens file pathname. The same goes for the save folder.

### Adjusting Analysis Parameters
All of the analyses available in OpticStudio as well as their respective attributes can be found in the ZOS-API documentation. You can use this in tandem with the Intellisense feature to build your analysis routine functions as described below. 

### Creating a New Analysis Routine
To generate your own analysis routine, it is recommended that you package the OpticStudio analysis you will be using in a separate function (see the `PhysicalOpticsProp()` function as an example of how the ZOSAPI appears). Packaging your analysis in this way yields the following benefits: 

- Allows you to run only the analyses you want rather than all of them at once
- Provides greater flexibility overall for your analysis 
- Preserves the clarity of your code

In this implementation, each analysis routine takes in two variables: TheAnalyses and TheLDE. These objects are necessary for instantiating specific analyses defined in the ZOS API and modifying lens surfaces. Moreover, each analysis routine yields two outputs: the results from the analysis and the desired filename for the analysis type. In this way, each analysis routine packages data along with properly formatted metadata.

Once you create your analysis routine, add a function handle such as `@myNewFunc()`, to the list of handles defined in the overhead function, `BeginApplication()`.


## Making a Diffuser Surface
- .DAT files
- .GRD files
- reduce 'period' variable to increase bump density
- increase 'dz' variable to increase bump size



