## Overview
To complete the Zemax lens file provided in the demos we will first need to generate a surface profile for our diffuser. For any diffuser you intend to make on your own, the Zemax surface type pertaining to the diffuser should be set to 'GRID-SAG'. The process is outlined below:

## Instructions on Creating a Diffuser Surface
1. Open *make_diffuser_surface.m*
2. Ensure the filename ends with the _.DAT_ file extension
3. OPTIONAL: If you intend to modify the parameters of the diffuser (e.g. smoothness, height variation, etc.), you can adjust features of the Gaussian Smoothing kernel or of the normal distribution parameters from which the surface heights are randomly selected. 
4. Run the script (the .DAT file will save in the workspace)
5. Open the Zemax Lens file provided in the 'Demos' folder 
6. Navigate to the surface properties of 'Diffuser Surface' which should be surface 4 
7. Navigate to the Import tab in properties
8. Find the .DAT file you just created with the Matlab script 

## Adjusting the diffuser profile
- increase the *period* parameter for greater 
