## Overview
To complete the Zemax lens file provided in the demos we will first need to generate a surface profile for our diffuser. Any future diffuser-based systems you intend to design on your own using OpticStudio should have the diffuser surface type set to 'GRID-SAG'.

## Instructions on Creating a Diffuser Surface
1. Open *make_diffuser_surface.m*
2. Ensure the filename ends with the _.DAT_ file extension
3. OPTIONAL: If you intend to modify the parameters of the diffuser (e.g. smoothness, height variation, etc.), you can adjust features of the Gaussian Smoothing kernel or of the distribution from which the surface heights are randomly selected (See code comments for further details).
4. Run the matlab script. The _.DAT_ file will save in the working directory.
5. Open the Zemax Lens file provided in the 'Demos' folder 
6. Navigate to the surface properties of 'Diffuser Surface' in the Lens Data Editor (should be surface 4) 
7. Navigate to the Import tab in properties
8. Browse and Select the .DAT file you just created with the Matlab script 
9. Save the lens file
