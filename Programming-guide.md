
piNounVerb for the namespace.

PBRT is left handed. Z is up.

The recipe is currently a structure, and may become a class. 

Repository dependencies

## Notes about pbrt files

Where they can be downloaded for V2

### Programming TODO 

When a file has an 'Include' in it, we need to copy the reference over to the location of the render.
Get the specification for the format in the .pbrt files that Trisha needs.  I think it is mainly a blank line after each block and four spaces before the parameter/value lists.

### Convert the names of critical slots

These should align with the names of the PBRT parameters.

### Current functions that are important

piLensGet() ...

```
%    thisRecipe = piRead(fname, ...)
%
% This function parses the scene pbrt file and returns critical
% rendering information in the "recipe". This struct contains all the
% essential information on how to render the given scene. We can
% modify the recipe programmatically to generate multiple renderings. 

%     piWrite(recipe,outputFileName,'overwrite',true/false)
%
% The function piWrite uses the recipe to write out a PBRT file that
% can be used to implement the specifics of the recipe.  The function
% piRender uses the PBRT scene file and the recipe to execute the PBRT
% docker image and produce the rendered output (in an ISET scene or oi
% format).

%
piCameraCreate - Makes different types of camera lens objects
    realistic, pinhole, lightfield

%
piDockerConfig

%
piRender - Runs the docker container

```
## Critical Examples

% s_piReadRender

% We need a light field example that illustrates what is happening

