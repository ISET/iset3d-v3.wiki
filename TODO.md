## General ISET3d-v4 action items

*   EXR2BIN code for omni camera type
*   Sort out why depth doesn't always seem to work

## Remote rendering action items:

### PROGRESS/DONE:

Container management (when using remote containers, we leave them lying around) -- Added dockerWrapper.reset() and finish.m

GPU selection for multi-GPU machines (any way to make this automagic?) -- Added whichGPU = 0, 1, etc., -1 for don't care